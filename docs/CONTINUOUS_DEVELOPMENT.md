# VANTHERA continuous-development operating protocol

## Purpose
Develop VANTHERA as a general-purpose, voice-first Android action agent with bounded autonomy and independently verified outcomes. Do not interpret it as an Instagram-only automation tool.

## Current state
The repository is private and independent of Astra. Its README describes a repository foundation, not a functioning Android application. The repository currently has governance files but no verified Android build. Do not claim a build, application, agent runtime, or device capability exists until implemented and tested.

Bootstrap branch: `automation/continuous-development-bootstrap`.

## Continuous engineering loop
1. Read `AGENTS.md`, README, architecture/security docs, open issues and latest commits.
2. Choose the highest-priority small vertical slice.
3. Create a task branch from current `main`.
4. Implement typed contracts and tests before adding app integrations.
5. Run unit tests, static checks, Android build, emulator tests and device tests as available.
6. Verify behaviour independently; an issued action is not proof of success.
7. Commit focused changes and open a pull request. Never merge or publish without owner approval.
8. Update the project checkpoint with verified evidence and choose the next independent task.

## Initial milestone sequence
- M0: project/build audit and architecture baseline.
- M1: reproducible Kotlin/Android/Compose build and CI.
- M2: typed goal, plan, task, action, result, and task-state contracts.
- M3: deterministic policy engine, capability registry, authorization and cancellation.
- M4: mock capability and end-to-end observe/plan/authorize/act/verify/recover flow.
- M5: Android platform adapters and bounded screen/UI perception.
- M6: voice input/output, interruption and accessible task feedback.
- M7: local persistence, task history, privacy controls and background scheduling.
- M8: progressively expand integrations and measure reliability, safety, latency and recovery.

## CI versus autonomous coding
GitHub Actions provides scheduled and event-driven validation; it does not independently invent or implement tasks. Codex or another authorized coding agent performs implementation within its available plan, usage allowance, repository permissions, and execution environment. Do not promise unattended cloud coding when the current account does not support it.

## Required report
State: objective; branch; files; design decisions; commands; tests and actual results; security review; remaining limitations; next task. Mark physical-device behaviour separately from emulator or CI results.
