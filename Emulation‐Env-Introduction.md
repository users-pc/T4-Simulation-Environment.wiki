# Emulation Environment — Requirements and Overview

When setting up an **emulation environment**, all requirements defined in the official INET emulation documentation **must be fulfilled**. INET emulation depends on specific host capabilities and system-level networking features, and missing requirements will result in a non-functional setup.

This repository follows and aligns with the official INET documentation and examples:

- **INET Emulation User Guide**  
  https://inet.omnetpp.org/docs/users-guide/ch-emulation.html

- **INET Emulation Video Streaming Showcase**  
  https://inet.omnetpp.org/docs/showcases/emulation/videostreaming/doc/index.html


## Requirements Summary

- **Linux is required**  
  INET emulation relies on **TAP interfaces**, which are natively supported on Linux systems. Other operating systems do not reliably support the required networking features.

- **Network permissions and system support**  
  Creating and managing TAP interfaces requires sufficient privileges (typically root). All kernel, networking, and dependency requirements described in the INET emulation documentation must be met.

- **Correct INET build and configuration**  
  INET must be built and configured with emulation support enabled, following the official user guide. Incorrect or incomplete configuration will prevent emulation from working.


## Linux and TAP Interfaces

INET emulation connects simulated nodes with real host applications using **TAP interfaces**.

- TAP interfaces behave like virtual Ethernet devices.
- They require Linux kernel networking support.
- The host system must be configured to route or bridge traffic between TAP interfaces and the real network when necessary.

This Linux and TAP dependency is a fundamental part of the INET emulation architecture.


## Simulation vs. Host Emulation

For an emulation setup, it is necessary to decide:

- **Which components are simulated**  
  (e.g., network topology, protocols, traffic behavior)

- **Which components are executed on the host system**  
  (e.g., real applications, system network stack, external tools)

Emulation integrates these two domains by forwarding traffic between the host and the simulation through TAP interfaces.

