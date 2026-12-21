# Initial Development Roadmap

This is a proposed sequence, not a report of completed implementation.

## Milestone 0 — Repository and build foundation
- [ ] Confirm repository settings and ownership.
- [ ] Add Android Gradle project and wrapper.
- [ ] Select compatible JDK, AGP, Kotlin and SDK versions.
- [ ] Establish CI compilation workflow.
- [ ] Add baseline unit-test configuration.

## Milestone 1 — Typed agent contracts
- [ ] Goal and task models.
- [ ] Plan and step state models.
- [ ] Typed action request/result contracts.
- [ ] Capability registry interfaces.
- [ ] Cancellation and bounded retry semantics.

## Milestone 2 — Safe execution runtime
- [ ] Risk classification and authorization policy.
- [ ] Execution router.
- [ ] Audit events without sensitive payload leakage.
- [ ] User-visible pause and stop controls.

## Milestone 3 — Observation and verification
- [ ] Active app and screen-state observation.
- [ ] UI hierarchy adapter.
- [ ] OCR/perception interface.
- [ ] Independent post-action verifier.
- [ ] Failure taxonomy and recovery.

## Milestone 4 — First real capability
- [ ] Select a low-risk, testable Android workflow.
- [ ] Implement through the least-privileged suitable API.
- [ ] Test on emulator and physical device.
- [ ] Measure success, latency and failure modes.

## Milestone 5 — Expand
- [ ] Local persistence and task context.
- [ ] Voice input/output adapters.
- [ ] Additional application and system capability modules.
- [ ] Cross-app workflows.
- [ ] Repeatable end-to-end benchmark suite.
