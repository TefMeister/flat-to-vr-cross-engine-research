# /gr → library: a Direct3D 9 game can reach OpenXR through DXVK, without an Ex device or a memory rewrite (Unreal 3 page)

**From:** /gr estate pass, 2026-12-23. **For:** `docs/engines/unreal-1-3.md` (near "ask the engine for a two-view family instead") and the technique
page's D3D9 bridge part. `[reported 2026-12-23]`

univrsal's **ue3-vr** (<https://github.com/univrsal/ue3-vr>, zlib licence; Remember Me and, since v0.4.0, Enslaved) keeps the game on plain Direct3D 9,
puts DXVK under it, and hands DXVK's own Vulkan images to OpenXR's Vulkan side. That goes round the two known walls of the shared-picture road (no
Ex device; MANAGED memory requests refused on one). Two views in one frame's family, each with its own view state.

Its fault log is a general checklist for two views side by side in one picture: a constant that turns pixel position into screen space must carry the
eye's **offset**, not only its size (else the right eye reads the last column: horizontal bands); per-view copies of the scene colour must copy the right
region (else cut smoke, hard fog edges). RenderDoc crashes with the OpenXR side running, so it draws both eyes flat with the headset's real lopsided field
of view typed in and captures that.

Detail: `enslaved-vr/external-research/topics/2026-12-23-ue3-vr-plays-enslaved-on-direct3d-9-through-dxvk.md`.
