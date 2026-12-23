# Gamebryo (Fallout: New Vegas and Fallout 3)

*One page per engine family this account has at least one conversion project on. This page holds the **shared, cross-game truth** for the family; everything
game-specific lives in the project's own notes, linked below. The [engines index](../engines-index.md) has the one-line orientation row. Curated by the
cross-project research sweep. Page started 2026-12-23.*

## Identity

- **Engine:** Gamebryo 2.x with Bethesda's own layer and Havok physics; 32-bit, Direct3D 9.
- **Known public VR path:** several, all for New Vegas's program: **FNVVR Reborn** (df4l), whose DXVK fork carries the picture to OpenXR; **TTWVR**, for the Tale of Two
  Wastelands build; **MCassador's FalloutNewVegas-VR** (GPL-3.0, v2.0.0 of 2026-12-14, on FNVVR's DXVK fork, with its own TTW installer). See the
  [case study](../case-studies/mgs5vr-and-fnvvr.md).
- **The program can be read as source:** momusdigital's **fnv_decomp** (CC0) rebuilds FalloutNV.exe 1.4.0.525 as C++ that compiles back to the same bytes, with many
  original names from two console debug builds. <https://github.com/momusdigital/fnv_decomp>

## Our projects on this engine

| Game | Engine notes | Project repo |
| --- | --- | --- |
| Fallout: New Vegas with Tale of Two Wastelands, as a VR modlist (work goes on top of TTWVR) | [`engine-research/`](https://github.com/TefMeister/it-never-gets-old-vr/tree/main/engine-research) | [`it-never-gets-old-vr`](https://github.com/TefMeister/it-never-gets-old-vr) |

## Shared findings

*From one project so far; each is about the engine or its add-on world, not about our list.*

### The program on disk is not the program that runs, twice over

- The Steam copy's code is scrambled on disk; read an unpacked copy. The usual 4 GB patch changes 188 bytes, none of them in the code section, so the public source project's
  addresses hold in the running game `[measured 2026-11-21]`.
- **Another add-on may have rewritten the spot before you.** In a real modlist, one function we only call had been replaced by a faster version, and our strict "are these the game's own
  bytes" check switched our rule off `[verified-live 2026-12-22, n=1]`. Check bytes strictly where you **patch**; where you only **call**, check the answer instead.
- **JIP LN can replace the hit maths** (`HitData::ReduceDamage`, 0x009B5A30) behind an ini switch, and works some hits out later from its own hook, so a wrapper round the game's call sites does
  not bracket the maths. Change what both read (the actor-value table) instead `[measured 2026-12-23, from its public source and the list's ini]`.

### Base, permanent and current: three values with one name

`SetAV` on the player writes the **base** value. A bobblehead's lasting ability lands in the **permanent** value (one perk's bonus read as temporary instead; why is open), and the SPECIAL screen's row shows the permanent one
`[verified-live 2026-12-22, n=2]`. A rule that reads one and writes another never settles: ours fired on every check until "own points" meant the base value everywhere.

### One hit, one path

Hit record filled, armor worked in, `Actor::HitMe` (0x0089A760), health taken through one virtual slot shared by every kind of actor, then the worn piece loses condition, for the player
only `[inferred-static 2026-12-22]`. The repair screen is as tidy: one inventory call chooses the donors, one formula gives the result, one click handler uses the donor up
`[reported 2026-12-23, fnv_decomp]`. Details in the project's `engine-research/2026-12-22-reader/` and `external-research/topics/`.

### Water and sky lines between near and far

- The border on a lake where loaded ground meets distant ground comes from **two different water records**: cells name their own, the distance always uses the world's. The far shader also takes
  numbers from the engine that no record holds. Cure: every near-water shader works out the far look with the **measured** far numbers and turns into it before the border;
  the step went from about 14.5 colour levels to 1 `[measured 2026-11-20, n=1 each at evening and noon]`.
- To learn what a shader really receives, have it **paint its inputs as stripes** and read them off the screen.
- **Judge sky banding live, not from a video:** the recorder's compression averages the added grain away and paints its own bands `[measured 2026-11-20, n=1]`.

### A script name can be taken by any form

A script variable must not share its name with any form in the load order; if it does, the whole file silently never runs `[verified-live 2026-11-20, n=1]`.

## See also

- [case study: MGS5VR and FNVVR](../case-studies/mgs5vr-and-fnvvr.md).
- [engines index](../engines-index.md) and [techniques](../techniques/README.md) (per-eye timers, first seen in FNVVR).
