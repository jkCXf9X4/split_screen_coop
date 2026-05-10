# Initial Setup Requirements

Date: 2026-05-10

## Problem Statement

Build a same-PC setup for playing online co-op games with two local controllers and two separate player instances.

## Goal

- Run two independent game sessions on one physical gaming PC.
- Present each session clearly enough for local play.
- Keep the workflow documented so the design can evolve without losing context.
- Prefer a Linux host with two guest machines that each have dedicated graphics resources.
- Prefer Linux guests running Steam with Proton unless a target game forces a different choice.
- Use the discrete GPU and iGPU as the two guest rendering paths if the hardware allows it.

## Constraints

- Single physical PC.
- NVIDIA GPU in the host machine.
- Preference for Linux-based host stack.
- Persistent storage tracking is mandatory for every meaningful change.

## Early Assumptions to Verify

- Steam licensing will permit the target play model.
- The host can provide separate graphics output for each session.
- Input devices can be isolated one controller per session.
- Steam Remote Play Together may be useful only if the target game supports local multiplayer or split-screen play.
- The system has enough GPU hardware for two passthrough guests plus host administration.
- The first guest OS choice is Linux with Steam + Proton unless a target game proves incompatible.
- The iGPU can be cleanly detached and assigned to a guest.

## Acceptance Criteria for the First Design Pass

- The chosen architecture is explicitly documented.
- The licensing model is understood and no longer assumed.
- The display/rendering path for each session is identified.
- The input routing plan is identified.
- The persistent state record reflects current risks and next steps.
