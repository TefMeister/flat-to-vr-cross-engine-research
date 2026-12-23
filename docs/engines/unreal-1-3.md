# Unreal Engine 1–3

*One page per engine family this account has at least one conversion project on. This page holds
the **shared, cross-game truth** for the family; everything game-specific lives in each project's
`ENGINE-DOSSIER.md`, linked below. The [engines index](../engines-index.md) has the one-line
orientation row. Curated by the cross-project research sweep.*

## Identity

- **Engine:** Epic Games' Unreal Engine, generations 1 through 3 — including licensee layers
  built on top of it (Ninja Theory's NTEngine layer on UE3, for Enslaved).
- **Render API:** UE1 uses pluggable render-device DLLs (OldUnreal's 227k patch adds modern
  renderers and native 64-bit builds); UE2 is Direct3D 8; UE3 is Direct3D 9.
- **Known public VR path:** none turnkey. [UEVR](https://github.com/praydog/UEVR) (praydog)
  attaches only to UE 4.8–5.x and cannot be made to attach below that floor — for these
  generations it is a conceptual reference only (see the canonical playbook's appendix on what in
  UEVR is engine-agnostic and what is UE4/5-locked). Manual build.

## Our projects on this engine

| Game | Engine dossier | Project repo |
| --- | --- | --- |
| Unreal Gold (Unreal, 1998, plus its expansion) — UE1 via OldUnreal 227k | [`ENGINE-DOSSIER.md`](https://github.com/TefMeister/unreal-gold-vr/blob/main/engine-research/ENGINE-DOSSIER.md) | [`unreal-gold-vr`](https://github.com/TefMeister/unreal-gold-vr) |
| XIII (2003) — UE2.x | [`ENGINE-DOSSIER.md`](https://github.com/TefMeister/XIII2003-vr/blob/main/engine-research/ENGINE-DOSSIER.md) | [`XIII2003-vr`](https://github.com/TefMeister/XIII2003-vr) |
| Enslaved: Odyssey to the West (Premium Edition) — UE3 + Ninja Theory's NTEngine layer | [`ENGINE-DOSSIER.md`](https://github.com/TefMeister/enslaved-vr/blob/main/engine-research/ENGINE-DOSSIER.md) | [`enslaved-vr`](https://github.com/TefMeister/enslaved-vr) |
| Alice: Madness Returns (2011) — UE3 | [`ENGINE-DOSSIER.md`](https://github.com/TefMeister/alice-madness-returns-vr/blob/main/engine-research/ENGINE-DOSSIER.md) | [`alice-madness-returns-vr`](https://github.com/TefMeister/alice-madness-returns-vr) |
| Borderlands GOTY Enhanced (2009 / 2019 remaster) — UE3; first static look 2026-09-15 | [`ENGINE-DOSSIER.md`](https://github.com/TefMeister/borderlands-goty-vr/blob/main/engine-research/ENGINE-DOSSIER.md) | [`borderlands-goty-vr`](https://github.com/TefMeister/borderlands-goty-vr) |
| Bulletstorm: Full Clip Edition (2011 / 2017) — UE3; first live look 2026-09-17 | [`ENGINE-DOSSIER.md`](https://github.com/TefMeister/bulletstorm-vr/blob/main/engine-research/ENGINE-DOSSIER.md) | [`bulletstorm-vr`](https://github.com/TefMeister/bulletstorm-vr) |

## Shared findings

*Seeded 2026-08-26; grown by the research sweep as cross-project truths emerge. The per-project
dossiers linked above remain the source of truth for game-specific detail.*

### Camera delivery: where the view actually lives, per generation

**UE3 / D3D9 — there IS a shared view-projection, and it is at `c0`.**
`[inferred-static 2026-09-01, n=2 games — and, unusually, from two different kinds of evidence]`

| Register | Contents | Enslaved | Alice: Madness Returns |
|---|---|---|---|
| **`c0`–`c3`** | **`ViewProjectionMatrix`** — world space to projection space | shipped `.usf` **source** | compiled shader **reflection** |
| **`c4`** | **`CameraPosition` / `ViewOrigin`** — the world-space camera position, handed to you directly | shipped `.usf` source | compiled shader reflection |
| **`c5`** | **`PreViewTranslation`** — the far-from-origin precision offset applied to `LocalToWorld` | shipped `.usf` source | compiled shader reflection |

Enslaved ships its UE3 HLSL sources, and `Common.usf` reserves the engine registers explicitly, noting
they must match `EVertexShaderRegister` in `RHI.h`. Alice ships no sources but ships its compiled
shader cache, and reading the reflection tables out of it produces the **identical map** — with no
exceptions across thousands of shaders and hundreds of distinct layouts.

**Why the agreement is worth more than two more source reads would be.** Source is what the engine's
authors wrote; reflection is what the shader compiler actually emitted for shipped content. The two
cannot fail the same way, so their agreement rules out both "the comment is stale" and "this build
diverged". Treat the map as the family default and verify per title rather than deriving it again.

`LocalToWorld` and `PreviousLocalToWorld` are declared in the **vertex factories**, so they are
compiler-allocated and land at whatever higher registers the shader happens to use. That makes
`SetVertexShaderConstantF(StartRegister == 0, Vector4fCount == 4)` a **clean single injection point**
for a per-eye offset, and it means the camera position does not have to be solved out of a matrix.

**⚠️ The trap that comes with it: `PreViewTranslation` means vertices arrive in *translated* world
space.** A per-eye offset that ignores `c5` looks correct near the origin and drifts as you move away
from it — a bug that passes its first test and fails later, far from where it was written.

**🪤 Split reflection tables by shader target before aggregating registers — this nearly produced the
wrong answer.** In Alice the same name `ViewProjectionMatrix` sits at **`c0` in vertex shaders and at
`c4` in pixel shaders**, and the pixel shaders are far more numerous. Aggregate the two together and
`c0` looks like the *minority* case, making the wrong conclusion the obvious one. **Vertex and pixel
constant registers are separate address spaces**; a tool that reports a register without its target is
reporting half a fact. A related display hazard in the same class: tooling that prints *sampler*
registers with a `c` prefix will show `s1` as `c1`, where it collides with a genuine float4 `c1`.

**🪤 Now `n=2` — the sibling project fell into exactly this trap, and the correction matters for its
consequence.** `[inferred-static 2026-09-02, n=34,046 tables; the SM2 cache agrees]` Enslaved's first
reflection read (2026-09-01) reported `ViewProjectionMatrix` at `c0` (3325 tables), `c3` (288) and
`c10` (22), concluded "about 9% of variants read it from `c3`/`c10`", and widened its proxy to accept
those registers. It had not recorded the stage. Re-walked with the version token that sits just before
each `CTAB` block (`0xFFFE` vertex, `0xFFFF` pixel), **every one of the 3325 vertex-shader
view-projections is at `c0`**; the 310 others are pixel shaders. Two things follow:

- **On the vertex side — the only side a `SetVertexShaderConstantF` hook sees — the view-projection is
  at `c0` and nowhere else**, so one per-eye offset at vs `c0` covers every vertex position. The
  widened acceptance was unreachable for the matrix it was written to catch.
- **What that leaves open is the pixel side.** Those 310 pixel shaders project *something* with the
  un-offset matrix — screen-space effects, reflections, decals; the table cannot say which — and a
  vertex-stage hook never touches them. Whether it shows in stereo is a live question; the fix, if
  needed, is the same hook with the same bit-identity guard on `SetPixelShaderConstantF`. `[hypothesis]`

The pixel-side reserved registers seen so far: Enslaved has `ScreenPositionScaleBias` at ps `c1`,
`MinZ_MaxZRatio` at ps `c2` and the view-projection at ps `c3` (a minority at ps `c10`); Alice has its
pixel-side view-projection at ps `c4`. **So unlike the vertex map, the pixel-side slot is not the same
across titles — record it per game, with the stage.** The rule this family now runs on: **the stage
travels with the register in every table and every log line.** "`c3` ×4 equal to `c0`" is one
character from a rule that, on a build carrying NVIDIA's stereo branch, would treat a stereo parameter
as a view-projection. Full correction in
[`enslaved-vr/modding-notes/`](https://github.com/TefMeister/enslaved-vr/tree/main/modding-notes)
(`2026-09-02-viewprojection-c3-c10-are-pixel-shaders-no-nvidia-stereo-branch.md`).

**⚠️ And the reading this corrects is instructive.** A capture had recorded `c0` receiving 47 uploads
per frame and concluded there was no shared view-projection. UE3's D3D9 RHI **re-applies the reserved
view registers around bound-shader-state changes**, so those are 47 writes of the same value. See
[counting events is not measuring content](../techniques/#counting-events-is-not-measuring-content).

**UE2 / D3D8 — everything funnels through one transform setter.**
`[inferred-static 2026-09-01, from XIII]` `FD3DRenderInterface::SetTransform` in the render-device
DLL is where every world, view and projection matrix passes on its way to
`IDirect3DDevice8::SetTransform`; its type argument maps to `D3DTS_WORLD` / `VIEW` / `PROJECTION` and
each is cached on the interface object. Both halves of true stereo in one `__thiscall`, which makes
it the natural per-eye hook.

**⚠️ That setter early-outs on an unchanged matrix**, so a naive per-eye write can leave the second
eye inheriting the first's view and stereo collapses to mono **silently**. Full treatment:
[a setter that early-outs on an unchanged matrix](../techniques/#stereo-hazard-a-setter-that-early-outs-on-an-unchanged-matrix).

**UE1 / 227k — there is no view matrix, so a per-eye camera is a per-eye translation of view space.**
`[verified-numerically 2026-09-02, from Unreal Gold; not yet rendered]` UE1 hands the render device
already-transformed view-space vertices plus a per-frame projection description, never a view matrix.
Unreal Gold's from-scratch D3D11 render device therefore does stereo with **one extra float in its
projection constant buffer** — an eye shift added to view-space X before the unchanged mono projection
— two constant buffers (one per eye), and every world batch issued twice into two non-overlapping
half-width viewports over one shared depth buffer, so the eyes never depth-test against each other.
Mono constants stay bit-identical to the pre-stereo build. Convergence is deliberately *not* modelled:
parallel cameras with identical projections put zero disparity at infinity, which is what a headset
compositor wants (the asymmetric frusta come later from the runtime's eye tangents), even though on a
flat 3D display it puts everything in front of the screen. How this was verified without a launch is
its own technique: [prove the test can fail](../techniques/#prove-the-test-can-fail-mutation-check-a-numerical-verification-before-trusting-it).

**Head-look needs no native code on UE1 or UE2 — the view is produced by a script event.**
`[reported 2026-09-01, UE1, from OldUnreal's public 227 UnrealScript; the UE2 half is XIII's live hook
on the same event, below]` On UE1 the player's view is produced by a script-implemented `event` on the
player pawn that returns the view actor, location and rotation through `out` parameters. The rotation
property it writes is declared `transient`, so driving it every frame at headset rate replicates
nothing and persists nothing; FOV is a plain script float; and the head-bob a VR conversion must remove
is added *inside that event*, in first person only — on this engine killing it is one omitted line. On
UE2, XIII reaches the same event from a native DLL through its exported name. Same seam, two
generations, so the family split is:

| Job | Layer | Native code? |
| --- | --- | --- |
| HMD **orientation** into the view; killing head-bob | script / player layer (`PlayerCalcView`) | no |
| Per-eye **offset** and per-eye **projection** | the render device | it is the renderer you are writing anyway |
| Getting the HMD **pose** *into* script | a native package bound to a script package | yes — the one native piece, and on UE1 a documented community procedure: compile the script package with `ucc make -nobind`, ship a DLL named after the package, and look for `Bound to <Package>.dll` in the log |

Detail and sources in
[`unreal-gold-vr/external-research/topics/`](https://github.com/TefMeister/unreal-gold-vr/tree/main/external-research/topics)
(`2026-09-01-playercalcview-is-a-script-event-so-head-look-needs-no-native-code.md`). Whether that
native-package recipe holds for a 64-bit host is an open assumption there, not a fact.

**Family-wide habit this earns:** UE1–3 titles frequently ship their own `.usf` shader sources or an
unpacked shader cache. **Look for them before planning a capture** — on this family a register map
that a frame capture would answer ambiguously is often written down, by Epic, in the game folder. See
[read the shipped files before you attach anything](../techniques/#read-the-shipped-files-before-you-attach-anything).

### Driving the game from an injected hook (UE2, from XIII)

`[verified-live 2026-08-28, n=2 — two faults, two different call sites]`
**A global `UGameEngine::Exec`-style entry point can be unsafe to call from an injected hook
regardless of which phase you call it from.** In XIII (2003) it faulted from a camera hook inside
`UGameEngine::Draw` *and* — after the render-path explanation was assumed and the tier re-armed —
from `ULevel::Tick`, with no render path in the stack. Prefer **narrowly-scoped dispatch objects**
instead: `UObject::ScriptConsoleExec` on the player controller reaches only that object's own exec
functions, and the cheats live on a separate `UCheatManager` the console reaches by hopping from
the controller. Locate it by **exported-vtable identity** (`??_7UCheatManager@@6B@`) rather than a
hardcoded offset, and re-validate on use — it is destroyed on level change.

Corollary worth checking on any UE1–3 title: **"it is a standard UE command, therefore it is
here" does not hold.** XIII's build has `God`/`Fly`/`Ghost`/`Walk`/`HealMe` but no `Teleport`,
`SetSpeed`, `Slomo`, `Invisible` or `Loaded`. Probe, don't assume.

### UE2's documentation is public; its C++ headers never were — and Epic says VR drivers were built at the render-device layer

`[reported 2026-09-01]` From [`XIII2003-vr`](https://github.com/TefMeister/XIII2003-vr), correcting
that project's own earlier over-broad claim that no public UE2 documentation equivalent exists.

**Split the claim in two, because only one half is true and only the other half blocks anything.**

- **A public, Epic-hosted UE2 documentation set does exist**, still served under
  `docs.unrealengine.com/udk/Two/` — the UnrealScript language reference, a generated index of Runtime
  topics, level-design and **rendering configuration** material, editor documentation, and `UnDox`,
  Epic's own tool for turning UnrealScript into HTML documentation. Worth knowing beside the usual
  community decompilers, and it is the layer at which UnrealScript-level work (decompiling `.u`
  packages to find gameplay functions) actually happens.
- **The C++ native source headers are NDA-gated**, and were at the time. The declarations a native
  camera/projection hook needs — the render-interface class, its transform-type enum and constants —
  have no public reference. So on UE1–2, decoding that interface by hand from the binary is not a
  research failure; **there was never a public document to find.**

**⭐ And the same Epic page supplies unusually good first-party corroboration for the hook layer this
family's projects converge on.** Describing what licensees historically did with those native headers,
Epic lists — alongside motion-capture device interfaces — **"360 degree rendering drivers for VR
systems"**. That is the engine's author describing its own **render-device interface** as the
documented extension point at which VR and multi-view rendering drivers were built, in this engine
generation, by people who had the headers.

Which is exactly where the `SetTransform` hook above sits. A recon result that is `[inferred-static]`
and has never been run is a different proposition when the engine vendor records that this precise
layer is where such drivers were historically built: it does not verify the hook, but it strongly
supports that the layer is sufficient. **The pluggable render-device DLL is not a clever intrusion on
UE1–3 — it is the sanctioned seam.**

**Fetch caveat:** every direct fetch of `docs.unrealengine.com/udk/Two/*` returned **HTTP 403**. Page
titles and the NDA statement are well-attested across search results; treat finer detail as unverified
until someone opens the pages in a browser.

### Input is alias-based, and useful aliases often ship unbound

`[verified-live 2026-08-28]` UE1–3 route input through named aliases (`Axis aBaseX Speed=...`,
`button bUp`) defined in the ini and bound to keys separately. A game can therefore **define an
action it never binds** — XIII ships `TurnLeft`/`TurnRight`/`FastTurnL`/`FastTurnR` with no key on
any of them, which reads as "the engine cannot do this" when in fact only the binding is missing.
Binding a spare key needs **no code change at all**. Check the alias table before building
anything to synthesise an input.

Two traps that cost real time on XIII, both plausibly family-wide:

- **The ini the game writes is not always the ini you should edit.** XIII *deletes* `User.ini` on
  exit and regenerates it at launch from `DefUser.ini`, so edits to the former always vanish and
  the template is the only durable target. Check which file survives a restart before concluding
  a binding "did not take".
- **A rotator read from telemetry may be unwrapped.** XIII's yaw is a raw accumulating integer
  that runs straight through the 65536 boundary. Applying the usual shortest-arc wrap to it turns
  a real −199° turn into an apparent +161°, which looks exactly like an input reversing direction.

### The cheap first milestone on UE2, and exactly what it cannot become

`[verified-live 2026-08-27, Quest 3 via SteamVR]` XIII reached a headset with head-look **without any
camera reverse-engineering at all**, by capturing the finished D3D8 back buffer each frame, presenting
it as a flat SteamVR overlay, and driving the game's own view rotation from the HMD. Two things make
this unusually cheap on UE1–3 specifically:

- **The renderer is a pluggable DLL loaded by name**, so shipping a proxy render device is *idiomatic*
  for the engine rather than an intrusion — no external injector, just a file in `system\`. Generate
  the forwarding exports from the stock DLL's own export table.
- **The view rotation is a single exported function's output parameter.**
  `APlayerController::eventPlayerCalcView` is exported under its decorated name, so the hook needs no
  hardcoded address; call the original, then add the HMD-derived yaw and pitch to the out `FRotator`.
  **Negate the HMD yaw** — OpenVR/OpenXR yaw winds opposite to Unreal's — and remember `FRotator` is
  three `int32` in Pitch/Yaw/Roll order with **65536 units per revolution**, not degrees. Getting that
  conversion wrong is the classic "camera barely moves, or spins wildly" bug.

**Its ceiling is structural:** one image to both eyes means no stereo depth, and because the headset
pose never enters the simulation there is no 6DoF and no motion-controlled aim. On this family the
second milestone is the `SetTransform` hook above. Full treatment of the route, its failure modes and
its ceiling:
[capturing the finished frame](../techniques/#capturing-the-finished-frame-the-whole-frame-route-to-a-headset).

One family-relevant gotcha that comes with it: **the classic UE main loop gates `Engine->Tick` on
`GetForegroundWindow()`**, so an unfocused game stops presenting within about a second — fatal for a
headset. See
[an old main loop may stop rendering the moment it loses focus](../techniques/#an-old-main-loop-may-stop-rendering-the-moment-it-loses-focus).

### ⭐ UE3 shipped an official NVIDIA 3D Vision integration — check for it before building stereo from scratch

`[reported 2026-09-01 — Epic's own UDK documentation, corroborated by the joint Epic/NVIDIA GDC
announcement]` Surfaced by
[`alice-madness-returns-vr`](https://github.com/TefMeister/alice-madness-returns-vr)'s shader-cache
work and confirmed against Epic's published page by the research sweep.

Epic and NVIDIA announced a **stereoscopic-3D integration coded into Unreal Engine 3 itself**, and
Epic documented it under the title *"Unreal Engine 3 and NVIDIA 3D Vision **Direct**"*. Three facts
from that page matter to anyone converting a UE3 title:

- **It is enabled by an ini key — `AllowNvidiaStereo3d=True`.** A config key, not a code change.
- **It works in fullscreen only, and not in the editor.** This is a real constraint on any live test:
  *a windowed test showing nothing is not evidence of absence.* Anyone who has spent an evening
  concluding a stereo path is dead should check they were not windowed the whole time.
- **"Direct" is the mode in which the *application* renders both eyes**, rather than the driver
  duplicating draw calls. If a given build genuinely shipped that path, a UE3 game contains a two-eye
  render path already — the single most valuable thing a conversion can inherit.

**⚠️ But do not assume any specific title has it.** Whether a shipped game carries the integration
depends on the engine version it licensed and on whether the licensee enabled it, and there is a
competing signal pulling the other way: UE3-era "3D Vision Ready" titles also carry the **Automatic**
correction pattern compiled into their shaders — a stereo-enabled branch constant and NVIDIA's
`StereoParmsTexture` companion sampler, which on one title appears in **65% of every pixel shader in
the game**. A texture whose job is to *tell a shader which eye it is drawing* is the signature of
driver-duplicated draws, not of an application that already knows.

**Both can be true of one binary, and the two are separable statically, before anything is launched:**

1. **Read the shipped shader cache.** The stereo branch constant and the stereo-parameters sampler are
   ordinary reflection entries. Their presence establishes 3D-Vision *awareness* and tells you which
   shaders participate — see [read the shipped files before you attach
   anything](../techniques/#read-the-shipped-files-before-you-attach-anything).
2. **Count the callers of the NVAPI mode-setter.** Whether the game ever hands per-eye rendering to
   itself is decided by whether it calls the driver-mode setter before device creation. Zero callers
   where sibling stereo wrappers *do* have callers means Automatic, which means the game's stereo
   symbols are a correction layer and **not** a lever on the camera. Full method, including the trap
   that a bare zero proves nothing: [counting callers separates what a binary links from what it
   uses](../techniques/#counting-callers-separates-what-a-binary-links-from-what-it-uses).

**And `n=2` now says the integration is per licensee build, not per engine generation.**
`[inferred-static 2026-09-02, n=2 titles]` Alice (UE3, 2011) carries the stereo branch in 65% of its
pixel shaders. Enslaved (UE3, same D3D9 generation) has **zero** occurrences of `nvstereo` across all
three `RefShaderCache` packages including SM4, all three `GlobalShaderCache` binaries, the executable
and every shipped `.usf`, and `AllowNvidiaStereo3d` in no file — the only NVIDIA change markers in its
shipped sources are a particle-colour edit. Two consequences for the check: run it as a
**case-insensitive byte search over the caches**, not a name lookup through a reflection parser — it
also covers the SM4 (D3D10 `RDEF`) caches a `CTAB` walker cannot read, and it catches the sampler name
as well as the constant; and treat **an NVIDIA engineer's markers in the source as no evidence of the
stereo branch** — they edited other things too. A clean negative this cheap belongs in the dossier so
nobody re-derives it.

**Either answer is useful, and neither leaves you empty-handed.** Direct means an inheritable two-eye
path behind an ini key. Automatic means the shaders sample a **stereo parameters texture the
application itself creates** — and a proxy that binds its own texture in its place drives separation,
convergence and the per-eye sign across every shader that samples it, with no NVIDIA driver and no
shader patched. That route is written up in full at [taking over the stereo parameters
texture](../techniques/#-taking-over-the-stereo-parameters-texture--the-cost-above-turned-into-a-lever).

**Fetch caveat, stated because it bounds the confidence:** `docs.unrealengine.com/udk/*` returns
**HTTP 403** to automated fetch. The page title, the ini key and the fullscreen-only restriction are
well-attested across search results and the GDC announcement is independently reported, but no session
here has read the page directly in a browser. Treat the three bullets as reliable and anything finer
as unverified.

### ⚠️ UE2 / D3D8: a per-draw stereo route does not automatically cover the whole frame

`[inferred-static 2026-09-02, n=1 binary]` from XIII (2003). The attractive stereo design at the
D3D8 layer is to draw every world batch twice, once per eye, with per-eye transforms and half-width
viewports — attractive partly because it never modifies the render device's cached matrix and so has
no [early-out](../techniques/README.md#stereo-hazard-a-setter-that-early-outs-on-an-unchanged-matrix)
to design around.

It has a gap on this generation, and the gap is measurable rather than theoretical. A whole-`.text`
vtable-call scan of one UE2-era `D3DDrv` found the **programmable vertex-shader path present and
used** — ten shader creations, seventeen binds, four constant uploads, one of which pushes five
consecutive constants from register `c0` — alongside fifteen fixed-function transform calls. Draws
running under a vertex shader take their view and projection from **those constants**, not from the
fixed-function transform state, so a per-draw route that only handles the latter leaves exactly those
draws **mono**.

What static analysis cannot say is whether those draws carry world geometry or only effects, and what
fraction of a frame they are — so the recon has to **count both paths in the same run** and report
the ratio, not just count the path it intends to hook. Method, and the D3D8-specific trap that an FVF
code and a shader handle share one `DWORD`:
[per-draw stereo reaches only the draws that read the transform you hooked](../techniques/README.md#per-draw-stereo-reaches-only-the-draws-that-read-the-transform-you-hooked).

**Worth knowing on the same generation:** NVIDIA's stereo driver rated UT2004 — same UE2 lineage —
"excellent" by intercepting the fixed-function projection per draw, below the engine `[reported]`.
That is encouraging for the route's *feasibility* on titles whose frames really are fixed-function,
and it is not evidence about any particular binary's shader usage.

### UE3 / D3D9: judge stereo with motion blur off, and check the separation units before believing a symptom

`[reported 2026-09-02]` from Enslaved: Odyssey to the West, corroborated by **eqzitara**'s public 3D
Vision fix for the same game (2013), read online — credited in
[`ATTRIBUTION.md`](../../ATTRIBUTION.md), nothing copied.

- **Motion blur must be off** (`MotionBlur=False` in the engine ini, or the in-game option) before any
  stereo judgement on this generation. UE3's motion blur reprojects at the **pixel** stage, using a
  copy of the view-projection that a vertex-constant injection never touches — so a stereo run judged
  with it on is judging an uncorrected pass. Generalised:
  [turn off the post-processes that re-derive the view](../techniques/README.md#turn-off-the-post-processes-that-re-derive-the-view-before-judging-a-stereo-run).
- **Check the unit convention before calling a separation value wrong.** UE3's conventional world unit
  is 1–2 cm, so a separation of 6 units is 6–12 cm — at or above a real IPD. A "subtly wrong depth"
  symptom at a value in that range is more likely an uncorrected pass than a bad number, and in the
  worked case a completely independent fitting method landed on the same magnitude.
- **A public stereo fix's pass list is a ranked watch list.** That fix had to correct shadows,
  crosshairs, effects and menus, and left HUD depth imperfect even so — which matched, thirteen years
  early, this account's own static prediction that a large family of pixel-stage passes would remain
  uncorrected. Shadows are the first thing to check on a UE3 stereo run, not a generic "watch for
  anything odd".
- **`useAutoTiltup` in the chase-camera ini can be turned off** — a shipped comfort switch, in the
  same class as Alan Wake's `-rigidcamera`. Read the ini before writing a hook.

⚠️ **And a correction worth carrying:** this account recorded on 2026-08-24 that no HelixMod /
3DMigoto entry existed for Enslaved. That was **wrong** — the 2013 fix above exists. A negative about
the public record depends on how you searched, not on what exists; re-run the search before letting
one steer a design.

### UE3, 2026-09-03: Alice stores its matrices as COLUMNS, and Enslaved's build stripped exec dispatch

Two same-day findings from the UE3 pair, both with an engine-agnostic form on the techniques page.

- **Alice: Madness Returns — `ViewProjectionMatrix` is `D3DXPC_MATRIX_COLUMNS`** (`mul`/`mad`
  accumulation, no `dp4`), the transpose of Alan Wake's and Prince of Persia's `MATRIX_ROWS`, so the
  identical clip-space formula needs a transposed implementation: `c[i].x += S·c[i].w` for all four
  registers, then `c3.x −= S·C`. Transplanting the row-form code produces a plausible wrong picture.
  `[verified-numerically 2026-09-03, n=54 configurations]` The exe is **SteamStub v3.1**; unpacking
  a copy let the NVAPI caller-count scan run: **Automatic** mode, getters only, no `SetDriverMode`,
  no `SetActiveEye` — the same verdict as Alan Wake, reached independently, and the two pixel-stage
  facts that follow: `ps c4` is wildly overloaded (a blind write would touch ~33,000 shaders), and
  **the shipped pixel shaders already apply NVIDIA's shear** in 4,042 of them, so a second per-eye
  edit at the pixel stage would double-apply it. `[inferred-static 2026-09-03]` The engine gate
  `AllowNvidiaStereo3d` ships `True` inside `NVCHANGE` markers — the stereo support is an
  NVIDIA-supplied patch to UE3, which is why it appears in these licensees and not in stock UE3.
- **Enslaved — a shipped binding is not a live feature.** `[verified-live 2026-09-03, n=6 keys + 1
  chord]` Tilde/Tab/F10 open no console; shipped and added key bindings for `shot`, `FOV`,
  `ToggleDebugCamera` dispatch nowhere (a developer's own `F9 = shot` binding was the control);
  the debug-camera controller chord through a virtual XInput pad also did nothing, while the same pad
  moved the character.
  **⚠️ Corrected 2026-09-04 — the reading was wrong, and the correction is a UE3-wide lesson.** "This
  build compiled out its exec dispatch" wore a `[verified-live]` tag; it is now `[hypothesis]`, because
  **none of the three negatives was a valid negative** and each failed for a cheaper, UE3-structural
  reason: the `shot` binding lives only inside the debug-camera controller's own input class, which
  does not exist in normal play, so that test could never have gone positive; `ToggleDebugCamera` is a
  **cheat-manager** exec, and a `CheatManager` is only constructed when `AddCheats()` runs behind
  `AllowCheats()`, with UE3's bound-command chain returning false **silently** when no live object owns
  the name — dispatch fully alive; and the `FOV` exec is a one-shot the chase camera can overwrite each
  tick. **Generalise this before testing any UE3 title's console:** a bound exec that does nothing tells
  you no *object* owns that name right now, which is a different and much weaker statement than "the
  dispatcher is gone". Pick a probe that a plain `PlayerController` owns unconditionally and whose
  effect is unmistakable — `Pause` is the good one — before concluding anything.
  Remaining command channels are in-process
  exec from the proxy (static work) or the pad for pad-gated features. Also measured: shadows pass a
  matched-depth stereo test exactly (no swim), and the D3D9Ex `MANAGED` trap is
  [solved prior art](../techniques/README.md#d3d9-to-a-modern-vr-compositor-the-shared-handle-bridge-and-its-two-traps),
  so route (a) D3D9Ex is preferred over `-d3d10`.
- **Unreal Gold (UE1)** — stock gamma is **not a constant**: `Gamma = Brightness × 2`, the default
  `GM_XOpenGL` mode is the identity at the default `Brightness = 0.5`, so stock applies no gamma at
  defaults; the project's hardcoded 2.0 was `[disproved 2026-09-03]` from the SDK's own source. Stock
  DX9 mode swaps the green and blue exponents. Record `GammaMode` and `Brightness` before any A/B.

### UE3 / D3D9, 2026-09-03d: a device `Reset` disarms the constants hook, and the stereo now has a measured surface table

Third autonomous session on Enslaved, first on the home machine; the engine-agnostic form is on the
techniques page as [a D3D9 `Reset` can disarm a device hook](../techniques/README.md#a-d3d9-reset-can-disarm-a-device-hook-silently-and-late).

- **After any `Reset`, `SetVertexShaderConstantF` is never seen again** `[verified-live 2026-09-03,
  n=2 resets]` — one from a resolution change, one from an ordinary checkpoint restart. `Present`,
  the `Reset` hook and the forced-window logic all keep working. A relaunch always restores it.
  ~~The failure lands 120–240 frames *after* the reset returns, which points at UE3 re-creating its
  RHI/device objects post-reset onto a path the vtable patch no longer covers.~~ **⚠️ Both halves
  withdrawn 2026-09-04.** The delay was an artefact of a per-interval summary counter, which cannot
  date an event more finely than its own window; and the RHI-recreation suspect is excluded, because
  D3D9 vtables are shared per runtime class, no second `CreateDevice` was ever logged, and **another
  slot in the same table kept working**. The current leading explanation is
  [a recorded state block restoring the runtime's own method table](../techniques/README.md#recording-a-state-block-rewrites-the-devices-method-table--and-your-in-place-vtable-patch-with-it)
  — `[reported]` as a D3D8/D3D9 mechanism, `[hypothesis]` for this title until a run says so, and UE3's
  own D3D9 RHI records no state blocks, so the recorder would be another resident of the process.
  **Read the `offset` counter in the log before trusting any stereo observation on this title.**
- **The build ignores its own saved resolution at startup** `[verified-live 2026-09-03, n=2
  launches]`: `MonkeyEngine.ini` says 1280×720, `CreateDevice` asks for the desktop size, the options
  menu shows a third value, and only the `Reset` applies the stored one — so until the reset problem is
  solved, a matched-resolution backbuffer and a live stereo are mutually exclusive.
- **Stereo correctness, measured by surface** (phase-correlation on opposite-eye pairs, instrument
  validated on 7/7 synthetic shifts and refusing to report when the stereo was dead): depth-parallax
  monotonic with distance `[measured 2026-09-03, n=2 scenes]`; HUD/ortho exactly 0 by design; shadows
  track the depth gradient; wet floor and caustics clean `[n=4 eye-pairs]`; **reflective water at a
  glancing angle clean — the largest parallax in the frame** `[measured 2026-09-03, n=16 eye-pairs,
  1 scene]`, with the caveat that the magnitude on a strongly periodic texture is soft even where the
  sign and ordering are not. **Decals are untested**, because identifying a true projected decal by
  eye is the hard part. The two tiles that read exactly zero were both HUD — the ortho fix working,
  and the second time on this project that "check what is behind a probe region" has paid.
- **Input on this build:** no keyboard camera binding at all (mouse-look `[disproved 2026-09-03]`;
  `A`/`D` turn the character and the chase-cam trails). A virtual XInput pad drives the camera on both
  machines `[verified-live 2026-09-03]`, and **needs about two seconds after creation before the game
  acts on it** — at one second the scan returned a flat score curve that read as "the camera will not
  turn". An impatient route, not a dead one; the same shape as
  [saturate first, then tune down](../techniques/README.md#saturate-first-then-tune-down--a-too-small-injection-reads-exactly-like-failure).

### 2026-09-04b: ⭐ on UE3, a per-eye shear written to vertex `c0` REACHES THE SCREEN

`[verified-live 2026-09-04, reversible]` The first proxy launch on Alice: Madness Returns settled the
question this family's whole camera section has been building toward, and it did so in two runs of one
session — the second of which needed no rebuild.

- **The interception works.** The proxy wrapped the device and registered 6,725 shaders on a normal
  play session, with no compatibility flag and no crash.
- **⭐ The game does write its view-projection to vertex `c0`, and our edit lands on the picture.**
  Saturating the two parameters slid the entire scene bodily sideways; restoring them recentred it
  **exactly**. Proportional, horizontal rather than vertical, and reversible — the three properties
  scene animation cannot fake. At default separation the shift was simply **sub-visible**, which is why
  the first run read as nothing. This is the strongest confirmation this family has that the `c0`
  delivery route recorded above is the right lever.
- **The first run's "inconclusive" was instrumentation, not evidence** — the statistics line fired
  before the enabling hotkey, the write counter was gated behind the enabled flag, and the hotkey
  sampled the value at the toggle instant. Recording that as a negative would have written off a
  working lever. The escape was to **toggle twice and read the second line**; both the trap and the
  escape are on the techniques page under
  [the gated diagnostic](../techniques/README.md#the-diagnostic-that-is-gated-on-the-failure-it-was-written-to-explain)
  and [prove an effect by reversing it](../techniques/README.md#prove-an-effect-by-reversing-it-not-by-scoring-it).
- **The native `3D STEREO` row really is present in the video options and toggles freely**
  `[verified-live 2026-09-04, n=1]` — not driver-hidden, corroborating this page's finding that the
  NVIDIA stereo patch to UE3 ships enabled in these licensee builds. It was **not** engaged; that risks
  a renderer mode switch and is not the route.
- **The `FreeLibrary` trap did not bite here** `[verified-live 2026-09-04]`: the proxy stayed resident
  for the whole session including the settings screens, which can reset the device. The defect is real
  and still worth its one-line fix, but on this title it remains latent — a useful reminder that
  *exposed* and *failing* are different states.

**Still open on this title:** whether HUD and screen-space elements follow the shear (the pixel-stage
concern this page raises for the family), and true two-eye rendering rather than a single sheared view.

### ⭐ 2026-09-04c: on a 3D Vision-era UE3 title the SHIPPED PIXEL SHADERS do the stereo correction, and that constrains your vertex edit

`[inferred-static 2026-09-04]` The most important thing learned on this family today is a constraint,
not a capability, and it applies to every licensee build that shipped with the NVIDIA stereo patch this
page already documents.

**28,017 of one title's shipped pixel shaders implement NVIDIA's two-parameter correction themselves** —
the vertex output's x gaining `separation × (w − convergence)`, with both values read from a
stereo-parameter texture — and **no vertex shader does (0 of 2,807)**. That asymmetry is by design: the
driver supplied the vertex-side footer, so the game only had to correct its own screen-space work.

**The consequence for a VR patch is direct.** Your vertex-stage per-eye edit is **not free to choose
its formula**. It must use the same one the pixel stage uses, because that bytecode is not yours to
change, and a mismatch of a constant term produces the ugliest failure available on this family: **the
geometry moves and every screen-space effect stays put.** In particular the
[one-element per-eye edit](../techniques/README.md#-and-then-the-edit-itself-is-one-element-not-a-rebuilt-matrix)
— elegant, cheaper and correct in general — is the **wrong choice here**, because it is the on-axis
form and the shipped pixel stage implements the off-axis one.

**So the check to run on any title in this family, before writing the per-eye maths:** do the shipped
shaders sample a stereo-parameter texture? On a title that shipped with 3D Vision support the answer is
likely yes, and it decides your formula.

Related on the same day: this title's two-eye path is built and its shear is
[confirmed to reach the screen](#2026-09-04b--on-ue3-a-per-eye-shear-written-to-vertex-c0-reaches-the-screen),
and the one-element form turned out to be **already present in its code** as the constant term of the
shear it had been using all along — the two forms differ by exactly a constant NDC shift, measured
across six vertices from 12 to 8,000 units of depth `[verified-numerically 2026-09-04]`.

### 2026-09-04: XIII's shaders are assembly TEXT in the DLL, and UE2's two pipelines share one transform

Two static results from XIII (UE2 / D3D8), read out of the shipped renderer DLL with nothing running
`[inferred-static 2026-09-04, n=1 binary]`. Both have engine-agnostic forms on the techniques page
([shader assembly text](../techniques/README.md#a-fourth-case-the-shader-is-assembly-text-and-it-ships-in-the-binary),
[one edit for both pipelines](../techniques/README.md#if-both-pipelines-read-the-same-transform-per-eye-stereo-is-one-edit)).

- **This build ships no shader bytecode at all** — the renderer holds three `vs.1.0` **assembly source
  strings** and assembles them at device-init, producing the six handles the earlier live run counted.
  Reading the text gave the constant map outright: the transform at `c0..c3` in row-vector order, a
  flat colour at `c4`, two lookup vectors at `c5`/`c6`. One of the three is identifiably the cel-shade
  **outline** pass — position pushed along the normal, flat colour — which upgrades a 2026-09-03
  `[hypothesis]` to fact. Six Xbox-format pixel-shader strings also ship and **cannot be assembled by
  the PC path**; console-port leftovers, and a reminder that a shipped string is not a shipped feature.
- **⭐ Both upload sites build `c0..c3` as `World × View × Projection` from the renderer's own
  `SetTransform` caches.** That is the same `V` and `P` the fixed-function path receives, so on this
  build **per-eye stereo is one operation for both pipelines**: substitute the per-eye `V` and `P`
  through `SetTransform` for fixed-function draws, and recompose the register block for programmable
  ones. It also disproves the earlier "two stacked matrices" reading of the `c0 ×8` upload — one matrix
  plus four parameter registers.
- **Status:** the per-eye stereo build exists, is `[compile-verified 2026-09-04]` and its maths
  `[verified-numerically 2026-09-04, 9,209 checks, 5 deliberate mutations all caught]`, and **has never
  rendered a frame**. Its draw path checks the uploaded block against the shadowed product at draw time
  and, on a mismatch, draws the geometry unmodified and counts it rather than dropping it.

### 2026-09-04: Enslaved's vtable patch now heals itself, and the estate-wide UE3 lesson

`[compile-verified 2026-09-04]`, not run. The proxy re-checks its patched device slots every `Present`
and re-applies any that have reverted **to the runtime's own original pointer** — the one unambiguous
case; a foreign pointer is logged with its module and left alone, because it may be a later hook that
chains onward. `BeginStateBlock`/`EndStateBlock` are hooked purely to log who records and whether the
constants slot survived, and the slot's state is now stamped the instant `Reset` returns rather than
inferred from a periodic summary. Whether re-arming yields a *working* stereo is the next launch's
question, not a claim.

**For any UE3 title in this estate** (Enslaved and Alice today): if you patch a D3D9 device vtable in
place, assume the state-block rewrite applies to you until a log says otherwise, and put the armed
check in before the next stereo observation — a disarmed stereo mod renders a perfectly good mono
frame and says nothing.

### ⭐ 2026-09-05: a 2010 UE3 retail build shipped with `DO_CHECK` ON — its assertions name its globals

`[measured 2026-09-04, n=1 binary]` · `[inferred-static 2026-09-05]`

UE3's `check()` macro stringifies the asserted expression (`Development/Src/Core/Inc/UnFile.h`):

```
#define check(expr)  { if(!(expr)) appFailAssert( #expr, __FILE__, __LINE__ ); … }
```

`GObjObjects` is **never** a string literal in UE3 source — every occurrence in the public mirror is
ordinary code, and the `debugf` messages beside it say "NULL object", "Invalid object index %i", "Empty
slot", none of which name the array. Yet the string `GObjObjects` appears **seven times** in one 2010
retail `Enslaved.exe`. It gets there through assertion sites such as `check( GObjObjects.Num() == 0 )` and
`check(GObjObjects(InIndex)==NULL)` in `UnObj.cpp` and
`check( GObjObjects.IsValidIndex( CurObjectIndex ) )` in `UnObjGC.cpp`.

**Why this matters for every UE3 project here.** The usual route to `GObjects` / `GNames` /
`ProcessEvent` is a byte signature, and the public SDK generators **do not supply one** —
`ItsBranK/UE3SDKGenerator`'s `Configuration.cpp` ships `GObjectsPattern`, `GNamesPattern` and
`ProcessEventPattern` as the literal string `"null"` with the offsets `NULL` and `ProcessEventIndex` `-1`
`[verified-live 2026-09-05, n=1 API read]`. They give you a `FindPattern` harness and a slot to put *your*
pattern in. So:

- **Grep the strings for the symbol name before hand-building any signature** in a UE3 binary. The
  assertion's failure call is emitted *inside* the function containing the test, so the global appears
  there as a **direct memory operand** — the address, not a hint toward it.
- **`__FILE__` is free confirmation beside every hit**, e.g. `…\Development\Src\Core\Src\UnObj.cpp`. It
  separates a real hit from a coincidence, names which assertion you are in, and leaks the studio's
  source-tree layout for every later hunt in the same binary.
- **One hit opens the whole binary.** `DO_CHECK` being on means *every* surviving `check()` — engine and
  game — contributes a stringified expression naming the variables it guards. `GNames`,
  `ProcessEvent`'s neighbourhood and cheat/console gates are all plausible beneficiaries.
- **Two independent cross-checks, since a signature is no longer available as the second one:** two
  *different* assertion sites naming the array should xref to code touching the **same** address; and
  shape-validate the result — `GObjObjects` is a `TArray<UObject*>`, so 32-bit UE3 gives
  `{ void* Data; INT ArrayNum; INT ArrayMax; }`, and a live read should show a heap pointer with
  `0 < ArrayNum <= ArrayMax` and element 0 dereferencing to an object whose vtable is in-module.

**Caveats.** Ninja Theory's 2010 branch will differ from the published mirror in detail, and inlining
duplicates sites — seven copies is consistent with a handful of distinct assertions, not seven of them.
Whether `DO_CHECK` is on is **per build**: check each title separately, and the check is simply whether any
assertion text is in the string pool at all. The engine-agnostic form is in
[techniques](../techniques/README.md#a-retail-build-that-shipped-its-assertions-names-its-own-globals).

Credit **CodeRedModding** (public UE3 source mirror; engine source is Epic Games') and **ItsBranK**
(`UE3SDKGenerator`, MIT). Read online; nothing cloned or copied. Generalised out of
[`enslaved-vr`](https://github.com/TefMeister/enslaved-vr).

### ⭐⭐ 2026-09-07: on UE3 the vertex-`c0` shear is confirmed as REAL STEREO — two eyes, and the baseline scales with IPD

`[verified-live 2026-09-07, n=1 launch]` · `[verified-numerically 2026-09-07, R² = 0.99948]`

The 2026-09-04b finding was that a per-eye shear written to vertex constant `c0` reaches the screen.
That establishes the write lands; it does **not** establish that two eyes are being produced, because
a single mono view translated sideways behaves identically. On 2026-09-07 the stronger claim was
measured, on a flat monitor, in one launch:

- **Alternating the eye once per `Present`** and capturing a 16-frame burst produced **exactly two
  clusters** of horizontal displacement — the signature of two eyes, since each capture lands on one
  or the other. 12 px separation at default IPD.
- **The stereo-OFF control in the same live scene returned spread `0` px on every frame**, in a scene
  with walking NPCs, drifting fog and idle animation. The noise floor is not small, it is zero, so
  every non-zero reading afterwards is signal.
- **Sweeping IPD gives a straight line through the origin:** 6.5 → 12 px, 12.5 → 22, 18.5 → 33,
  24.5 → 44; `separation = 1.7833 × ipd + 0.108`, R² = 0.99948, max residual 0.40 px. Proportional
  separation is what makes it a *baseline* rather than a coincidence.

**⚠️ And the trap this UE3 title threw, which will recur on every third-person game in the family.**
A red/cyan anaglyph showed the player character with almost no fringing while the world doubled
around her — which reads exactly like the classic UE3 failure where skinned character shaders take a
different constant register and never receive the shear. **It was wrong.** Sweeping *convergence*
moved her disparity from +78 px to −1 to +26, so she is sheared; she simply sits near the convergence
distance, because a third-person camera holds the hero at a roughly fixed range. **Zero disparity is
ambiguous between "not sheared" and "at the convergence plane" — change convergence and re-measure
before recording a per-shader gap.** Full method, controls and the tool-validation step:
[techniques → proving both eyes render](../techniques/README.md#proving-both-eyes-render--on-a-flat-monitor-in-one-launch).

Generalised out of
[`alice-madness-returns-vr`](https://github.com/TefMeister/alice-madness-returns-vr).

### ⭐⭐ 2026-09-09: on UE3, action bindings may live in a SECOND ini — and one title ships a working first-person camera on a letter key

`[verified-live 2026-09-09, n=1 launch]`, on Alice: Madness Returns. **This is the single
highest-value check any UE3 project on the estate can run, and it costs one `grep` before a launch.**

⚠️ **This is a studio habit, not a UE3 convention** `[reported 2026-09-10]`. Public UE3
documentation puts bindings in `<Game>Input.ini` under `[Engine.Input]`, with `DefaultInput.ini` as
the shipped template — the second file below, and its `KeyBindArray` row syntax, appear nowhere in
it. **So do not hunt for a same-named file in another UE3 title; glob and grep the vocabulary
instead.** That a studio can put the half you need somewhere the engine docs never mention is the
transferable part.

`<Game>Input.ini` is the file everyone reads, and on at least one UE3 title it holds **only axes and
aliases**. The *action* bindings live in a second file in the same directory — there,
`AliceControlLayout.ini`:

```
KeyBindArray1=(Name="T",  Command="EnterFPSByRS | OnRelease ToggleCloseFollowCamera")
KeyBindArray1=(Name="XboxTypeS_RightThumbstick",  Command="ToggleGhost | OnRelease ToggleCloseFollowCamera |EnterFPS")
```

That is **a working first-person camera in the retail build, on `T`, needing no mod, no rebind and no
console** — on a project that had spent four sessions on camera control and had correctly established
that the build exposes no developer console. Its primary home is a right-stick click, the controller
chord this page already warns keyboard probing will never find; what was new is that it was *also* on
a plain letter key, and nobody pressed it because the file naming it was never opened.

**The generalisable half, which matters for `enslaved-vr` directly:** *"the console is absent in this
build"* does not imply *"the game's commands are unreachable"*. **A key binding that names an engine
command is a command channel with no console in the path.**

**⛔ But reading is not writing** `[disproved 2026-09-09]`. The same session bound three unused
commands to three free keys in both copies of the layout file, game closed — nothing happened, and
the rows survived in the file. Ambiguous, so a command **known to work** was moved to a new key: `G`
given the exact command `T` carries. `G` did nothing; `T` still entered first person seconds later in
the same run. **This game reads its shipped layout and ignores rows added to it**; the loading
mechanism is not established `[hypothesis]`. Whether other UE3 titles re-read it is a separate
question per title, and the check costs one relaunch.

⚠️ The same file also names `ChangeCameraMode`, `ToggleCloseFollowCamera`, `TogglePOI`,
`ToggleGhost`, `togglephysicsmode`, `BugItForGameController` and `StatUnitAndStatFPS`. Only
`EnterFPSByRS` was actually run — **the rest are leads, not evidence** `[reported 2026-09-09]`.

Method and the general rule: [techniques → enumerate every input config the game
ships](../techniques/README.md#enumerate-every-input-config-the-game-ships--and-read-them-dont-write-them).
Generalised out of
[`alice-madness-returns-vr`](https://github.com/TefMeister/alice-madness-returns-vr).

### ⭐ 2026-09-09: on UE3, hunt assertion strings BEFORE prologue bytes — measured, not argued

`[verified-numerically 2026-09-09, n=1 binary]`, on Enslaved. This settles the ordering the
`DO_CHECK` section above left open.

A widely used UE3 SDK skips the unstable `ProcessEvent` vtable index — right call, since the two
published indices disagree (60 and 67) — and scans for the function's own prologue instead. **Those
published bytes do not fit a 2013 UE3 PC port**: `ProcessEvent` there has **one** `push imm32`, not
two (the build uses the older `_except_handler3` frame, so the handler comes from the scope table),
and `sub esp,0x54`, not `0x50`. A scanner built from the published bytes **matched exactly one
function in 23 MB, and it was the wrong one.**

**A prologue pattern encodes a compiler's exception scheme and a build's frame size, not the
function.** Its failure mode is the expensive kind — it returns nothing, which reads as *"the
function is absent"* rather than *"wrong compiler"*.

The assertion route from the `DO_CHECK` section found the same function **in one pass**: the only
VIRTUAL function among `UnCorSc.cpp`'s assertion-bearing functions — 1835 `.rdata` vtable slots
against **0** for every other candidate — asserting `!HasAnyFlags(RF_Unreachable)` at
`UnCorSc.cpp:6470`, returning `ret 0Ch`.

⛔ **And do not quote a `ProcessEvent` vtable index for Enslaved.** A derived **64** — which sat
neatly between the two published values and read as corroboration — is withdrawn
`[disproved 2026-09-09]`: adjacent vtables in that binary abut with no separator, so runs of
`.rdata` code pointers merge and every derived index shifts.

Full write-up and the general lesson: [techniques → a retail build that shipped its
assertions](../techniques/README.md#a-retail-build-that-shipped-its-assertions-names-its-own-globals).
Generalised out of [`enslaved-vr`](https://github.com/TefMeister/enslaved-vr). Credit the `unrealsdk`
project and the UE3 SDK-generator community for the skip-the-index framing, which is the half that
held.


### ⭐⭐ 2026-09-11: on UE1, `FSceneNode`'s sub-rect IS the eye — and the 2D defect is one fix, not one per entry point

Two sibling projects on this family wore a headset on 2026-09-10 and produced **the same class of
defect in opposite directions**, which is what makes this a family finding rather than two bug reports:

- **UE1 (Unreal Gold), our own D3D11 render device:** the HUD, explosions and projectile sprites were
  drawn **once across the whole window** instead of once per eye half — 2D given *no* stereo treatment.
  Wearer: *"explosions were coming from the sides and were off, so was the guns projectiles"*.
- **UE2 (XIII), our patched D3D8 device:** the HUD and menu were drawn **with the world's per-eye
  offset** — 2D given the *wrong* treatment. Wearer: *"both eyes line up fine in game but not in the
  menu … hud elements don't line up, like a objective marker that is supposed to point exactly what
  drawer to open, it slides around my view"*. `[reported 2026-09-10, n=1 wearer each]`

#### The UE1 answer is architectural, and it was in the engine's own interface the whole time

The UE1 render-device contract is public — the Unreal 226 Gold headers are vendored in dpjudas's
UT99VulkanDrv. `UnRenDev.h` gives `DrawComplexSurface`, `DrawGouraudPolygon`, `DrawTile`, `Draw3DLine`,
`Draw2DLine`, `Draw2DPoint`, `Lock`, `Unlock`, `SetSceneNode` — and **no eye or stereo concept appears
anywhere in it.** Every call's only spatial context is the `FSceneNode*`.

`UnRender.h` documents `FSceneNode` as *"a temporary object representing a portion of the world view to
render"*, carrying (in the engine's own comments) `X, Y` frame size, **`XB, YB` = "offset of top-left
active viewport"**, `FX, FY`, `FX2, FY2` half-size, a `Mirror` sign (±1.0), `NearClip`, `ViewPlanes[4]`,
`ComputeRenderSize()` and `ComputeRenderCoords()` `[inferred-static 2026-09-11]`.

**That sub-rect is a per-eye context the engine already maintains** — it exists for editor panes,
mirrors and warp-zone child frames. And two live render devices confirm that a correctly structured UE1
device uses it rather than the window:

- **XOpenGLDrv** (Smirftsch / OldUnreal) sets the viewport from the frame rect in `SetSceneNode` —
  `glViewport(Frame->XB, Viewport->SizeY - Frame->Y - Frame->YB, Frame->X, Frame->Y)` — builds the
  frustum from `Frame->FX`/`FY`, and positions tile vertices as `RFX2 * Z * (X - Frame->FX2)` /
  `RFY2 * Z * (Y - Frame->FY2)`: **relative to the current frame's centre, inside the current frame's
  viewport.** **UT99VulkanDrv** (Magnus Norddahl) does the same.
- **D3D9DrvRTX** (mmdanggg2, on Chris Dohnal's D3D9Drv) takes the other idiom and adds the origin
  explicitly: `RPX1 = X + Frame->XB`, `RPY1 = Y + Frame->YB`.

**⇒ Drive the eye passes with a half-width `FSceneNode` per eye (`XB = 0`, then `XB = SizeX/2`, with
`X = SizeX/2`) and every 2D entry point becomes correct at once** — including `Draw2DLine` and
`Draw2DPoint`, which have the identical problem and are easy to forget
`[hypothesis 2026-09-11 — mechanism read from source, sufficiency untested]`. This is the family's
instance of the general rule now recorded in `techniques/` ("look for a sub-viewport concept the engine
already has"), and UE1 is the cleanest example of it anywhere in this library.

#### On UE1 the `Z` argument looks like a free 2D-vs-3D discriminator — but the retail renderer is unproven

This matters because the HUD and the explosions need **opposite** treatment and may share a path. In
**SurrealEngine** (dpjudas's open UE1 reimplementation): `RenderCanvas.cpp` draws **all** canvas / HUD /
menu / font / console tiles at **`Z = 1.0f`**; `VisibleCorona.cpp` takes a **world** position, transforms
and perspective-divides it, and submits it **through `DrawTile` with real depth**; `VisibleSprite.cpp`
draws `DT_Sprite` actors as **world-space camera-facing quads** via `DrawGouraudPolygon`
`[inferred-static 2026-09-11]`.

⚠️ **For the retail/227 `URender` this is NOT settled** — that subsystem is not public. Two things
point at sprites using `DrawTile` there: `DrawTile` carries both a `FSpanBuffer* Span` and a real `Z`,
which only make sense for occluded in-world billboards (the HUD passes `Span = NULL`, `Z = 1`); and
**Han** (OldUnreal) proposed in 2016-05 giving sprites *"dedicated interfaces separate from DrawTile"*,
which only reads as a change if they already use it.

**Two cheap tests, for anyone on this family:** log `Z` and `Span != NULL` per `DrawTile` for one frame
with an explosion on screen (`Z != 1.0` ⇒ already projected with that eye's transform, so it must be
drawn *inside* the eye pass and **never replayed with a flat shift** — replaying it is precisely what
puts explosions out at the sides); and run stock with **XOpenGLDrv's `NoDrawTile`** switch, which shows
which elements travel that path with no code of your own.

#### ⚠️ What UE1/UE2 do NOT give you

- **227k's release notes contain nothing about stereo, eyes, or render-device interface extensions** —
  only Canvas validity checks, crosshair scale and texture types. Its one tile-related addition is a
  `WorldPosition` parameter on the **UnrealScript-side** `Canvas.DrawTile` — script-side, not
  device-side `[reported 2026-09-11]`.
- **⚠️ No public UE1 or UE2 render device does stereo at all.** UT99 Quest is an engine-level
  ARM64/OpenXR rebuild rather than a `URenderDevice`; DXU24 (Deus Ex) translates UE1 to UE5 at runtime;
  D3D9DrvRTX, XOpenGLDrv, UT99VulkanDrv and SurrealEngine are **all mono**. No source, thread or commit
  describing per-eye state tracking inside a UE1/UE2 device was found. The vorpX thread *"Unreal Engine
  1 games working in Stereo 3D?"* (2016-04) reached no conclusion. **So this account's two devices have
  no precedent to copy — and equally, nobody has published a reason they cannot work.**
- **No public documentation of UE2's `FRenderInterface` / `D3D8Drv` internals** — not how Canvas tiles
  are submitted, not whether they use an ortho matrix or pre-transformed vertices, not
  `SetTransform`/`TT_CameraToScreen`. The UDN "Two" pages cover Canvas *UnrealScript*, UnrealEd and
  terrain, not the C++ render interface. This compounds the existing note above that UE2's headers were
  never public.
- **⚠️ No HelixMod or 3Dmigoto fix exists for any UE2 game** — both tools are D3D9/D3D11 and UE2's
  D3D8 path is outside their reach. **There is no UE2 HUD-depth fix to copy.** The UE3 and UE4 universal
  fixes (already covered above for UE3) are the nearest relatives, and the *technique* transfers even
  though the code cannot. Closest relative of all is **Vireio Perception's `D3DProxyDeviceUnreal`**,
  whose feature list includes *"HUD and GUI resizing and 3D depth adjustment"* with the HUD on a
  secondary render target — but the current master is a rewritten v4 silent on the subject, and the two
  MTBS3D pages documenting the 2.x modes **403 automated fetch**. Recorded as an unverified browser
  lead, **not** as a negative result.

#### The end state for both generations is the same, and one project can reach it sooner

**Render the 2D layer once into a texture and submit it as a quad in the world** — the approach UT99
Quest ships, and the one OpenXR standardises as `XrCompositionLayerQuad`. Full reasoning in
`techniques/` → *"The end state is not a per-eye 2D shift at all"*. ⭐ **Relevant to the split within
this family: a project already running over OpenXR can use that layer type directly**, whereas one
presenting half-SBS to a desktop compositor cannot — so on this engine family the OpenXR path reaches
the good 2D design earlier, which is a reason to prefer it beyond per-view poses.

Generalised from [`unreal-gold-vr`](https://github.com/TefMeister/unreal-gold-vr) and
[`XIII2003-vr`](https://github.com/TefMeister/XIII2003-vr) — their 2026-09-10 headset runs and the
2026-09-11 research passes in each project's `external-research/topics/`.

### UE3: never call the viewport Draw twice; ask the engine for a two-view family instead (2026-09-23)

From **Mastersellz's BL1GOTYVR**, a headset-tested OpenXR mod for Borderlands GOTY Enhanced (UE3, Win64,
D3D11), `docs/HOOK_RESEARCH.md` `[reported]` (no licence found in the repository — study only):
<https://github.com/Mastersellz/BL1GOTYVR>

- **Re-entering `GameViewportClient::Draw` twice per frame corrupts the UE3 heap** (`0xC0000374`).
  Their stable route is alternate-eye: one Draw per frame, with the camera saved, posed and restored
  around it.
- **Same-frame stereo without re-entry:** hand UE3's own render-command constructor a temporary view
  family holding two views. The engine then allocates, copies, registers and destroys both itself;
  3,900+ frames ran clean. Only raising the view count on the existing command is unsafe — it has no
  spare capacity and the view copy is not a plain memory copy.
- **The scene view belongs to a render-thread command** that may destroy it before returning, so
  writing matrices after the call faults. Two restore caches inside the view must carry the pose too.
- **Find the camera by reflection**, and reject class-default (`Default__…`) objects, which look like
  live cameras. In Borderlands the standard `PlayerCamera` was null and the view lived on the game's own
  player-controller subclass.
- **Queue every hook and enable them together**: enabling one at a time raced the render thread.

Siblings this applies to `[hypothesis]`: `bulletstorm-vr` (UE3, D3D11, 64-bit — the closest match),
`enslaved-vr` and `alice-madness-returns-vr` (UE3, D3D9, 32-bit), and `borderlands-goty-vr` itself,
whose board now faces the question of whether to continue given that this mod exists. From the
2026-09-23 `/gr` inbox drop; found through phunkaeg's VR Modding Playbook.

### Where the view is decided each tick, and where to turn it (2026-10-04)

- **Stock UE3 updates every player camera in ONE loop, after all actors tick.** In Enslaved that loop calls
  `PlayerCamera->eventUpdateCamera(DeltaTime)` for each player controller; `Camera.UpdateCamera`,
  `FillCameraCache` and `GetCameraViewPoint` are all **script** there, so `CameraCache.POV` is written inside that
  loop and drawing only copies it out `[inferred-static 2026-10-04]`. The first instruction after the loop is a
  write point that changes the view rather than annotating it; a write from `Present` is too late, because the next
  tick's loop overwrites the cache first. Enslaved's numpad yaw test sits there, untested.
- **Write, draw, restore.** BL1GOTYVR keeps its write inside the drawing window: it saves the controller's view,
  writes the head pose, calls `Draw` once, and restores the saved view afterwards, so game logic (aim, movement,
  AI) never sees the turned view `[reported 2026-10-04]`. A write that is never restored can feed into the next
  tick if the camera update starts from last tick's cache `[hypothesis]`.
- **Generated `eventXxx()` thunks call `ProcessEvent` through one fixed vtable slot**, so counting them is a cheap,
  compiler-independent way to read the slot: in Enslaved 845 of 850 `FindFunctionChecked` call sites are followed by a
  `+0x100` vtable call, slot 64 `[inferred-static 2026-10-04, n=845]`. This replaces the `.rdata` run-length method,
  which merged abutting vtables.

From `enslaved-vr` (dossier §9h, `modding-notes/2026-10-04-pd-the-camera-is-decided-in-one-loop-and-the-yaw-test-is-built.md`)
and its `/gr` topic on BL1GOTYVR (2026-10-04).

### UE3 on Direct3D 9 reaches OpenXR through DXVK, with no Ex device and no memory rewrite (2026-12-23 sweep)

From `enslaved-vr`'s research lane; univrsal's **ue3-vr** (zlib licence; Remember Me and, since v0.4.0 of 2026-12-05, Enslaved)
<https://github.com/univrsal/ue3-vr> `[reported 2026-12-23]`:

- The shared-picture road needs a Direct3D 9**Ex** device, which refuses MANAGED memory, which UE3 games may ask for. ue3-vr keeps the game on plain
  Direct3D 9, puts **DXVK** under it, and hands DXVK's Vulkan images to OpenXR's Vulkan binding. None of those walls is met.
- Two views in one frame's family (the road recommended above), **each with its own view state**, so effects with a memory do not mix the eyes.
- **Two faults to expect when the eyes share one wide picture**, both right eye only: a constant that turns pixel position into screen space
  carries the size of an eye but not its **offset** (depth-faded fog and light break into horizontal bands); a per-view copy of the scene colour copies the
  wrong region (cut smoke, hard fog edges). Shadows shifted opposite ways in the two eyes under lopsided fields of view were still open there.
- **Capturing it:** RenderDoc crashed with the OpenXR side running; drawing both eyes flat with the headset's real lopsided field of view typed in gave the
  same faults without a headset.

Siblings: `enslaved-vr` (this very game), `alice-madness-returns-vr` (UE3, D3D9, 32-bit) `[hypothesis]`. Also new in the family: a public VR mod for
Bulletstorm: Full Clip Edition by CR4zyHoBb1T52P1Ck (MIT, beta r221) with hand reloads on all seven campaign guns
<https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES>.

## See also

- [engines index](../engines-index.md) — the "Unreal Engine 2 / 3" row.
- [OldUnreal](https://github.com/OldUnreal) — community custodians of UE1; their 227k patch is
  the foundation of the Unreal Gold project.

**2026-09-29 (UE3, two projects):** Alice's `ScreenToShadowMatrix` is the second sighting of a screen-space pass keeping the unedited camera ([techniques](../techniques/README.md#screen-space-passes-that-rebuild-world-position-keep-the-unedited-camera)); Enslaved creates almost everything in `D3DPOOL_MANAGED`, which rules out a cheap D3D9Ex upgrade ([techniques](../techniques/README.md#count-the-memory-pools-before-planning-a-d3d9ex-output-path)), and its DirectX 10 mode will not window itself `[verified-live 2026-09-29, n=1 each]`.
