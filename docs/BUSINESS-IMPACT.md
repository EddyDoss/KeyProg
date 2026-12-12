# KeyProg — Workflow and Operational Impact

[Back to project overview](../README.md)

## Problem statement

Android staging often involves repeating the same input operations on a batch of terminals. Performing each interaction separately increases repetitive handling, particularly during device preparation. USB identity changes and per-device permission prompts can also interrupt a batch.

## Representative workflow

The following is an illustrative workflow, not a record of a specific customer deployment.

1. Connect compatible Android devices through a powered USB hub with data-capable cables.
2. Allow any Android USB permission prompts on the KeyProg host; verify which targets reach HID-ready state.
3. Use the live keyboard or capture pad, or replay a saved macro, across the ready targets.
4. Observe device responses and verify that each terminal reaches the intended state.
5. If PC ADB authorization is needed, enable USB debugging on each target, let KeyProg reconnect after any USB re-enumeration, present the imported PC public key, and approve the RSA prompt on each target. Confirm the PC's ADB connection after reconnecting it.

## Process comparison

### Conventional approach

```mermaid
flowchart LR
    B0["Prepare one terminal"] --> B1["Repeat input operations"] --> B2["Move to next terminal"]
```

### Application-assisted approach

```mermaid
flowchart LR
    A0["Connect terminal batch"] --> A1["Coordinate HID inputs"] --> A2["Verify device states"]
```

## Operational value

- Allows common input operations to be carried out across multiple devices rather than one at a time.
- Reduces repeated physical interaction during batch preparation.
- Supports repeatable device setup through locally saved, editable macros.
- Keeps the keyboard control path available independently of ADB authorization when the target and USB connection permit it.

These are workflow benefits, not measured productivity figures or guarantees.

## Engineering considerations

KeyProg maintains a separate HID session for each ready Android target. Hotplug detection, USB permission handling and session reopening address disconnections and changes in USB identity. ADB authentication uses a separate interface when one is exposed; only the PC public key is imported, and the target's RSA approval remains mandatory. Exportable USB event logs help diagnose permission, identity and reconnection events without publishing device or customer logs here.

A relative HID mouse can move a visible pointer and perform clicks or drags where the target supports it. It cannot reliably select an absolute screen coordinate across different display sizes and states. Macros are most repeatable when targets start from the same screen and state.

## Scope and limitations

AOAv2/HID support, Android system-key behavior and pointer visibility depend on the target firmware and USB hardware. ADB cannot be authorized before USB debugging exposes an ADB interface, and KeyProg cannot bypass host USB permission or target RSA consent. A powered hub and reliable cables are important for simultaneous connections. The application is not presented as a full MDM, screen mirror or universal Android control solution. Inspect device responses, especially when initial states differ.

USB Gadget HID remains experimental and separate from the operational Android USB Host workflow.

## Evaluation criteria

The following are proposed validation criteria, not published test results or performance guarantees.

- AOAv2 connection reliability across representative devices.
- Number of simultaneously HID-ready devices on each host, hub and cable combination.
- Consistency of keyboard and mouse input across a connected batch.
- Recovery after USB re-enumeration, permission prompts and interrupted connections.
- ADB public-key presentation and target-approved authentication where supported.

## Publication scope

This case study is documentation only. No source code, customer information, internal configuration data, USB logs, keys or executable builds are included.
