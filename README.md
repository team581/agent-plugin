# Team 581 Toolkit

Use [DogLog Cloud](https://doglog.studio) to find robot runs, then ask your agent to [analyze a WPILOG](skills/analyze-wpilog/SKILL.md). The plugin also includes skills for [testing robot code in simulation](skills/wpilib-simulator/SKILL.md) and [designing Team 581 apps](skills/team581-design/SKILL.md).

## Install in Codex

Run these commands in your terminal.

```sh
codex plugin marketplace add team581/agent-plugin
codex plugin add team581-toolkit@team581-marketplace
```

Start a new Codex session. Sign in to DogLog Cloud when prompted.

## Try it

- "Find our latest run in DogLog Cloud and tell me when the robot was enabled."
- "Run autonomous in simulation and check whether the robot drives forward."
- "Review this dashboard against Team 581's design guidelines."

## Update a bundled skill

From the repository root, run `mise install` to install vendir. Change the skill's release tag in [vendir.yml](vendir.yml), then run `vendir sync`. Commit the updated configuration, lockfile, and skill files together.
