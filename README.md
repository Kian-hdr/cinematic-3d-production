<p align="center"><strong>Cinematic 3D Production</strong></p>

An agent skill for modeling standalone 3D parts and taking cinematic stills or films from brief to verified delivery. It guides tool selection, editable asset preparation, cinematic capture, and final checks.

The skill is a production guide. It does not include Blender, Unreal Engine, paid assets, credentials, or a render farm. It scales from one still to a multi-shot film and keeps project-specific formats, providers, budgets, and approvals in the user's brief.

Version **1.2.0** adds tool selection for new mechanical parts, existing Blender scenes, and Unreal capture. See [validation scope](VALIDATION.md).

<p align="center">
<a href="https://github.com/Kian-hdr/cinematic-3d-production-skill/releases/download/v1.2.0/Cinematic_3D_Production_v1.2.0.zip"><img src="docs/assets/downloads/download_1.svg" width="240" height="48" alt="Download ZIP"></a>
</p>

[skill ZIP · v1.2.0](https://github.com/Kian-hdr/cinematic-3d-production-skill/releases/download/v1.2.0/Cinematic_3D_Production_v1.2.0.zip)

[Release notes](https://github.com/Kian-hdr/cinematic-3d-production-skill/releases/tag/v1.2.0)

## Start here

1. Paste the [setup prompt](SETUP_PROMPT.md) into a coding agent that can inspect and install software on your machine. It will install or link this skill, check existing tools and hardware, help set up missing components, and report what is actually ready.
2. Ask the agent: `Use $cinematic-3d-production to help me create a cinematic 3D render.` It will ask a short project interview and prepare a brief before production.

If you prefer manual installation, clone this repository as the skill directory:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/Kian-hdr/cinematic-3d-production-skill.git ~/.agents/skills/cinematic-3d-production
```

For Claude Code, clone into `~/.claude/skills/cinematic-3d-production` instead. A project-level installation can use `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Preserve an existing skill directory with the same name before installing; do not overwrite it. Restart or refresh the agent if it does not discover a newly installed skill. The agent must have access to the actual files and the tools needed for the work. [Codex skills documentation](https://developers.openai.com/codex/skills) and [Claude Code skills documentation](https://code.claude.com/docs/en/skills) describe their current discovery rules.

## What it covers

- A brief and adaptive intake interview for stills, films, and multiple formats
- Actual viewport boards, editable vector blocking, and a complete timed animatic for story-driven films
- Optional Sculta MCP modeling for new scripted mechanical parts, with checked STEP or GLB handoffs
- Blender scene and animation preparation, with a representative Unreal import check
- Unreal camera, lighting, effects, continuous motion capture, native-quality proof, and recoverable rendering
- Technical media checks, full visual/audio review, source retention, and delivery evidence
- Cost control through measured previews, locked shot recipes, and selective rerendering

The skill is intentionally separate from engineering validation and native simulator evidence. Cinematic effects and reconstructions must be labeled accurately when scientific or safety claims matter.

## Standalone storyboard editor

[Storyboard Studio](https://github.com/Exlumina/storyboard-studio) is a separately maintained, MIT-licensed editor from Exlumina for editable branching boards, timed references, feedback and renderer handoff. Its public package includes synthetic examples and does not start rendering automatically. It is optional and is not bundled with this workflow skill; its tests do not establish a project's creative or renderer acceptance.

## Tools and accounts

Blender and Unreal Engine are required for the default cinematic route. Sculta MCP is optional for new scripted parts. FFmpeg or an equivalent encoder/probe is useful for films. Speech, music, cloud compute, and paid plugins are optional and should be chosen for the actual brief. Check current [Blender system requirements](https://www.blender.org/download/requirements/) and [Unreal hardware requirements](https://dev.epicgames.com/documentation/unreal-engine/hardware-and-software-specifications-for-unreal-engine) before installing; an Epic account and license acceptance may be needed for an Unreal download. See [setup guidance](references/setup.md).

## Repository map

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Agent entry point and production decisions |
| [SETUP_PROMPT.md](SETUP_PROMPT.md) | Copy-ready installation and readiness prompt |
| [references/viewport-first-production.md](references/viewport-first-production.md) | Timed viewport proof, continuous capture and truthful evidence |
| [references/intake.md](references/intake.md) | Interview and brief template |
| [references/setup.md](references/setup.md) | Tool, hardware, and smoke-check guidance |
| [references/production.md](references/production.md) | Asset transfer, look, motion, and render recipe |
| [references/quality-and-delivery.md](references/quality-and-delivery.md) | Export, QA, and handoff |
| [references/cost-efficient-production.md](references/cost-efficient-production.md) | Cost and revision discipline |

## Scope and prior art

This is an original, general-purpose adaptation of a production workflow. For specialized execution, [cc-blender-skill](https://github.com/RobLe3/cc-blender-skill) covers Blender automation and visual checks, while [unreal-engine-skills](https://github.com/quodsoler/unreal-engine-skills) has version-specific Unreal Sequencer guidance. They are optional complements, not bundled dependencies. Their tool assumptions and engine versions should be checked before use.

Contributions are welcome under [CONTRIBUTING.md](CONTRIBUTING.md). The repository text is [MIT licensed](LICENSE); Blender, Unreal Engine, FFmpeg, and third-party assets retain their own licenses and terms.
