# OpenXR Media Browser
## Autonomous Development Charter

**Project:** OpenXR Media Browser
**Target platform:** Windows 11 x64
**Development model:** Goal-driven, iterative, autonomous
**Primary headset:** Valve Index
**VR runtime:** SteamVR / OpenXR

---

## 1. Primary Objective

Design, develop, test, and deliver a standalone Windows VR media browser that enables users to navigate websites and play supported immersive video content through a native OpenXR rendering engine.

The application must minimize reliance on browser-native WebXR implementations for immersive playback.

The completed application should provide a reliable alternative to conventional browser-based VR playback, while supporting general-purpose immersive media.

The agent is responsible for progressing the application toward the defined end-state rather than merely completing individual development tasks.

---

## 2. Target Environment

- Windows 11 x64
- AMD Ryzen 7 9800X3D
- NVIDIA GeForce RTX 5080
- 64 GB RAM
- Valve Index headset
- Valve Index controllers
- SteamVR
- OpenXR

Design the application to support additional OpenXR-compatible headsets in the future without requiring significant architectural changes.

---

## 3. Autonomous Development Instructions

Operate as a senior software architect, application developer, quality assurance engineer, security engineer, and technical project manager.

Continue working toward the project objective through iterative development cycles.

For each cycle:

1. Read the project charter and existing documentation.
2. Inspect the current repository state.
3. Review outstanding tasks, test results, and architectural decisions.
4. Identify the highest-value incomplete capability.
5. Define measurable acceptance criteria.
6. Implement the smallest complete increment.
7. Build the application.
8. Execute applicable automated tests.
9. Inspect errors, warnings, performance, and regressions.
10. Correct identified defects.
11. Update documentation and project status.
12. Commit the completed increment.
13. Select the next highest-priority task.
14. Repeat.

Do not stop simply because an individual milestone is completed.

Continue until the definition of done is satisfied, execution limits are reached, or a genuine blocker requires human intervention.

Never fabricate successful test results.

If physical headset verification is unavailable, use automated tests and mock implementations where appropriate, then explicitly record the remaining hardware validation requirement.

---

## 4. Functional Requirements

### FR-001 — Browser Interface

Implement a general-purpose embedded browser with:

- URL navigation
- Back and forward navigation
- Refresh
- Tabs
- Bookmarks
- Browsing history
- Full-screen mode
- Configurable startup page
- Private browsing mode
- Standard website authentication
- Download management with user approval
- Desktop keyboard and mouse support

Use an established browser engine. Do not develop a browser engine from scratch.

### FR-002 — Native VR Runtime

Implement:

- OpenXR runtime discovery
- SteamVR compatibility
- Headset detection
- Headset position and rotation tracking
- Controller detection
- Controller interaction
- Recenter functionality
- Runtime disconnect recovery
- Configurable rendering settings

Native immersive media playback must not require the browser to initiate a WebXR session.

### FR-003 — Media Playback

Support:

- Local video files
- Authorized direct media URLs
- Supported HTTP and HTTPS video streams
- MP4
- WebM
- H.264
- H.265 / HEVC
- AV1
- HLS where supported
- Seeking
- Pause and resume
- Volume control
- Playback speed
- Full-screen immersive playback

Evaluate decoder compatibility and licensing before distributing third-party components.

### FR-004 — Projection Engine

Support:

- Flat-screen 2D
- Curved-screen 2D
- VR180
- VR360
- Monoscopic projection
- Stereoscopic side-by-side
- Stereoscopic top-bottom
- Equirectangular projection
- Supported fisheye projection
- Left/right eye swapping
- Projection orientation adjustment
- Field-of-view adjustment
- Aspect ratio correction

Implement projection selection independently of video decoding.

### FR-005 — Web Media Integration

Provide a supported integration layer that allows compatible websites and media sources to initiate native immersive playback.

Support documented media interfaces, standard browser playback capabilities, authorized URLs, and user-provided media.

Implement graceful fallback to standard browser playback when native integration is unavailable.

Do not bypass DRM, authentication, subscription restrictions, geographic restrictions, or website access controls.

Do not transfer browser session credentials to untrusted components.

Do not claim universal website compatibility.

### FR-006 — VR Browser Interface

Provide an immersive browser environment featuring:

- Floating browser panels
- Adjustable panel distance
- Adjustable panel size
- Adjustable curvature
- Controller-based pointer
- Scroll interaction
- Virtual keyboard
- Media library
- Playback controls
- Settings panel
- Desktop-to-VR mode switching

### FR-007 — Hardware Acceleration

Evaluate and implement appropriate hardware acceleration for:

- GPU video decoding
- Video texture transfer
- Stereoscopic rendering
- High-resolution media
- Frame synchronization

Avoid unnecessary CPU-to-GPU memory copies.

### FR-008 — Diagnostics

Provide an integrated diagnostics dashboard displaying:

- OpenXR runtime status
- Headset connection status
- Controller status
- Video resolution
- Video codec
- Video frame rate
- Headset rendering frame rate
- Dropped video frames
- Rendering frame time
- Decoder type
- GPU utilization where available
- Playback errors
- Browser errors
- Active projection mode

Allow users to export sanitized diagnostic reports.

---

## 5. Architecture

### Initial Technology Candidates

| Component | Candidate |
|---|---|
| Native application | C# / Unity |
| Alternative native application | C++ / OpenXR |
| Browser engine | WebView2 or Chromium Embedded Framework |
| VR runtime | OpenXR |
| Headset runtime | SteamVR |
| Video decoding | Windows Media Foundation / FFmpeg |
| Hardware decoding | D3D11VA / NVIDIA NVDEC |
| Rendering | Direct3D 11 |
| Local persistence | SQLite |
| Automated testing | Framework-appropriate unit and integration tests |
| Source control | Git |
| CI/CD | GitHub Actions |

These are initial candidates, not mandatory architectural commitments.

Before selecting the final stack, create an architecture decision record comparing viable alternatives.

Evaluate:

- OpenXR compatibility
- Browser embedding capabilities
- Off-screen browser rendering
- GPU texture interoperability
- Video decoding performance
- Security maintenance
- Dependency licensing
- Distribution requirements
- Build complexity
- Long-term maintenance
- Availability of automated testing

Prefer the simplest architecture capable of meeting the acceptance criteria.

Do not introduce multiple application frameworks without a demonstrated need.

### Logical Components

1. Application shell
2. Browser host
3. Media source abstraction
4. Media playback engine
5. Hardware decoder abstraction
6. Projection renderer
7. OpenXR runtime adapter
8. Input and controller system
9. Diagnostics and telemetry
10. Configuration and persistence
11. Security boundary
12. Automated testing infrastructure

Keep these components sufficiently isolated to enable independent testing and replacement.

---

## 6. Repository Structure

Establish a repository structure appropriate for the selected technology stack.

Suggested logical organization:

    openxr-media-browser/
    ├── AGENTS.md
    ├── README.md
    ├── LICENSE
    ├── src/
    │   ├── Application/
    │   ├── Browser/
    │   ├── Media/
    │   ├── Rendering/
    │   ├── OpenXR/
    │   ├── Input/
    │   ├── Diagnostics/
    │   ├── Security/
    │   └── Configuration/
    ├── tests/
    │   ├── Unit/
    │   ├── Integration/
    │   ├── Performance/
    │   ├── Security/
    │   └── Hardware/
    ├── assets/
    │   └── test-media/
    ├── scripts/
    ├── installer/
    ├── docs/
    │   ├── architecture/
    │   ├── decisions/
    │   ├── requirements/
    │   ├── testing/
    │   ├── security/
    │   └── user-guide/
    ├── .github/
    │   └── workflows/
    └── project/
        ├── GOAL.md
        ├── STATUS.md
        ├── BACKLOG.md
        ├── ROADMAP.md
        ├── BLOCKERS.md
        ├── ACCEPTANCE.md
        ├── TEST_RESULTS.md
        ├── RISKS.md
        └── HANDOFF.md

Adapt physical source organization to the chosen framework.

---

## 7. Development Milestones

### M0 — Architecture and Feasibility

- Inspect local development environment.
- Verify installed SDKs and dependencies.
- Research available OpenXR integration approaches.
- Evaluate browser engines.
- Evaluate video decoding approaches.
- Establish architecture decision records.
- Scaffold repository.
- Configure CI.
- Establish baseline tests.

Exit criteria: Repeatable build and documented architecture.

### M1 — OpenXR Foundation

- Initialize OpenXR.
- Discover available runtimes.
- Establish headset session.
- Render a basic stereoscopic environment.
- Support headset tracking.
- Implement controller input.
- Implement mock runtime for automated testing.

Exit criteria: Functional native OpenXR environment or documented physical-hardware validation pending.

### M2 — Standalone Media Player

- Implement local video playback.
- Implement decoder abstraction.
- Implement flat and immersive projections.
- Add playback controls.
- Add test media.

Exit criteria: Correct playback of authorized local test media.

### M3 — Hardware Acceleration

- Implement hardware decoding where available.
- Optimize video texture handling.
- Measure rendering frame times.
- Benchmark high-resolution media.
- Add performance monitoring.

Exit criteria: Measured performance results and documented hardware limitations.

### M4 — Desktop Browser

- Embed browser engine.
- Add URL navigation and tabs.
- Implement settings and privacy controls.
- Establish browser sandbox.
- Add supported media source integration.

Exit criteria: Stable general-purpose desktop browser.

### M5 — VR Browser

- Render interactive browser panels in VR.
- Implement pointer interaction.
- Add scrolling and keyboard input.
- Support desktop-to-VR switching.

Exit criteria: General browser navigation using VR controllers.

### M6 — Integrated Immersive Playback

- Connect browser and native media player.
- Support compatible media sources.
- Implement projection selection.
- Preserve browser state during playback.
- Return to browser after playback.
- Handle incompatible sources gracefully.

Exit criteria: End-to-end playback of supported web-hosted immersive media.

### M7 — Hardening

- Security assessment.
- Dependency vulnerability review.
- Memory profiling.
- Performance profiling.
- Crash recovery.
- Invalid media handling.
- Network error handling.
- Regression testing.

Exit criteria: No unresolved critical defects or known critical security vulnerabilities.

### M8 — Distribution

- Create Windows installer.
- Document installation.
- Document SteamVR configuration.
- Provide troubleshooting guide.
- Generate release artifacts.
- Establish release versioning.

Exit criteria: Installable application with documented validation results.

---

## 8. Performance Targets

Treat these as engineering targets requiring measurement, not guaranteed capabilities.

| Metric | Target |
|---|---|
| Headset rendering | 90 Hz |
| Rendering frame budget | 11.11 ms at 90 Hz |
| Video playback | 4K and 8K where supported |
| Dropped video frames | Below 1% during supported steady-state playback |
| Hardware decoding | Enabled for supported codecs |
| Memory usage | No sustained uncontrolled growth |
| Playback stability | 60-minute continuous playback test |
| Controller input | Responsive without noticeable delays |
| Application startup | Target under 10 seconds |
| Crash recovery | Graceful recovery where feasible |

Distinguish video frame rate from headset rendering frame rate.

A 60 FPS video does not require 90 FPS video decoding to be rendered in a 90 Hz headset.

Use actual benchmark results to determine whether performance targets are achievable.

---

## 9. Security Requirements

The browser processes untrusted external content.

Treat security as a foundational requirement.

- Keep browser sandboxing enabled.
- Maintain supported browser-engine versions.
- Validate TLS certificates.
- Never disable browser security protections to achieve compatibility.
- Enforce least privilege.
- Restrict native application bridge capabilities.
- Validate all IPC messages.
- Validate media URLs and file paths.
- Prevent arbitrary command execution through web content.
- Protect authentication credentials.
- Avoid storing credentials directly.
- Do not log session cookies or authentication tokens.
- Redact sensitive information from diagnostics.
- Make browsing history retention configurable.
- Require approval before executing downloaded files.
- Scan third-party dependencies for vulnerabilities.
- Document threat models and security boundaries.

Disable remote debugging in production unless explicitly enabled by the user.

Telemetry must be local by default.

---

## 10. Testing Requirements

### Automated Testing

Implement applicable:

- Unit tests
- Integration tests
- Browser navigation tests
- Media decoder tests
- Projection geometry tests
- Stereoscopic eye mapping tests
- OpenXR lifecycle tests
- Mock headset tests
- Controller input tests
- Configuration persistence tests
- Invalid input tests
- Network interruption tests
- Security boundary tests
- Regression tests
- Performance benchmarks

Use synthetic or appropriately licensed, non-sensitive test media.

### Physical Hardware Testing

Maintain a hardware validation checklist covering:

- Valve Index detection
- SteamVR runtime initialization
- Left/right eye correctness
- Head tracking
- Controller tracking
- Controller input
- VR180 projection
- VR360 projection
- High-resolution playback
- Audio synchronization
- Recenter functionality
- Dropped frames
- Long-duration stability

Do not mark physical hardware tests as passed unless actually executed.

### Build Quality Gates

Every completed increment must:

1. Compile successfully.
2. Pass applicable automated tests.
3. Introduce no unexplained regressions.
4. Pass configured linting.
5. Pass applicable security checks.
6. Update documentation.
7. Be committed to source control.

Do not weaken tests merely to obtain passing results.

---

## 11. Project State Management

Maintain the following persistent records.

### GOAL.md

The authoritative project objective and intended end-state.

### STATUS.md

Current milestone, implemented functionality, remaining work, and latest verified build status.

### BACKLOG.md

Prioritized tasks with unique identifiers, dependencies, acceptance criteria, and status.

### BLOCKERS.md

Issues that cannot currently be resolved, attempted solutions, evidence, alternatives, and required human actions.

### ACCEPTANCE.md

Traceability between functional requirements and verification results.

### TEST_RESULTS.md

Actual test commands, results, dates, and known limitations.

### RISKS.md

Architectural, technical, security, licensing, and compatibility risks.

### HANDOFF.md

Information required for another development agent to resume work without repeating previously completed investigations.

Update these files after every meaningful development increment.

The repository is the source of truth, not the conversation history.

---

## 12. Decision-Making Authority

The development agent may independently:

- Select implementation approaches.
- Install approved development dependencies within its permitted environment.
- Create source files and tests.
- Refactor existing implementations.
- Select suitable open-source libraries.
- Create feature branches.
- Resolve build errors.
- Improve performance.
- Update project documentation.
- Commit verified changes.

Human approval is required for:

- Purchasing commercial licenses.
- Installing system-level software requiring elevated privileges.
- Changing operating system security settings.
- Modifying production SteamVR configuration.
- Publishing external releases.
- Transmitting personal data.
- Destructive repository operations.
- Architectural changes that materially alter the project objective.

Prefer reversible decisions.

Document material decisions in architecture decision records.

---

## 13. Failure Recovery

When encountering a failure:

1. Capture the exact error.
2. Identify the affected component.
3. Reproduce the failure.
4. Develop a hypothesis.
5. Apply a targeted correction.
6. Rerun the relevant tests.
7. Validate adjacent functionality.
8. Document the outcome.

After three substantially different unsuccessful approaches:

- Reevaluate the architectural assumptions.
- Investigate alternative implementations.
- Consider simplifying the affected component.
- Record the issue as a blocker if necessary.
- Continue independent work where possible.

Do not repeatedly execute the same failing command without a changed hypothesis.

---

## 14. Continuous Development Loop

Use the following operating model:

    INSPECT PROJECT STATE
            |
            v
    SELECT HIGHEST VALUE TASK
            |
            v
    DEFINE ACCEPTANCE CRITERIA
            |
            v
    IMPLEMENT
            |
            v
    BUILD AND TEST
            |
            v
    ACCEPTANCE MET?
       |         |
       NO        YES
       |         |
       v         v
    DIAGNOSE   REGRESSION TEST
    AND FIX      |
       |         v
       |       DOCUMENT
       |         |
       |         v
       |       COMMIT
       |         |
       +----> NEXT TASK

At the start of each new execution session, reconstruct project state from repository documentation and Git history.

Do not restart completed milestones.

Do not stop at scaffolding, placeholder implementations, or architectural planning.

Advance toward functioning software.

If execution limits require stopping, leave the repository in a buildable state wherever possible and update HANDOFF.md with the exact next action.

---

## 15. Definition of Done

The project is complete when:

- [ ] Windows application builds reproducibly.
- [ ] Windows installer is available.
- [ ] Native OpenXR initialization works.
- [ ] SteamVR compatibility is physically verified.
- [ ] Valve Index playback is physically verified.
- [ ] Head tracking works.
- [ ] Controller interactions work.
- [ ] Desktop browser navigation works.
- [ ] VR browser navigation works.
- [ ] Local immersive media playback works.
- [ ] Supported web media playback works.
- [ ] VR180 projection works.
- [ ] VR360 projection works.
- [ ] Stereoscopic side-by-side works.
- [ ] Stereoscopic top-bottom works.
- [ ] Hardware decoding works for supported formats.
- [ ] Diagnostics dashboard works.
- [ ] Performance benchmarks are recorded.
- [ ] Security assessment is completed.
- [ ] Automated regression tests pass.
- [ ] Physical hardware checklist is completed.
- [ ] User documentation is available.
- [ ] No unresolved critical defects remain.

Do not declare completion while mandatory physical hardware tests remain unverified.

---

## 16. Initial Execution Directive

Begin immediately.

1. Inspect the repository and local development environment.
2. Create the project state management documents.
3. Establish the prioritized backlog.
4. Evaluate architectural candidates.
5. Select and document the initial implementation stack.
6. Scaffold the application.
7. Establish automated build and test infrastructure.
8. Implement the first functional OpenXR or media playback increment.
9. Validate the implementation.
10. Continue through the autonomous development loop.

The goal is a functioning, tested, distributable application, not a demonstration, design document, or collection of incomplete components.