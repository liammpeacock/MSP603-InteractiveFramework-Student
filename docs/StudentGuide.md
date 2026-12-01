# MSP603 Student Guide

> **Version guidance:** Use the version specified by your VLE. [Download Student v2.0.0](https://github.com/liammpeacock/MSP603-InteractiveFramework-Student/releases/download/v2.0.0/MSP603-Student-v2.0.0.zip) (optional upgrade), or retain [v1.1.0](https://github.com/liammpeacock/MSP603-InteractiveFramework-Student/releases/tag/v1.1.0). See [What's new in v2.0.0](WhatsNewV2.md) for version-specific features and software. Never overwrite existing assessment work.

## Start here

The **MSP603 Interactive Framework v2.0.0** is a playable, three-level tower-defence vertical slice for MSP603 Game Sound & Music. It gives you a working game in which you can design, implement, test, and evaluate interactive audio without first building the gameplay systems yourself.

The four playable towers are **Cannon**, **Archer**, **Mage**, and **Inferno**. Across the three levels you can explore waves, enemy movement and combat, tower placement and upgrades, projectile impacts, Inferno's sustained flame, player-life loss, music and ambience states, victory/defeat, and interface/settings feedback.

## What is supplied and what you author

The supplied Unity project provides the gameplay, scenes, prefabs, controls, FMOD for Unity integration, official FMOD components, accessible authoring objects, and runtime state hooks. Use the supplied matching FMOD Studio project. Preserve its event identities, parameters, mixer routing, bank structure and Unity assignments while authoring your own audio, creative parameter behavior, mixing and sound design. Build and test your own banks. The v2 scaffold and its initial banks contain no authored audio, so silence is expected.

Empty instruments are intentional. The supplied event references, loader lists and project/bank paths must remain intact. Do not replace them with lecturer reference audio or banks. Do not unnecessarily rewrite gameplay, scenes, framework scripts, project settings, or supplied state hooks: work through the documented scene objects, source prefabs, and official FMOD components unless your module brief explicitly requires otherwise.

The framework supports MSP603 learning and assessment activity; it does not replace the official module specification, current assessment brief, Canvas/VLE instructions, or your own assessed creative work.

## Recommended journey

1. [Download and open the project](GettingStarted.md).
2. [Check the required software](RequiredSoftware.md).
3. [Set up FMOD after downloading](FMODSetupGuide.md).
4. [Play and test the complete vertical slice](VerticalSlicePlayGuide.md).
5. [Find the safe authoring locations](ProjectNavigation.md).
6. Review the [FMOD authoring reference](FMODAuthoringReference.md).
7. Follow the [FMOD component workflow](FMODComponentWorkflow.md).
8. Use the [assessment authoring workflow](AssessmentAuthoring.md) alongside your current brief.

## Help and bug reporting

Use [Troubleshooting and Support](Troubleshooting.md) first. If the issue persists, select **Report a Bug** in the Main Menu or pause menu, or use the MSP603 bug-report form linked through Canvas/VLE. Include reproducible steps and your Unity/FMOD versions, but never include passwords, credentials, or unnecessary personal information.

## Academic integrity

Your FMOD events, sound design, parameter mapping, and creative decisions are your work. AI output and technical examples can be incomplete; verify them and follow the university's current academic-integrity and AI-use policy.

## New in v2.0.0

Four new global enemy-count parameters are available: EnemyCount, RunnerCount, GruntCount and ArmouredCount. See [What's new](WhatsNewV2.md) for details and existing versus improved features.
