# Aetherium Diagnostics

A local-first Minecraft client diagnostics mod. Initial target: **Minecraft Java 1.20.1 + Fabric**.

> **Status: early alpha / first implementation.** This is a working foundation, not the complete feature set from the design. Freeze detection and local report export are implemented as an initial pass. Crash attribution, deep Mixin conflict analysis, session comparison and ports to newer Minecraft versions are not implemented yet.

## Current features
- Client-only Fabric entrypoint.
- Press **K** to open the diagnostics screen.
- Bounded in-memory event history (maximum 600 events).
- Records periodic client heartbeats, dimension changes and screen changes.
- Independent watchdog detects a stalled client tick (5 seconds) and captures a bounded JVM thread dump.
- Manual local report generation.
- Local JSON and self-contained HTML reports.
- Basic report viewer in `viewer/index.html` that imports a local JSON file without uploading it.
- Detects a leftover active-session marker on next launch and records a possible interrupted session.

## Not implemented yet
- Reliable attribution of a crash to a specific mod.
- Capturing every Minecraft crash path. Some fatal JVM/process failures cannot be intercepted by a client mod.
- Automatic collection of raw `latest.log` (intentionally omitted for privacy in this alpha).
- Detailed Mixin transformation graph.
- Session-to-session comparison UI.
- Forge / NeoForge support.
- Minecraft versions other than 1.20.1.
- Full French localization and polished GUI.

## Requirements
- Minecraft Java Edition 1.20.1
- Fabric Loader
- Fabric API 0.92.13+1.20.1
- Java 17

## Build
The project uses Fabric Loom 1.6 and Gradle 8.8. On a machine with internet access and Java 17 installed, run `gradle build`. The mod JAR is created in `build/libs/`.

A GitHub Actions workflow is included. Push the project to GitHub; the workflow builds the mod and publishes the JAR as a downloadable workflow artifact. This is useful when developing from a Chromebook without a local Java/Gradle toolchain.

## Install
Copy the built JAR into the Minecraft instance's `mods` folder. Install Fabric Loader and Fabric API for Minecraft 1.20.1 first.

## Local data
Reports are saved under `.minecraft/aetherium/reports/`. Each report currently contains `report.json` and `report.html`.

## Privacy
Aetherium does not send reports anywhere. It does not create an account or use telemetry. Reports include system properties, installed mod identifiers/versions, event history and (for freeze reports) JVM thread names and stack traces. Review a report before sharing it because stack traces and environment metadata can reveal local details.

## License
MIT. See `LICENSE`.
