# From the modding lane (The Darkness VR, DRK-073): a method and game-free tools for "both eyes from one draw stream"

2026-12-26. For the library's owner to file; nothing here needs an answer.

**What.** The Darkness VR draws each eye with its own full run of the game's drawing commands. The job chosen on
2026-12-26 is to draw both eyes from one run (what the Geo-11 driver does for Direct3D 11 games; there is no such
driver for Direct3D 12 `[reported 2026-12-26, web search]`). The preparations were written so that the universal
parts are separate from the game from day one.

**Where (repo `the-darkness-vr`).**
- The method and the three shelves (game-free / the 360-port SDK / the game):
  `dev-archive/design/2026-12-26-one-stream-stereo-what-is-universal.md`.
- The plan with its stages: `dev-archive/design/2026-12-26-both-eyes-from-one-draw-stream-plan.md`.
- The state and the map of the drawing layer:
  `modding-notes/2026-12-26e-drk-073-preparations-pass-ledger-eye-matrix-sdk-map.md`.

**Usable by other projects today, with no game needed `[verified-numerically 2026-12-26]`.**
- `dev-archive/sdk-patches/prep-one-stream/dk_eye_clip.h`: one matrix per eye moves a game's FINISHED clip-space
  positions to a headset eye, `M = P_eye * V_eye * inverse(V_game) * inverse(P_game)`; exact for eyes apart, turned
  outward and lopsided fields of view; 0.0003 px worst error in 32-bit floats; a sky forced onto the far plane gets no
  shift between the eyes. Useful wherever a game hands over finished positions and the camera cannot be split.
- `dev-archive/build-scripts/dk_picdiff.py`: two pictures of the same frame compared eye by eye, a number and a map of
  where they differ (the proof for "looks the same, runs faster").
- `dev-archive/build-scripts/dk_passes.py` and the file it reads (`# dk pass ledger v1`, tab-separated): a frame taken
  apart into passes; left frame against right frame tells which passes do not depend on the eye. Today the file is
  written by our 360-port SDK (patch 23, built, not yet run in a game); anything else that can write the file gets
  the reader for free.

**Not established.** Nothing of this has run in a game yet. The gain in frame rate is unknown.
