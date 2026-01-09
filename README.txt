FREAX-TV Core

FREAX-TV Core is the base kernel for FREAX television operating systems.
It provides the minimal low-level functionality required to boot and
run FREAX-based TV distributions.

The kernel is designed for ARM64 systems and runs in a bare-metal
environment without relying on any existing operating system.

Main characteristics:
- Standalone ARM64 kernel
- Custom boot entry and memory layout
- Assembly to C kernel transition
- Early console output via UART
- Common base for all FREAX TV distributions

Current implementation:
- Boots on QEMU (ARM64 virt machine)
- Single-core execution
- No multitasking, no MMU, no drivers beyond early output

FREAX-TV Core is intended to be extended with device drivers,
framebuffer support and a television-oriented user interface.

