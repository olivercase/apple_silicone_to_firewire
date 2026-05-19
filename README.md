# FireWire 800 on Apple Silicon macOS 26.4.1 — Working Howto

This guide details how I successfully connected a legacy FireWire 800 device to an Apple Silicon Mac running macOS 26.4.1 (Tahoe). 

In my specific case, the target device is a proprietary **clinical telemetry monitor** (a specialized medical machine processing real-time diagnostic telemetry data). However, this exact methodology applies to audio interfaces, industrial scanners, legacy storage arrays, and custom instrumentation using the same Texas Instruments or LSI/Agere hardware families.

**Status:** Confirmed working on May 19, 2026. The legacy medical device successfully enumerates on the FireWire bus under its assigned manufacturer OUI.

> ⚠️ **The "Impossible" Context:** Apple completely removed FireWire kernel support on Apple Silicon architectures. The `/System/Library/Extensions/IOFireWireFamily.kext` remaining on disk is merely a codeless `x86_64` stub. I bypassed this limitation by using a community DriverKit extension (DEXT) that re-implements the OHCI 1394 controller driver completely in userspace, loading it via Apple's permissive developer-mode escape hatches.

---

## My Hardware Chain

```text
MacBook Pro (M4 Max, USB-C/TB4)
     │ 
     ▼ [Thunderbolt 3 Cable]
OWC Thunderbolt 3 Dock (Vendor 0x005A, Device 0xDE16, FW 20.1)
     │ ── Contains an internal LSI/Agere FW643 1394 OHCI chip on the PCIe tree ──
     ▼ 
     │ [FireWire 800 Cable]
     ▼
Legacy Medical Device (Target Node)
The OWC dock's internal FW643 chip identifies via PCI vendor/device 0x11c1:0x5901. This is the linchpin of the project: the ASFireWire driver's default configuration already matches this hardware ID out-of-the-box because Apple's original legacy Thunderbolt-to-FireWire adapter used the exact same chip family.
Prerequisites
Item	My Configuration
Host Machine	MacBook Pro (M4 Max)
Operating System	macOS 26.4.1 (Tahoe), Build 25E253
Development Environment	Xcode 26.5 (Full IDE required for the DriverKit SDK)
Developer Account	Free/Personal Apple ID (No paid provisioning profile needed)
Dock Hardware	OWC Thunderbolt 3 Dock (Firmware 20.1)
Storage Requirement	~15 GB free space for full Xcode toolchains
The 5 Walls (And How I Cleared Them)
Wall 1: Missing System Drivers
The binary path /System/Library/Extensions/IOFireWireFamily.kext/Contents/MacOS/ is completely empty. kextstat and system_profiler yield zero results for FireWire.
My Bypass: I used ASFireWire, a userspace DriverKit DEXT that interacts directly with the FW643 OHCI registers over the PCIe bus. We don't need Apple's legacy kernel stack at all.
Wall 2: Restricted DriverKit Entitlements
Using com.apple.developer.driverkit.transport.pci requires specific provisioning profiles that Apple gates heavily. Free developer accounts cannot request them.
My Bypass: I dropped my Mac's boot security policy down to Permissive Security. In this mode, Apple Silicon ignores provisioning gatekeepers and allows ad-hoc-signed DEXTs carrying restricted entitlements.
Wall 3: System Integrity Protection (SIP) Blocks Custom DEXTs
My Bypass: I disabled SIP entirely via the Recovery environment using csrutil disable.
Wall 4: System Extension Developer Restrictions
Even with SIP disabled, the OSSystemExtensionRequest subsystem rejects ad-hoc DEXTs unless developer overrides are specifically enabled.
My Bypass: I executed sudo systemextensionsctl developer on right after boot initialization.
Wall 5: Entitlement Stripping by xcodebuild
Passing common parameters like DEVELOPMENT_TEAM or CODE_SIGN_IDENTITY causes Xcode to switch to an automated signing routine. When it fails to find an official provisioning profile, it falls back to an ad-hoc signature but silently strips out your custom .entitlements file. The app compiles fine, but fails deployment with an invisible "missing entitlement" error.
My Bypass: I built the project using only its native workspace defaults. The source repository explicitly specifies CODE_SIGN_IDENTITY = "-" (ad-hoc) and maps CODE_SIGN_ENTITLEMENTS correctly on its own. Do not pass manual overrides.
Step-by-Step Procedure
Step 0: Environment & Security Preparation
Install Full Xcode: Do not use just the Command Line Tools; the DriverKit framework headers only ship inside the full IDE bundle.
Bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -license accept
sudo xcodebuild -runFirstLaunch


2. **Configure Permissive Security Policy & Disable SIP:**
   * Shut down your Mac.
   * Press and hold the **Power Button** until you see "Loading startup options...".
   * Click **Options** ➔ **Continue**, then authenticate with your admin account.
   * Launch **Terminal** from the **Utilities** dropdown menu at the top of the screen.
   * You *must* use the command line here. The standard GUI Startup Security Utility only drops down to "Reduced Security," which will block your unsigned driver. Execute:
     ```bash
     bputil -p
     csrutil disable
     
Confirm the prompts with y and type your admin password when requested, then restart the machine normally.
Verify Security Adjustments After Reboot:
Open your regular terminal and run these assertions:
Bash
csrutil status                       # Must report: "disabled"
sudo bputil -d | grep "Security Mode"   # Must report: "Permissive (smb0 && smb1): 1"
sudo systemextensionsctl developer on   # Must report: "Developer mode set to on"


### Step 1: Clone and Compile ASFireWire

```bash
mkdir -p ~/dev && cd ~/dev
git clone [https://github.com/mrmidi/ASFireWire.git](https://github.com/mrmidi/ASFireWire.git)
cd ASFireWire
⚠️ Critical Location Step: Always clone this project to a native APFS volume. Building from an exFAT or NTFS external drive creates hidden ._* AppleDouble metadata files that corrupt Xcode's ad-hoc signing blocks.
Verify your target PCI identifier is defined in the source config:
Bash
grep IOPCIMatch ASFWDriver/Info.plist
# Should output: <string>0x590111c1</string> (Vendor 0x11c1, Device 0x5901 = LSI FW643)
Compile the package using zero signing overrides:
Bash
xcodebuild -scheme ASFW -configuration Debug -derivedDataPath ./build/DerivedData build
Confirm that the required entitlements successfully built into the bundles:
Bash
# Check the host app wrapper
codesign -d --entitlements - build/DerivedData/Build/Products/Debug/ASFW.app 2>&1

# Check the DEXT binary payload
codesign -d --entitlements - build/DerivedData/Build/Products/Debug-driverkit/net.mrmidi.ASFW.ASFWDriver.dext 2>&1
If either command fails to return an XML block containing com.apple.developer.driverkit.transport.pci, clear your derived data directory and rebuild without passing any extra deployment flags.
Step 2: Inject the DEXT into macOS
Launch the host manager application:
Bash
open ~/dev/ASFireWire/build/DerivedData/Build/Products/Debug/ASFW.app
Initialize Registration: In the app window, click the Install icon (the down-arrow inside a circle).
Approve Execution: When the macOS security dialog appears, enter your administrator password to authorize the extension.
Confirm Activation: Verify the application window log output stream reports activationDidFinish result=0.
Validate driver execution status using your terminal:
Bash
systemextensionsctl list
# Look for: net.mrmidi.ASFW.ASFWDriver  [activated enabled]

ps aux | grep ASFWDriver
# You should see an active process running under the restricted isolation user: _driverkit
Step 3: Connect and Mount the FireWire Target
Connect your FireWire 800 cable from the back of the OWC Thunderbolt dock to the target device.
Power on the hardware target.
The OWC dock's FW643 controller will instantly initialize upon detecting a downstream physical connection, causing the DEXT to automatically bind to the new node.
Verify binding via IORegistry:
Bash
ioreg -p IOService -n ASFWDriver -l -w0 | head -30
Plaintext
+-o ASFWDriver  <class IOUserService, ..., registered, matched, active>
  | "IOProviderClass" = "IOPCIDevice"
  | "IOPCIMatch" = "0x590111c1"
Monitor live connection events through the logging system:
Bash
log show --last 1m --predicate 'process == "net.mrmidi.ASFW.ASFWDriver"' | tail -30
Look closely for the trace line: [Discovery] Device Discovered: GUID: 0x.... The first 6 hex characters correspond to the IEEE Organizationally Unique Identifier (OUI), which will tell you if your legacy hardware manufacturer has successfully checked in on the bus.
Under the Hood: Runtime Architecture
Because Apple's legacy architecture is missing, standard diagnostic tools like system_profiler SPFireWireDataType will continue to show empty results. This setup establishes an entirely decoupled driver stack:
The OWC Dock maps its physical LSI FW643 controller directly onto the macOS PCIe tree using standard Thunderbolt hardware tunneling capabilities (IOPCITunnelCompatible = Yes).
The macOS kernel discovers a hardware signature match for vendor 0x11c1 and device 0x5901.
The custom ASFireWire DEXT registers a high probing priority match (probe score 66530) and assumes control.
The driver initializes an unprivileged process space owned by _driverkit. It sets up hardware-level MMIO BAR mappings, isolates distinct DMA channels for asynchronous transmission/reception (AT/AR), and fires a physical bus reset.
The DEXT interprets the resulting Self-ID configuration packets, parses the target configuration ROMs, and mirrors this data back to userland via a customized UserClient API layout.
File System Reference Paths
System Component	Local Path Target
Source Base	~/dev/ASFireWire/
Host Application Wrapper	~/dev/ASFireWire/build/DerivedData/Build/Products/Debug/ASFW.app
DEXT Extension Binary	~/dev/ASFireWire/build/DerivedData/Build/Products/Debug-driverkit/net.mrmidi.ASFW.ASFWDriver.dext
System Extension Runtime	/Library/SystemExtensions/<System-Generated-UUID>/net.mrmidi.ASFW.ASFWDriver.dext
Entitlements Layout (App)	~/dev/ASFireWire/ASFW/App.entitlements
Entitlements Layout (Driver)	~/dev/ASFireWire/ASFWDriver/ASFWDriver.entitlements
Known Project Limitations
Niche Device Classification: The ASFireWire project was initially engineered around legacy FireWire audio interfaces (like Apogee and Saffire units). Because of this, specialized instrumentation or non-audio hardware maps to the host application UI as Kind: Unknown and Audio Candidate: NO. This is purely cosmetic; raw bus access is unhindered.
The Wine/Whisky Bottleneck: Many legacy medical or industrial tools rely on specialized, historical Windows control software. You cannot simply open such an executable inside a translation layer like Whisky or Wine and expect it to communicate. Wine bridges high-level software abstractions, but it lacks any translation paths to route Windows kernel 1394bus.sys commands to a completely custom macOS DriverKit UserClient. Accessing data requires either reverse-engineering the async bus packet structure or developing a native macOS client proxy tool.
DriverKit Platform Longevity: This approach relies entirely on Apple retaining raw PCI transport APIs within future iterations of DriverKit. As of macOS 26.4.1, the subsystem remains fully operational.
Troubleshooting Guide
Error: "Missing Entitlement" warning inside the installer UI
Cause: Your compilation stripped the code-signing requirements. Run codesign -d --entitlements - <path_to_app> to verify the block contents. Rebuild the repository without setting custom team variables or identity overrides.
Error: OSSystemExtensionErrorCodeRequestFailed
Cause: Your developer mode state is missing or blocked by an active system protection policy. Double-check that your machine is properly running under true Permissive Security via bputil, rather than just standard Reduced Security.
Error: sudo systemextensionsctl developer on rejects execution because SIP is active
Cause: The command environment cannot execute adjustments while any arm of SIP is running. Boot back into Recovery and verify csrutil disable executes cleanly.
Problem: The DEXT loads successfully, but no downstream targets are found
Cause: The FireWire physical layer or the dock's controller chip has likely fallen into a PCIe power-saving sleep state. Cycle the main power input on your hardware target device to generate a bus configuration reset pulse, then immediately check your unified log outputs.
Problem: My physical dock utilizes a non-standard 1394 controller variant
Cause: Different hardware generations or alternative vendors use distinct chip variants. Find your controller's hardware signature inside the macOS System Profiler PCI list, then patch the required <string> values under IOPCIMatch inside ASFWDriver/Info.plist to match your exact hardware profile before compiling.

```</System-Generated-UUID>
