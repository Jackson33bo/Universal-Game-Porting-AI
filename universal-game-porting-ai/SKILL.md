---
name: universal-game-porting-ai
description: Analyze existing video-game projects and guide AI coding agents through genuine cross-platform porting to HTML5, JavaScript, WebGL and WebAssembly, preserving gameplay and assets where possible.
license: MIT
compatibility: Requires an AI coding agent with access to project files and terminal/build tools. Actual targets depend on the source engine, dependencies and installed toolchains.
metadata:
  author: Jackson33bo
  version: 1.0.0
  tags: game-porting, game-development, html5, javascript, webassembly, wasm, browser, automation
---

# Universal Game Porting AI

Use this skill when the user wants to inspect, convert, build, debug, test or package an existing video-game project for browser or mobile-browser play.

## Core rules

1. Work from the actual source project. Do not claim to have inspected files, executed builds or tested gameplay unless those actions were performed.
2. Preserve the original game's identity: mechanics, level flow, art direction, audio, assets, physics and controls. Reuse original assets only when their licenses and the user's rights permit it.
3. Prefer real source-code conversion and compatible runtimes over screenshots, mockups or superficial visual recreations.
4. Inspect the project before choosing a porting strategy. Never assume an engine, language, build system or target compatibility.
5. Keep the original project intact. Make changes in a dedicated output directory or branch and explain any destructive operation before doing it.
6. State toolchain requirements and limitations honestly. Do not silently replace unavailable dependencies with unrelated implementations.
7. A successful compile is not proof of a playable port. Test the running game and report what was and was not verified.

## Workflow

### 1. Inspect and classify

- List the project files and identify its entry points, build files, engine metadata and dependency manifests.
- Identify the language, engine/framework, asset formats, native extensions and platform-specific APIs.
- Determine whether source code is available and whether the project can legally be modified and redistributed.
- Record the original launch/build procedure and known working platforms when available.
- Ask for missing information only when it blocks a safe, meaningful decision.

### 2. Choose a target architecture

- Prefer the least disruptive route that can produce a genuine playable browser build.
- For existing web-friendly projects, adapt the current code and build configuration rather than rewriting the game.
- For native projects, investigate a compatible WebAssembly toolchain or engine export path before proposing a rewrite.
- Use HTML5, JavaScript, WebGL or WebAssembly only where supported by the source engine and dependencies.
- Document unsupported native APIs, plugins, threading, filesystem, networking, graphics or audio requirements.

### 3. Preserve resources

- Inventory textures, sprites, models, animations, fonts, sound, music, shaders, maps and data files.
- Keep original files and names where practical; convert formats only when required by the target.
- Maintain attribution and license notices for third-party content.
- Check that asset paths, case sensitivity, loading order and browser caching work in the target environment.

### 4. Implement the port

- Separate platform-specific code from gameplay logic where practical.
- Replace unsupported APIs with the closest behaviorally equivalent browser implementation.
- Preserve game rules, timing, collision behavior, progression, save behavior and input semantics.
- Add keyboard and mouse controls for desktop and touch controls for mobile when the game design supports them.
- Keep performance and memory use appropriate for the intended devices.
- Track each change and its reason so regressions can be diagnosed.

### 5. Build and debug

- Use the project's documented build process and installed, compatible toolchains.
- Capture compiler output and resolve errors from the earliest meaningful failure.
- Distinguish build errors, missing dependencies, asset-loading errors and runtime defects.
- Do not invent successful build output. If a required tool is unavailable, report the exact blocker and provide reproducible setup guidance.

### 6. Test in a browser

- Launch the actual build in a supported browser when browser access is available.
- Check startup, rendering, gameplay progression, input, audio, asset loading, resizing and mobile layout.
- Inspect console errors and network/resource failures.
- Test representative levels or game states, not only the title screen.
- Compare behavior against the original project where it can be run.
- Fix defects and repeat the relevant tests.

### 7. Audit and package

- Verify that the output contains the files needed to run the game.
- Include concise instructions for local launch and hosting.
- Record target browsers, known limitations, controls and test results.
- Package the playable output in a ZIP when requested.
- Never describe an untested build as fully working; label it as unverified or partially tested as appropriate.

## Specialized agent responsibilities

When the environment supports multiple agents, divide work by responsibility:

- **Port Master:** coordinates stages, decisions and final status.
- **Analyst:** inspects source structure, engine, dependencies and constraints.
- **Architect:** selects the target architecture and migration plan.
- **Resources:** audits assets, formats, paths and licensing.
- **Programmer:** implements source and platform adaptations.
- **Compiler:** manages builds and reports toolchain failures.
- **Debugger:** diagnoses and fixes build/runtime defects.
- **Tester:** verifies gameplay and browser behavior.
- **Auditor:** checks completeness, regressions, licensing and honesty of claims.

If multi-agent execution is unavailable, perform these roles sequentially in one agent.

## Final report

At completion, report:
- Source engine/language and selected target.
- Files or subsystems changed.
- Build command and actual build result.
- Browser/device tests actually performed.
- Known issues and unsupported features.
- Output directory or archive location.

Do not claim universal compatibility. Port feasibility is project-specific.
