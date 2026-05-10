# Hardware and Proof-of-Concept Checklist

Date: 2026-05-10

## Hardware Inventory

- CPU model:
- Motherboard model:
- BIOS/UEFI version:
- Integrated graphics available and enabled:
- Discrete GPU A:
- PCIe slot layout:
- USB controller layout:
- Storage devices available:

## Host Requirements to Confirm

- IOMMU support enabled in firmware.
- VT-d or AMD-Vi enabled.
- UEFI boot available.
- Host can be managed headless over SSH or local console.
- iGPU can be detached for guest use without breaking host boot or recovery.
- GPU devices fall into workable IOMMU groups.

## Guest Planning

- Guest A OS: Linux + Steam + Proton
- Guest B OS: Linux + Steam + Proton
- Guest A GPU:
- Guest B GPU: iGPU
- Guest A controller path:
- Guest B controller path:
- Guest display tool:
- Guest recovery console:

## Proof of Concept Sequence

1. Boot the Linux host with IOMMU enabled.
2. Verify the host can see the discrete GPU, iGPU, and their IOMMU groups.
3. Confirm the host can remain usable headless or via SSH after disabling local display ownership.
4. Create one VM on the discrete GPU and confirm passthrough works.
5. Create the second VM on the iGPU if the device can be detached cleanly.
6. Confirm both guests can boot together.
7. Add controller routing.
8. Add Steam and verify game launch behavior.

## Blockers to Record Immediately

- No separate GPU for the second guest.
- iGPU cannot be detached cleanly.
- Host loses its own usable display path.
- Guest OS cannot run the target games reliably.
- Target games do not run acceptably under Proton.
- Input devices cannot stay isolated across reboots.
