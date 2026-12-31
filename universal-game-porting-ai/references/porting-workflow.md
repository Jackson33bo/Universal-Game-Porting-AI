# Porting workflow reference

## Project discovery checklist

- [ ] Identify the game engine and version, if present.
- [ ] Identify source languages and project entry points.
- [ ] Find dependency manifests, build scripts and export settings.
- [ ] Locate native plugins, platform APIs and external services.
- [ ] Inventory assets and check their licenses.
- [ ] Record the original build/run procedure.
- [ ] Define target browsers and device constraints.

## Target feasibility

| Source situation | First route to investigate |
|---|---|
| Existing HTML/JavaScript game | Adapt the current web build and resolve browser-specific issues |
| Engine with official web export | Use the engine's supported HTML5/WebAssembly export |
| C/C++ source with compatible dependencies | Evaluate an Emscripten/WebAssembly build |
| Native project with unsupported platform APIs | Identify API replacements or isolate the unsupported subsystem |
| Missing source code | Explain limitations; do not promise a genuine source port |

A route is only a hypothesis until validated against the actual project and dependencies.

## Validation checklist

- [ ] Build completes with the documented toolchain.
- [ ] Game starts in the target browser.
- [ ] Main menu and representative gameplay states render correctly.
- [ ] Player input works with the intended keyboard, mouse or touch controls.
- [ ] Audio and required assets load.
- [ ] Collision, timing and progression behave as expected.
- [ ] Resize and mobile layout are usable where claimed.
- [ ] Console and network logs have been checked.
- [ ] Known defects and untested areas are documented.

## Reporting language

Use precise status labels:

- **Built:** the build command completed successfully.
- **Launched:** the generated build was opened in a browser.
- **Tested:** named behaviors were exercised and observed.
- **Partially tested:** only the listed scenarios were checked.
- **Unverified:** no runtime test was performed.

Never treat “built” as synonymous with “tested” or “playable”.
