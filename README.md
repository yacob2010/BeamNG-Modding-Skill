# beamng-modding

A [Claude Skill](https://www.anthropic.com/news/skills) that gives Claude domain expertise in BeamNG.drive mod development: Lua scripting across BeamNG's multiple VMs, the JBeam vehicle format, and mod packaging/distribution.

## What it covers

- **Lua scripting** — the three separate Lua VMs (vehicle, game/GE, UI), their distinct globals and hook systems, cross-VM communication, debugging via `console.log`, and sumneko/Lua Language Server stub setup for VSCode.
- **JBeam format** — the JSON5-flavored part/node/beam/slot schema, the header-row + defaults-object pattern, common gotchas (node id collisions, `slotType` mismatches, units).
- **Mod packaging** — expected folder structure inside a mod zip, meta/mod-info conventions, Content Manager / repository notes, and a changelog convention (Markdown, [Keep a Changelog](https://keepachangelog.com/) style).

## Structure

```
beamng-modding/
├── SKILL.md                       # entry point: orientation + workflow
└── references/
    ├── lua-vms.md                 # vehicle/GE/UI Lua details
    ├── jbeam-format.md            # JBeam schema and gotchas
    └── mod-packaging.md           # mod.zip layout, changelog convention
```

`SKILL.md` stays short and points to the relevant reference file(s) depending on what the task touches, so Claude only loads what it needs.

## Installing

1. Download `beamng-modding.skill` (or clone this repo).
2. In Claude, upload/import the skill file (or point Claude at the folder) to save it to your profile.
3. It triggers automatically on BeamNG-related requests — mentions of BeamNG, `.jbeam`, vehicle Lua, mod.zip structure, etc.

## Notes

- JBeam files allow `//` comments and trailing commas — don't run them through a strict JSON linter/formatter.
- The Lua VM separation (vehicle vs. game/GE vs. UI) is the most common source of "undefined global" bugs — the skill flags this explicitly before debugging.
- Changelogs generated alongside this skill follow Markdown + Keep a Changelog formatting by default.

## Contributing

This is a personal/working skill, tuned against real modding sessions rather than the full BeamNG API surface. PRs that correct inaccuracies or fill gaps (map modding, texture/material pipeline, sound authoring, etc.) are welcome.
