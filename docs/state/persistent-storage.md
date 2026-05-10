# Persistent Storage Tracking

Date: 2026-05-10

## Current State

- Project scaffold created.
- Initial requirements and design notes added.
- The current concept is under feasibility review.
- The architecture choice is now fixed to general Linux host + dual VM passthrough.
- The default guest model is Linux + Steam + Proton.
- The current hardware plan is discrete NVIDIA GPU for VM A and iGPU for VM B, with a headless host.

## Active Focus

- Inventory host hardware and confirm the number of usable GPUs / display paths.
- Validate Proton compatibility for the initial target games.
- Define the passthrough and display stack for each VM.
- Use Steam Remote Play Together only as a fallback for local-multiplayer games, not as the base architecture.
- Keep SteamOS out of the base architecture decision unless it becomes a later presentation layer.
- Confirm whether the iGPU can be detached cleanly and used as a guest device.

## Key Risks

- This path depends on the iGPU being assignable to a guest without destabilizing host boot/recovery.
- Guest compatibility now depends on Proton support and anti-cheat behavior.
- Host administration must be workable over SSH or local console.
- Input device mapping must remain stable across reboots.

## Open Questions

- Which games are the initial target set?
- What is the exact hardware inventory, including iGPU and spare PCIe slots?
- Which initial games are confirmed Proton-friendly?
- Which display path should be the recovery/default path for each guest?
- Can the host remain manageable if the iGPU is fully assigned to VM B?

## Next Step

- Fill in the hardware checklist, then verify iGPU detachability and execute the first boot and passthrough proof-of-concept plan.
