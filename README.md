# KeyProg

> Simultaneous HID control of compatible Android devices over USB using Android Open Accessory 2.0.

**Repository status:** Public project showcase · Documentation only

## Overview

KeyProg is an Android host application for staging and provisioning Android terminals. An Android tablet or handheld connects to target devices through a powered USB hub and sends keyboard and mouse HID reports over Android Open Accessory 2.0 (AOAv2). The target does not need a KeyProg app or root access. This public repository documents the application; it does not distribute its source or APK.

## Operational features

The following capabilities are implemented in the current Android application and have been used on test hardware. Results still depend on the target devices and USB setup.

- **Direct control:** a Windows-style AZERTY/QWERTY keyboard, an Android navigation view, modifier-key combinations and a capture pad for live input. The mouse sends relative HID movement, clicks and drag/scroll gestures; it does not provide absolute touchscreen coordinates or screen mirroring.
- **Multiple targets:** independent USB/HID sessions allow input to be broadcast to connected, ready devices. Macros can run in parallel or sequentially. A failure or disconnect on one target is handled separately from other sessions.
- **Macros:** record and edit sequences of key and mouse actions and delays; save them locally, replay them with recorded or fixed timing, and import/export readable, versioned JSON. Local storage uses an atomic file write.
- **Connection diagnostics:** enumerate attached USB devices, track permissions and HID readiness, detect attach/detach events, and export a local USB event journal.
- **ADB authorization aid:** when a target exposes an ADB interface, KeyProg can present an imported PC **public** ADB key during the USB ADB authentication exchange. The private key remains on the PC. The target user must approve the RSA prompt. ADB is separate from the HID control path and is not used to send keyboard input.

## Technical architecture

KeyProg is written in Kotlin for Android. The UI uses Jetpack Compose and Material 3. Android USB Host APIs (`UsbManager`, `UsbDeviceConnection` and `controlTransfer()`) handle discovery, permissions and AOAv2 control requests. Kotlin coroutines coordinate per-target sessions and macro execution without blocking the UI. The input layer builds HID reports from keyboard, mouse and logical Android actions; a transport layer sends them to each ready target. Macros and settings remain local to the host device.

```mermaid
flowchart LR
    K[KeyProg Android USB host] --> H[Powered USB hub]
    H --> A[Android target A]
    H --> B[Android target B]
    H --> C[Android target C]
```

AOAv2 HID uses vendor control requests to register a logical HID device (54), unregister it (55), send its report descriptor (56), and send HID events (57). A target can change USB identity when entering accessory mode or enabling debugging. KeyProg detects the new attachment, requests Android USB permission when required, and rebuilds the affected session. ADB, when exposed, uses its own USB interface and authentication exchange; an AOAv2 HID session and an ADB connection are distinct.

## Problems addressed and limits

- **Repeated staging input:** common operations can be sent to a batch instead of entered separately on every device. The [workflow and operational impact case study](docs/BUSINESS-IMPACT.md) describes the process and evaluation criteria without claiming measured time savings.
- **USB identity changes:** a changed device address or product ID cannot safely be treated as the same live connection. Sessions are reopened after re-enumeration; ambiguous identity matches require operator verification.
- **Permission and consent:** Android may display a USB permission dialog on the KeyProg host for each new attachment or identity. KeyProg cannot silently override that system decision. ADB authorization also requires confirmation on the target, and no RSA prompt can appear before the target exposes an ADB interface.
- **Input compatibility:** AOAv2 HID support, Android system-key mappings, visible mouse pointer and response to gestures vary by target firmware and screen state. HID input does not guarantee that a provisioning step succeeded; inspect target screens and state.
- **Hardware capacity:** the number of stable simultaneous devices depends on the host controller, powered hub, cables and targets. The software does not assume a fixed device count.

## Experimental and out-of-scope work

USB Gadget HID is an experimental, separate transport concept and is not a validated KeyProg user-facing mode. The operational multi-target path is Android USB Host with AOAv2 HID. KeyProg is not an MDM platform, a screen mirror or a replacement for target-side ADB security approval. Earlier Windows-host investigations are separate from this Android application.

## Use cases

Batch preparation of Android equipment, repeatable setup operations and industrial mobile-device staging on compatible hardware. KeyProg can also help an operator navigate a target to its USB debugging settings and present the PC's public ADB key after debugging is enabled and an ADB interface appears.

## Project status and roadmap

**Functional application on tested hardware; compatibility is not universal or independently certified.** Further work includes broader device and hub testing, documented multi-device demonstrations and improved recovery diagnostics. Screenshots and demonstrations may be added to this public showcase.

## Protocol references

- [Android Open Accessory 2.0 HID specification](https://source.android.com/docs/core/interaction/accessories/aoa2)
- [Android USB Host overview](https://developer.android.com/develop/connectivity/usb/host)
- [Android `UsbManager` permission API](https://developer.android.com/reference/android/hardware/usb/UsbManager)

## Availability and licensing

The application source code, installers and downloadable builds are not distributed through this repository. No software license or permission to use the underlying application is granted by this showcase.

## Author

Developed by [EddyDoss](https://github.com/EddyDoss).
