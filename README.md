# KeyProg

> Simultaneous control of multiple Android devices over USB using Android Open Accessory 2.0.

**Repository status:** Public project showcase · Documentation only

## Overview

KeyProg is a multi-device control application designed to streamline Android staging and provisioning. It uses Android Open Accessory 2.0 to interact with compatible Android terminals connected through a USB hub.

## Key Features

- Simultaneous interaction with multiple Android terminals.
- USB hub-based device connectivity.
- Android Open Accessory 2.0 (AOAv2) communication.
- HID-based interaction for repeatable device operations.
- Designed for batch preparation and provisioning workflows.
- Parallel input workflows using HID emulation on compatible Android devices.

## Use Cases

- Batch preparation of Android equipment.
- Repeatable device setup operations.
- Industrial mobile device staging.

## Technical Architecture

A host application coordinates communication with compatible Android devices through a USB hub and the AOAv2 protocol. Device compatibility depends on hardware and Android implementation.

A host-side application coordinates multiple Android Open Accessory 2.0 sessions through a USB hub.

```mermaid
flowchart LR
    K[KeyProg host] --> H[USB hub]
    H --> A[Android device A]
    H --> B[Android device B]
    H --> C[Android device C]
```

## Technology Stack

Android Open Accessory 2.0 (AOAv2), USB, Human Interface Device (HID) communication and deployment automation.

## Engineering Focus

USB device coordination, AOAv2 protocol handling, HID emulation and repeatable input operations. Compatibility depends on the Android device and USB hardware.

### Implementation details

KeyProg uses Android Open Accessory 2.0 (AOAv2) and Human Interface Device (HID) emulation as its primary interaction approach.

- **USB topology:** one host coordinates multiple compatible Android terminals connected through a USB hub.
- **Input layer:** HID-based operations provide a way to reproduce common interactions on connected terminals.
- **Multi-device workflow:** the host coordinates input operations across a batch rather than requiring a technician to handle each terminal separately.
- **Protocol distinction:** AOAv2/HID input is different from the shell-command and package-installation model used by ADB-based staging tools.

### Engineering and compatibility

Device enumeration, USB connection stability and consistent input behavior across terminals are central engineering concerns. Initial screen state and Android/OEM support can affect the outcome of an input sequence. Exact host runtime, USB library, session-management implementation and additional input types remain to be confirmed through current source review; no universal device compatibility is claimed.

## Operational Value

When preparing batches of Android devices, technicians often repeat the same input operations on each terminal. KeyProg coordinates HID input across compatible AOAv2 devices connected through a USB hub.

- Mutualizes repeated input operations across a batch.
- Reduces physical interaction with individual terminals.
- Supports repeatable device setup workflows on compatible hardware.

See the [workflow and operational impact case study](docs/BUSINESS-IMPACT.md) for a representative workflow, process diagrams, limitations and evaluation criteria.

## Screenshots & Demonstrations

Visual demonstrations and screenshots will be added as the public documentation evolves.

## Project Status

**Functional application.**

This repository is a public documentation showcase, not a software distribution. Source code, installers and downloadable builds are not included. Functional status does not imply universal hardware compatibility or independent certification.

## Roadmap

Expand device compatibility testing, document multi-device workflows and provide deployment demonstrations.

## Availability & Licensing

The application source code and binaries are not distributed through this repository. No software license or permission to use the underlying application is granted by this showcase.

## Author

Developed by [EddyDoss](https://github.com/EddyDoss).
