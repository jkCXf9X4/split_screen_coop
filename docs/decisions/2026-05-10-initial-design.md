# Initial Design Decision Log

Date: 2026-05-10

## Decision 1: Do Not Assume One Shared Steam Library Can Serve Two Active Sessions

Steam Family Sharing / Family Library Sharing does not allow two users to access the same shared library at the same time. Steam Families allows shared access, but simultaneous play requires multiple copies of the game in the family library.

Implication:

- The current idea cannot rely on a single shared license for two concurrent game instances.

## Decision 2: Treat Graphics Output as a Separate Problem from Game Licensing

The missing graphics output layer is not the core blocker. A guest VM can be presented on the host with a tool such as Looking Glass or with libvirt VNC/SPICE, including fullscreen client display.

Implication:

- Presentation is solvable, but only after a guest has a usable graphics path.

## Decision 3: Treat Single-GPU NVIDIA Virtualization as High Risk

On a single consumer NVIDIA GPU, two fully accelerated virtual game instances are unlikely to be practical without hardware or driver support for GPU virtualization or pass-through. NVIDIA's supported vGPU lists are centered on data-center and workstation-class cards, not typical GeForce devices.

Implication:

- The design should not assume one physical NVIDIA GPU can cleanly back two game-ready VMs.

## Decision 4: Use a Feasibility-First Development Plan

The next design pass should compare:

- single-instance local co-op via split-screen or Remote Play Together,
- two-instance virtualization with extra GPU or supported vGPU hardware,
- two desktop sessions with software rendering for the non-primary session.

Implication:

- We should pick the smallest architecture that satisfies the game list instead of designing around a preferred implementation prematurely.

## Decision 5: Treat Steam Remote Play Together as a Local-Multiplayer Transport, Not a Two-Instance Strategy

Remote Play Together can let additional players join a host running a single copy of a game, and each player can use their own controller. It is useful when the game supports local co-op, split-screen, or another shared-session mode.

Implication:

- This is a viable fallback for couch co-op games, but it does not solve the need for two independent game clients on one PC.

## Decision 6: Treat SteamOS as a Host UX Candidate, Not a Solves-Everything Platform

SteamOS is a Linux-based gaming-focused operating system built by Valve. Valve officially ships it on Steam Deck and is expanding support to additional handhelds, with broader device support still in progress.

Implication:

- SteamOS can fit the controller-first, game-launcher side of this project.
- SteamOS does not remove the licensing limit, and it does not make single-GPU dual-instance virtualization practical by itself.
- If the project needs heavy VM orchestration, SteamOS is probably less convenient than a general-purpose Linux host.

## Decision 7: Select General Linux Host + Dual VM Passthrough as the Base Architecture

The project will proceed with a general-purpose Linux host, libvirt/KVM/QEMU for virtualization, and a separate GPU path for each game VM.

Implication:

- The host becomes the orchestration layer, not the gaming runtime.
- Each guest should be treated as a standalone machine with its own GPU assignment and controller.
- The first implementation work should focus on hardware inventory, IOMMU grouping, and guest boot/display proof-of-concept.

## Decision 8: Use Linux Guests with Steam + Proton as the Default Guest OS

Each guest VM will boot a Linux desktop and run Steam natively, with Proton enabled for Windows-only games when needed.

Implication:

- This keeps the host and guest stack aligned and avoids an extra Windows licensing layer.
- Game selection now needs to be filtered by Proton compatibility and anti-cheat behavior.
- If a specific target game does not run well under Proton, that game becomes a candidate for an exception rather than the default path.

## Decision 9: Do Not Plan on Splitting a Single Consumer NVIDIA GPU Between Two Game Guests

Libvirt passthrough is one-device-per-guest, and NVIDIA vGPU sharing requires supported vGPU-capable hardware and software. For a typical GeForce-class gaming card, splitting one physical GPU between two gaming VMs is not a viable baseline plan.

Implication:

- The practical options are whole-device passthrough with one GPU per guest, or moving to supported vGPU hardware if true GPU sharing is required.

## Decision 10: Use the iGPU as the Second Guest Path and Keep the Host Headless

If the machine has a usable integrated GPU, the project will treat it as the second guest's display device and keep the host managed through SSH or local console rather than reserving the iGPU for the host desktop.

Implication:

- The discrete NVIDIA card can go to one guest.
- The iGPU can go to the second guest if it can be detached cleanly.
- The host becomes an orchestration layer with no requirement to keep a local desktop on the iGPU.

## Follow-up Questions

- Which games are the first target set?
- Is a second GPU acceptable if the single-GPU plan stalls?
- Is the goal true simultaneous independent instances, or just local couch co-op on one machine?
- Which games in the target list support local multiplayer or split-screen well enough to make Remote Play Together viable?
