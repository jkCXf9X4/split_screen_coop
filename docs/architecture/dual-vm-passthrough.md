# Dual VM Passthrough Architecture

Date: 2026-05-10

## Goal

Run two separate game sessions on one Linux host by assigning dedicated GPU hardware to each VM and keeping the host itself out of the critical rendering path.

## Proposed Topology

- Linux host with libvirt/KVM/QEMU.
- Host managed headless over SSH or local console.
- Discrete NVIDIA GPU assigned to VM A.
- Integrated GPU assigned to VM B if the firmware and driver stack allow clean passthrough.

## Expected Guest Model

- Steam Linux clients in each guest with Proton enabled for Windows-only games.
- Each VM gets its own Steam account and controller.
- Each VM is treated as a full machine, not a nested game instance inside the host.

## Display Plan

- Primary option: full GPU passthrough to each guest, with host-side viewing through a VM display tool or remote console.
- Candidate tool: Looking Glass for low-latency guest-to-host viewing when the guest OS is supported.
- Fallback: libvirt graphics output such as SPICE or VNC for management and recovery.

## Input Plan

- One controller per VM.
- USB controllers or USB devices should be assigned in a way that keeps inputs isolated.
- Do not rely on shared host keyboard/mouse unless it is only for administration.

## Networking Plan

- Each VM should have normal network access for Steam and game traffic.
- Host networking should remain simple until game compatibility requires more advanced routing.

## Why This Path

- It preserves clean separation between two game sessions.
- It avoids trying to multiplex one consumer GPU across two fully accelerated game instances.
- It keeps the design understandable and testable.

## Main Risks

- This architecture depends on the iGPU being assignable to a guest without breaking host management.
- If the iGPU cannot be cleanly detached, the second guest loses its GPU path.
- Game compatibility becomes more game-specific because Proton is a compatibility layer, not a guarantee.
- Anti-cheat or launcher requirements may still block some games.
- The second guest may be weaker if the iGPU is substantially slower than the discrete GPU.

## Next Design Questions

- Can the iGPU be detached cleanly and reliably at boot?
- Which first target games are known to run well on Linux with Proton?
- Which guest display tool should be the default recovery path?
- What controller assignment method is easiest to keep stable across reboots?
