# Engine quick-lookup index

Find your engine, its typical render API, and the known public VR path. This is an orientation
aid, not an exhaustive database — contributions welcome (see
[`../CONTRIBUTING.md`](../CONTRIBUTING.md)). Every tool named is credited in
[`../ATTRIBUTION.md`](../ATTRIBUTION.md). For engine families this account has an active
conversion project on, there is a deeper per-family page — shared findings plus links to every
sibling project's dossier — under [`engines/`](./engines/).

| Engine | Typical render API | Known public VR path | Notes |
|--------|--------------------|----------------------|-------|
| **Unreal Engine 4.8 – 5.x** | D3D11/D3D12 | **UEVR** (turnkey injector) | Drives UE's native stereo via UObject/FName reflection. Best-supported case. See the [UE4–5 page](./engines/unreal-4-5-uevr.md) (Silent Hill 2 remake). |
| **Unreal Engine 2 / 3** | D3D8 (UE2) / D3D9 (UE3) | None turnkey | Below UEVR's floor. UE3 is UE4's ancestor → UEVR is conceptual reference only. Manual build. |
| **Unreal Engine 1** (Unreal Gold via OldUnreal 227k) | pluggable render-device DLLs — community D3D9 / OpenGL / D3D11 renderers, native 64-bit | None turnkey; write your own render device | Public UnrealScript plus an SDK render-device contract make the renderer the sanctioned seam. **No view matrix** — the per-eye camera is a view-space translation (numerically verified 2026-09-02, not yet rendered); head-look is a **script event**, so only the pose bridge needs native code. See the [UE1–3 page](./engines/unreal-1-3.md). |
| **Capcom RE Engine** | D3D11/D3D12 (+Vulkan) | **REFramework VR** (turnkey) | Engine ships an OpenVR path; REFramework activates it. |
| **Bethesda Creation Engine 2** (Starfield) | D3D12 | **starfield2vr** (mutars) | Public adapter; Reflex-marker frame timing. See [case study](./case-studies/creation-engine-2.md). |
| **Gamebryo** (Fallout: New Vegas, Fallout 3) | D3D9 | **FNVVR Reborn** (df4l), **TTWVR**, **MCassador's FalloutNewVegas-VR** | DXVK carries the picture to OpenXR; the whole program is public as source (fnv_decomp, CC0). See [its page](./engines/gamebryo-fallout.md). |
| **Ubisoft AnvilNext 2.0** (Assassin's Creed) | D3D12 | **anvilengine2vr** (mutars) | Public multi-title adapter; two-hook frame timing. See [case study](./case-studies/anvil-per-eye-camera.md). |
| **Unity** | D3D11/12 (Vulkan/GL) | **UUVR** (universal) / per-game BepInEx plugins | Managed C# + built-in XR = easiest big engine class. Mono easier than IL2CPP. See [Unity games](./unity/). |
| **Valve Source** (SDK 2013 titles) | D3D9 | **HL2VR** (SDK mod) / per-game (L4D2VR) | Source SDK 2013 = near-source access for its titles. See [source-available](./source-available/). | **Portal (2007)** ships Valve's own VR client in `client.dll` minus `sourcevr.dll` — see [techniques](./techniques/README.md#dormant-native-stereo-paths).
| **GoldSrc** (Half-Life 1) | OpenGL | **Lambda1VR** (via Xash3D-FWGS) | Open reimplementation makes it source-port territory. |
| **id Tech 1–4 & kin** (Doom, Quake 1–3, Doom 3, RTCW, Jedi Knight) | OpenGL | **Source-port VR conversions** (GZ3Doom/QuestZDoom, Quake VR, dhewm3-based, Team Beef ports) | GPL source releases — VR is built inside the engine. See [source-available](./source-available/). |
| **id Tech 5** (STEM/Evil Within) | D3D11 | None turnkey | 64-bit D3D11; strong candidate for a new adapter. Typically Z-up basis. Per-draw MVP. Source NOT released (unlike id Tech 1–4). |
| **id Tech 6** (DOOM 2016) | **OpenGL *or* Vulkan** (separate exes) | None turnkey; Vk3DVision for stereo only | Renderer is an **exe-level fork** — one binary imports `OPENGL32`, the other `vulkan-1`. Ships a **dormant inherited stereo-3D path** (`stereoRenderMode_t`, `stereoRender_*`) and a **named renderparm table** (`viewMatrix*`, `projectionMatrix*`, `globalViewOrigin`) — but retail **production mode never registers** the stereo cvars, so injection is the only route — and a full 6,572-cvar dump read shows **no stereo *mode* cvar exists at all**, the eye being a **call argument** (`RB_DrawView(data, stereoEye)`), so winning the console gate yields stereo *parameters*, not the on-switch. **Z-up basis**, view angles as pitch/yaw degrees. Source NOT released. See [case study](./case-studies/id-tech-6-dormant-stereo.md). |
| **Ubisoft Dunia** (Far Cry 2) | D3D9 | vorpX (generic) for 3D | Older D3D9; manual for true 6DoF. No public VR prior art; Ubisoft's own [Dunia shader-pipeline architecture talk (REAC 2023)](https://enginearchitecture.realtimerendering.com/downloads/reac2023_dunia_shader_pipeline.pdf) is a citable reference for the renderer lineage if building a from-scratch adapter. |
| **CryEngine** (original Far Cry, 2004) | D3D9 | **farcry_vrmod** (fholger) via the official CryEngine Mod SDK | Vendor-SDK route, same family as Source SDK 2013 — not injection. Only proven for the *original* Far Cry, a different (older, open-SDK) engine from Far Cry 2's closed Dunia. See [source-available](./source-available/). |
| **RenderWare 3.6** (Manhunt, GTA III-era) | D3D8/9 | None turnkey | Widely-licensed 2000s middleware; fixed-function pipeline (no shader constant buffers). Packed/self-protecting retail binaries in this era are common — see [case study](./case-studies/packed-binary-live-memory-scan.md) for the static-fails/live-succeeds pattern. See [engine page](./engines/renderware.md). |
| **Xbox 360 static recompilation** (ReXGlue SDK) | D3D12 (Vulkan backend in SDK) | None | Console-only games rebuilt as native Windows programs from their `.xex`; stereo can be added in source. See [family page](./engines/rexglue-static-recomp.md). |
| **CryEngine (Arkane fork)** (Prey 2017) | D3D11, loaded at run time (not a static import) | None known | Windowed via `system.cfg` `r_Fullscreen=0`; its `dxgi` proxy met the pre-`DllMain` export call (see techniques). |
| **Eidos Montréal Dawn** (Deus Ex: Mankind Divided) | D3D11 (a D3D12 mode reported) | **DXMDVR** (BerZerker96, v1.2, 2026-12-20): the engine's own stereo drawing | Windowed via registry `Fullscreen=0`; same pre-`DllMain` `dxgi` trap as Prey. |
| **Kojima Productions Decima** (Death Stranding DC) | D3D12 | **DeathStrandingVR** (scubasteve2365, MIT, v1.1, 2026-12-22): both eyes from one moment, gamepad | D3D12; no stereo result on this account yet. |
| **4A Engine** (Metro Exodus EE) | D3D12, ray tracing always on | None turnkey | Exe carries leftover **VR gameplay** code (Arktika.1 lineage); ray-traced lighting may complicate a second eye `[hypothesis]`. |
| **Crystal Dynamics Foundation** (Tomb Raider 2013) | resolved at run time — `d3d11`/`dxgi`/`d3d9` named in strings, none imported | Official 3D Vision; geo-11 reported | Shaders carry a named `StereoOffset` constant. |
| **CD Projekt REDengine 2** (The Witcher 2) | D3D9 (static import) | None known | Fixed module base; debug console, debug menu and free camera named in the binary. |
| **Radical Titanium** (Prototype) | D3D9 | None known | Real code in an unprotected DLL; camera class reachable from Lua. |
| **Flying Wild Hog Road Hog Engine** (Hard Reset) | D3D9 | 3D Vision toggle (dead driver) | `D3DXGetShaderConstantTable` import names constants; `r_stereo_enable` live but its output is garbage today. |
| **Quantic Dream in-house** (Heavy Rain) | D3D11 (static import) | None known | Windowed only via the in-game menu, whose 15-second keep-settings countdown reverts unattended; stored afterwards in `user_setting.ini`. |
| **Bespoke / older custom engines** | D3D9 and older | Case-by-case | Usually fully manual; vorpX/geo-11 for seated 3D if D3D9+. |
| **Anything Direct3D 8 or older** | D3D8/7 | Wrapper first | Needs a D3D8→9/11 shim before modern stereo tooling applies. |

## How to identify an unknown engine (static, no launch needed)

- **PE header** → 32- vs 64-bit (Machine field: `0x14c` = x86, `0x8664` = x64).
- **Imported/embedded strings** → render API (`d3d8/9/11/12`, `dxgi`, `vulkan`, `opengl32`),
  VR hints (`openvr`, `openxr`), DRM (`steam_api`, Denuvo), middleware (PhysX, Bink),
  engine tags (`UnrealEngine3`, `idTech`, engine-specific renderer names).
  ⚠️ **Use `strings -n 2` or `-n 3` when hunting console command/cvar names.** The common `-n 4`
  default silently drops every three-character token — `god`, `rp`, `map`, `fov`, `set` — which is
  exactly the vocabulary you're looking for. This has already produced one wrong published
  conclusion in this library's own research; see the
  [id Tech 6 case study](./case-studies/id-tech-6-dormant-stereo.md#a-method-trap-worth-stealing).
- **Folder layout** → Unreal (`Engine/`, `<Game>Game/`, `.u`/`.pak`), id Tech (`base/`,
  virtual textures), etc.
- **A tiny main exe** often means a launcher stub; the real renderer lives in a companion DLL —
  fingerprint that instead.

A native **`openvr`/`openxr`** string in the main binary is a strong signal the engine already
has a VR path worth activating (the RE Engine case).

**Widen that search — an engine can ship a usable stereo path with no VR-runtime strings at all**,
because it predates the modern runtimes. Also grep the binary for:

- **`stereo*` cvars and enums** — mode enums (`…RenderMode_t`), `topBottom`/`leftRight`/`HDMI3D`
  style value names, `stereoRender_*`-style settings.
- **eye / separation / IPD terminology** — `separation`, `swapEyes`, `guiOffset`, `interocular`.
- **multi-view or split-view render modes**, and any cvar help text distinguishing "alternate frame"
  from "render both each frame".

Long-lived engine families inherit this code silently across generations. id Tech 6 (2016) carries a
complete, unexposed stereo subsystem of Doom 3 BFG vintage — found purely by string inspection, with
the developers' own help text attached. See the
[id Tech 6 case study](./case-studies/id-tech-6-dormant-stereo.md) for what that does and doesn't buy
you.

## Legend

- **Source port / SDK mod** = engine source is public; VR is built inside it — see
  [source-available conversions](./source-available/).
- **Turnkey** = an existing public tool you can run; you write little or no code.
- **Manual build** = use the [engine-agnostic core](./engine-agnostic-core/) +
  [porting checklist](./porting/) to write a new adapter.
- **Generic (vorpX/geo-11)** = seated stereoscopic-3D over an unmodified game; not full 6DoF.
  For the D3D9-specific route (and the dgVoodoo2 wrapper for D3D8/older), see
  [generic drivers for older D3D9 games](./generic-drivers/).

## Sources

Tools referenced above: [UEVR](https://github.com/praydog/UEVR) ·
[REFramework](https://github.com/praydog/REFramework) ·
[starfield2vr](https://github.com/mutars/starfield2vr) ·
[anvilengine2vr](https://github.com/mutars/anvilengine2vr) ·
[vorpX](https://www.vorpx.com/) ·
[geo-11](https://github.com/ThreeDeeJay/geo-11). Full credit list:
[`../ATTRIBUTION.md`](../ATTRIBUTION.md).
