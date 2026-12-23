# /gr → library: engine-free lessons from other people's December releases (techniques page)

**From:** /gr estate pass, 2026-12-23. All `[reported 2026-12-23]`, each from the maker's own notes.

1. **Two eyes can exhaust a per-frame memory budget sized for one** (scubasteve2365, Death Stranding VR v1.1: upload memory raised to 256 MB after a crash
   that came only with two eyes). <https://github.com/scubasteve2365/DeathStrandingVR>
2. **A cheaper second eye:** draw one eye, make the other from **its own last picture** plus depth (same mod, about 3 ms saved). Compare Dimobox's Hard
   Reset Redux VR, which makes it from the **other eye** plus depth: cheaper still, but blind to what only that eye would see.
3. **A gesture timed in frames changes with the frame rate:** FNVVR Reborn v1.2.3 (df4l) re-timed its revolver flick by the clock (about 60 degrees in 0.15 s)
   because it opened by itself at low frame rates. <https://github.com/df4l/FNVVR>
4. **A second pad, real or pretend, can steal input or leave the rumble on** (DrGonzaga, Blood Dragon VR v0.75.1).
5. **Fingers closed joint by joint until they touch** instead of posed by hand: Quake VR, presidentkoopa's Forge2, RippeR37's Metro Exodus VR v0.9.4. See
   `ashes-2063-weapons/external-research/topics/2026-12-23-fingers-closed-until-they-touch-and-a-questzdoom-engine-survey.md`.
6. **Sprites and fog that turn with the head** are cured by facing them to the player's **position**, not the head's direction (BetterVR 1.0.3, Breath of the Wild).
