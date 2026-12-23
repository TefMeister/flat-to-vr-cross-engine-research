# Unreal Engine 4–5 (through UEVR)

*One page per engine family this account has at least one conversion project on. This page holds
the **shared, cross-game truth** for the family; everything game-specific lives in each project's
`ENGINE-DOSSIER.md`, linked below. The [engines index](../engines-index.md) has the one-line
orientation row. Curated by the cross-project research sweep. Page started 2026-10-26.*

## Identity

- **Engine:** Epic's Unreal Engine 4.8 to 5.x. The older generations (UE1–3) have their own page,
  [unreal-1-3.md](./unreal-1-3.md); UEVR does not reach them.
- **Render API:** Direct3D 11 or 12.
- **Known public VR path:** **praydog's UEVR**, a turnkey injector that drives the engine's own stereo
  through its reflection system. Most UE4/5 VR work, ours included, is a layer on top of UEVR: community
  Lua profiles, C++ plugins, or both. PureDark's fork adds frame warping
  (see [runtime layers](../runtime-layers/README.md#frame-warping-as-a-plug-in-puredarks-afw)).

## Our projects on this engine

| Game | Engine dossier | Project repo |
| --- | --- | --- |
| Silent Hill 2 (2024 remake), UE 5.1 — a native C++ UEVR plugin beside praydog's own plugin and a community Lua pack | [`ENGINE-DOSSIER.md`](https://github.com/TefMeister/silent-hill-2-remake-vr/blob/main/engine-research/ENGINE-DOSSIER.md) | [`silent-hill-2-remake-vr`](https://github.com/TefMeister/silent-hill-2-remake-vr) |

## Shared findings

*Everything below is from one project so far (`n=1` by construction), but each finding is about UEVR or
the engine, not about the game.*

### C++ plugins edit the pad before Lua, and Lua always edits last

Read in UEVR's public source by our `/gr` lane (praydog's master and PureDark's AFW fork carry the same
lines) `[inferred-static 2026-10-26]`:

- Every pad callback, from a C++ plugin or from Lua, sits in **one list** that each pad poll walks front to
  back, each callback editing the same controller state. Whoever registered last has the final word.
- **C++ plugins register at start-up**, in **file-name order** (the loader keeps plugins in a sorted map).
- **Lua registers on UEVR's first frame, and is removed and re-added at the end on every "Reset
  scripts".** So a C++ plugin cannot stay after Lua by load order alone.

So on any UEVR game: **C++ sees the real controller first, Lua has the last word.** A project that ports a
community Lua profile to C++ piece by piece will meet "one press does two things" while both still write
the pad; the clean fix is to switch the Lua profile's pad writes off, not to try to undo them from C++.
Corroborated live: the UEVR MCP plugin's simulated pad (file name sorting after ours) was applied after our
plugin's callback, so our plugin never saw it `[verified-live 2026-10-24]`.
Write-up: `silent-hill-2-remake-vr/external-research/topics/2026-10-26-uevr-runs-cpp-plugins-before-lua-on-the-pad.md`.

### Running it with no headset

UEVR attached with the headset runtime idle failed to start its D3D12 framework every frame, and the game's
first screen took no input. Starting the game with `XR_RUNTIME_JSON` pointing at the OpenXR Simulator's
manifest ran it in VR on the simulator `[verified-live 2026-10-24, n=3]`. Starting a Steam game from its
exe needs the Steam app id in the environment, or the save profile is missing; see
[techniques](../techniques/README.md#launching-a-steamworks-game-directly).

### Reading a shipping exe with no RTTI

Two static methods that worked on a 98 MB UE5 shipping build `[inferred-static 2026-10-24]`:

- **UFunction name → native wrapper:** the engine keeps `{name pointer, exec function}` pairs in read-only
  data. Find the pointer to the UTF-8 name; the next pointer is the wrapper. Two tables point at each name;
  the pair table is the one whose neighbours are code addresses near each other.
- **Class → vtable:** the class name (UTF-16) is referenced in its `StaticClass()`; the registration call
  there passes the class's internal constructor, which jumps to the real constructor, whose first store of
  an address into the object is the vtable.

Reflected property **names** by offset were not recovered this way; naming them live through the UEVR
MCP's object inspection was quicker.

### Two traps when steering gameplay from a plugin

- **Forcing a UFunction's answer does not reach native callers.** A `IsFireReady` UFunction is only a
  wrapper round a virtual; the game's own fire path calls the virtual directly, so forcing the UFunction to
  true changed nothing `[verified-live 2026-10-24, n=1]`. Find the virtual before hooking the wrapper.
- **Event hooks go on the object's own Blueprint class.** A hook on the base class's UFunction never fired
  for `OnFirePerformed`, because the weapon's Blueprint class overrides it; hooking the Blueprint class's
  function did fire `[verified-live 2026-10-24, n=1]`.

### The frame order: when UEVR moves the hands, and when a bone write reaches the picture

Generalised 2026-11-07 from [`silent-hill-2-remake-vr`](https://github.com/TefMeister/silent-hill-2-remake-vr)
(dossier §7, note 2026-11-06b). It holds for any UEVR mod that places a mesh on the motion controllers.

- **UEVR moves the motion-controller components and every UObjectHook attachment at the SECOND eye's
  `on_pre_calculate_stereo_view_offset`**, not at the engine tick. A plugin's `on_pre_engine_tick` still sees the
  previous frame's controller pose; the fresh pose exists from the second eye's view step on
  `[inferred-static 2026-11-06, praydog's UObjectHook.cpp]`.
- **A `UPoseableMeshComponent`'s bone writes reach the picture only after its own tick**, so a target set at the
  pre-tick is drawn the same frame and one set at view time is drawn a frame later `[reported; one forum report of
  the same one-frame lag, n=1 project]`.
- Together they make a gun turned toward the fresh controller at view time sit one frame ahead of a hand placed on it:
  the hand "slides" on the gun. The cure that project chose: draw the gun where the hands were solved for, and take only
  the hands' NEXT targets from the fresh controller (unworn when written).

### Where UEVR waits for the headset (`VR_SynchronizationMode`) costs frame time

From the same project (dossier §6, `[measured 2026-11-05, simulator, A/B/A, n=2 per setting]`): the setting is where
UEVR calls `xrWaitFrame`: 0 Early (the frame's first hooked render command), 1 Late (top of the Present hook), 2 Very
Late (just after Present, for the next frame), all on the render thread. On that game, Early took the frame from 13.0
to 11.2 ms (the 90 Hz cap). ⚠️ In the headset the same day Early gave a black screen through Virtual Desktop and was
put back to Very Late (note 2026-11-06), so a simulator gain here needs a headset check before it is kept.

### ⚠️ A connector plugin can cost more than the mod: measure with it out

The UEVR-MCP connector dll (`uevr_mcp.dll` 1.0.0) cost about 7 ms a frame on that project, because it rewrote a
crash-breadcrumb file around six times a frame (the throttle in its source is broken in 1.0.0; fixed on master,
unreleased when measured) `[measured 2026-11-05, simulator, A/B/A]`. Keep a live-reading connector out of the profile
for any run that measures frame time.

### Plugin traps from a shipped UEVR plugin, via the playbook (2026-11-21)

phunkaeg's VR Modding Playbook, chapter 18 (refreshed 2026-11-16), lists what the System Shock remake's companion UEVR
plugin learned in production `[reported 2026-11-21, read through the playbook]`. The ones that transfer to any UEVR
plugin:

- **An object lookup that misses scans the whole object array** (about 105 ms over some 176,000 objects there): a
  periodic check made of misses gave a stutter every 6.8 s, and a class not loaded in some areas misses every time.
  Give lookups that can miss a cheap path, and drop cached objects on a level change. Hold UObjects rooted, or the
  garbage collector frees them.
- **UEVR places the hands by the view's yaw only, while the head renders with the full rotation**: on a pawn that
  pitches or rolls (flight, a vehicle) the hands drift off. Move only the yaw into the pawn.
- **Functions called only from Blueprint never reach UEVR's function hook.**
- **VR controller input goes to the lowest polled XInput slot only.**
- **Additive UI writes colour but no alpha and vanishes in the headset**; a reticle drawn with depth testing off
  shimmers under DLSS.
- **A newer MSVC runtime in the plugin than the game's** can make the first `std::mutex` lock throw (see
  [runtime layers](../runtime-layers/README.md) → "A game's own old C++ runtime").

<https://github.com/phunkaeg/vr-modding-playbook/blob/main/docs/18-beyond-the-native-injector.md>

### A hang or crash at quit may be UEVR's own clean-up running during process exit (2026-11-21)

UEVR keeps one global framework object; at `ExitProcess` the C runtime's destructors used to tear it down after the
game's other threads were already dead, and releasing Direct3D 12 resources then could hang in the driver (TEKKEN 8
demo, about 15 minutes with no window). joeyhodge's fork stopped doing that clean-up on process exit in commit
`51ef1b0` (2026-11-19), keeping it for an explicit unload; not in a release when read `[reported 2026-11-21]`
(<https://github.com/joeyhodge/UEVR/commit/51ef1b0>). Whether the quit crashes on our Silent Hill 2 build are the same
chain is open `[hypothesis]`. The general rule: [techniques](../techniques/README.md) → "At process exit, do not tear
your framework down".

### Ask the running engine

UEVR-MCP (elliotttate) reads the engine's reflection live: objects, fields, calls, hooks and a simulated
pad. See [techniques](../techniques/README.md) → "Ask the running engine itself".

### Using more processor cores for the render thread's lists: why it can lose, and the knobs (2026-12-12 sweep)

From `silent-hill-2-remake-vr` (dossier §6 and its 12-10/12-11 notes) and Epic's own forum `[reported 2026-12-12]`:

- In the 5.1-to-5.4 era the render graph asked for its command lists to be translated on the one RHI thread: a 2023
  forum post found `bParallelTranslate` always false in `FRDGBuilder::SetupParallelExecute`, the same thing our
  Silent Hill 2 reader found in the shipped game.
- Turning parallel translation on can cost time: Epic staff (2025, UE 5.5) explained that the thread that submits to
  the card then does much more work, and many small command lists also cost on the card; the cure was fewer, larger
  jobs (`r.RHICmd.ParallelTranslate.MaxCommandsPerTranslate` 2048, a 5.5+ setting).
- In 5.4-era code the render graph groups passes into one worker list by `r.RDG.ParallelExecute.PassMin` (default 1)
  and `.PassMax` (default 32). Raising them is a cheap way to try "fewer, bigger lists" before writing any code.
- Measure lists and submits per frame (count `ExecuteCommandLists`) before and after, as Epic suggests.

On Silent Hill 2 our worker-thread switch paid indoors and lost outdoors, which matches this pattern `[hypothesis]`.
Sources: <https://forums.unrealengine.com/t/why-paralleltranslate-made-our-game-slower/2653204>,
<https://forums.unrealengine.com/t/why-parallel-translation-of-rhi-command-is-implemented-but-not-come-into-effect-on-all-platforms/1204370>.

### UEVR: a gamma hook that could land in the wrong slot, and an eye-staleness guard (2026-12-12 sweep)

From `silent-hill-2-remake-vr`'s research lane `[reported 2026-12-12]`:

- **UEVR PR #433** (Remleo, merged 2026-08-30, in nightly 01143): the search for the render target's gamma slot could
  read "not found" as "found", so UEVR wrote its gamma function into a wrong slot of the render target's function
  table, silently. The log shows a failed search on the line before "Hooked FRenderTarget!". It names Silent Hill 2,
  The Outer Worlds 2 and Gylt; with the fix "the second eye matches the first". Forks based before 2026-08-30
  (PureDark's AFW among them) do not have it: check the log of any UEVR build for that pattern.
- **joeyhodge's fork**, release of 2026-12-11: an opt-in "Guard Native Fix Stereo Submit" setting (D3D12, Native
  Stereo Fix on): when the right eye's frame is stale, it skips handing the scene to the headset for that frame
  instead of showing two game moments; the menu counts the frames withheld.

Sources: <https://github.com/praydog/UEVR/pull/433>, <https://github.com/joeyhodge/UEVR/commit/4c6a656>.

### One eye shows noise or a ghost: pictures the engine makes and never wipes (UE 5.1 Lumen reflections, 2026-12-19)

From [`silent-hill-2-remake-vr`](https://github.com/TefMeister/silent-hill-2-remake-vr) dossier §32-34. With full Lumen reflections on, the right eye showed
magenta and green noise with a faint zoomed second picture whenever the game was paused. Switching features off one by one only **moved** which
leftovers showed, and that was the clue: nothing was drawing the mess, it was old memory.

- The render graph makes its pictures without wiping them unless the pass asks. Lumen's resolve and smoothing steps write **tile by tile**,
  only where a tile reflects; everywhere else the picture still holds whatever used that memory before. In one eye that may be harmless; with a
  second view the leftover is another eye's or another size's picture.
- **The cure:** wipe the four pictures as they are made (`Lumen.Reflections.ResolvedSpecularIndirect`, `ResolveVariance`, `TraceRadiance`,
  `TraceHit`): the first two took the paused right eye from 77 to 4.6 of 255 (10 of 10 pauses over 2 starts), all four to 0.5, for about 0.08 ms a frame `[verified-live
  2026-12-19, real headset lying still]`. The engine names every one of these pictures, so its creation call can be found from the name.
- **The quick test on any UE5 game:** `r.Lumen.Reflections.BilateralFilter 0`. If the noise goes, this is the family; the setting itself is not the
  cure, it only hands back a picture that happens to be wiped.

### Adding a weapon or an object the game does not have, while it runs (UE 5.1, 2026-12-22/23)

From `silent-hill-2-remake-vr` dossier §38, all from a C++ plugin through reflection, nothing packed or cooked:

- **A second gun of an existing class** made with `GameplayStatics.BeginDeferredActorSpawnFromClass` and `FinishSpawningActor` (owner set in
  between) and written into the game's "equipped weapon" slot **is** the weapon in hand: the game's own fire shoots it, with its own rounds
  `[verified-live 2026-12-22, n=1 session]`.
- **Its shape from a plain file:** `ProceduralMeshComponent.CreateMeshSection` accepts lists that live in the plugin's own memory for the length of
  the call (pointer, count, count). Front faces run clockwise. Build the parts once and keep them: rebuilding at each draw cost 40 to 55 ms.
- **A class not in memory yet:** `KismetSystemLibrary` `MakeSoftClassPath` -> `Conv_SoftClassPathToSoftClassRef` -> `LoadClassAsset_Blocking`.
- **Keep, do not remake:** a gun put away can stay alive, hidden (`SetActorHiddenInGame`); a draw then costs 0.2 to 0.5 ms instead of 40 to 115.
- ⚠️ A component's `IsVisible` says yes while its actor is hidden: never proof that something is drawn.
- **A thing only the reflections see:** a mesh with `bRenderInMainPass` **and** `bRenderInDepthPass` off still shows in Lumen reflections (with the main
  pass alone off, fog treats it as solid) `[measured 2026-12-19, n=1 spot]`.

### Why every switch to the flat cutscene screen hitches (2026-12-19)

UEVR's 2D mode sizes the eye pictures from the game **window**, VR mode from the headset, so each change makes every swapchain, the view targets and
the DLSS feature again; no setting avoids it `[inferred-static 2026-12-19, AFW fc8de10]`. Ways out: a window whose shape makes both sizes equal, a
backend build that keeps the eye size, or a cutscene screen of your own inside 3D mode. And **end a cutscene on the view, not on the game's flag**:
in Silent Hill 2 the "in a cutscene" flag stayed up for about 25 s after the player had the camera back `[verified-live 2026-12-19, n=2]`.

## See also

- [engines index](../engines-index.md) — the "Unreal Engine 4.8 – 5.x" row.
- [Unreal Engine 1–3](./unreal-1-3.md) — the older generations, where UEVR does not reach.
- [runtime layers](../runtime-layers/README.md) — PureDark's frame warping and the OpenXR Simulator.
