# Universal Game Porting AI — SkillHQ

An AI-agent skill for inspecting existing game projects and guiding genuine ports to browser technologies.

## What it helps with

- Source-project and dependency analysis.
- Porting architecture decisions for HTML5, JavaScript, WebGL and WebAssembly.
- Preserving gameplay, assets, audio and controls.
- Build and compilation troubleshooting.
- Browser runtime testing and iterative debugging.
- Packaging and documenting playable outputs.

The skill is a workflow and instruction set. It does not itself bundle game engines, compilers, browser automation, proprietary SDKs or AI models. The connected agent must have access to the project and the tools needed for the requested work.

## Installation

Install this skill using the SkillHQ instructions for your AI agent. The skill entry point is `SKILL.md`.

## Usage examples

Ask your agent:

- “Inspect this game project and tell me the best realistic browser-porting route.”
- “Port this existing project to HTML5 while preserving its gameplay and assets.”
- “Build the browser target, fix the errors, and report what you actually tested.”
- “Audit this port for missing assets, broken controls and runtime errors.”

## Requirements and limitations

A coding agent needs access to the project files. Building and testing may also require Git, a terminal, a supported browser, engine export tools and project-specific dependencies. Compatibility depends on the source project and available toolchains; not every game can be ported automatically.

## License

MIT. Third-party dependencies and game assets retain their own licenses. Only port or redistribute content you are authorized to use.
