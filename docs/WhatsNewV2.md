# What's new in Student v2.0.0

Released 26 November 2026. [Download the approved v2.0.0 ZIP](https://github.com/liammpeacock/MSP603-InteractiveFramework-Student/releases/download/v2.0.0/MSP603-Student-v2.0.0.zip) · [Release notes](https://github.com/liammpeacock/MSP603-InteractiveFramework-Student/releases/tag/v2.0.0) · [Checksum](https://github.com/liammpeacock/MSP603-InteractiveFramework-Student/releases/download/v2.0.0/MSP603-Student-v2.0.0.zip.sha256).

## New feature — enemy population parameters (v2.0.0 only)

| Parameter | Meaning |
| --- | --- |
| `EnemyCount` | Total active enemies |
| `RunnerCount` | Active Runner-category enemies |
| `GruntCount` | Active Grunt-category enemies |
| `ArmouredCount` | Active Armoured-category enemies |

All four are Global Continuous, game-controlled, 0–60, default 0; they update as enemies enter/leave play and reset with gameplay lifecycle. Use Live Update to observe them and author adaptive music, ambience or mixing. These are not available in the original v1.1.0 package.

## Improved or existing features

`Paused` (Global Labelled: Paused/Unpaused), local `Proximity` and Live Update were already introduced in v1.1.0; v2 improves pause publication, ambience lifecycle and routing. Lives now updates before LifeLost; sequential Global Scope playlist history is not reset by this fix. Five SFX routes were repaired. The v2 scaffold and six matching banks are audio-free; v1.1.0 shipped audible diagnostic banks and incomplete routing. Preserve supplied event identities and author your own audio.

## Compatibility

Unity 6000.0.78f1; v2 FMOD Studio and included integration 2.03.13; v1.1.0 uses 2.03.14. Fresh v2 runtime acceptance was on macOS Apple silicon; Windows was not freshly accepted. Browser build was not updated for v2. See [migration](StudentMigration.md), [software](RequiredSoftware.md) and [changelog](../CHANGELOG.md).
