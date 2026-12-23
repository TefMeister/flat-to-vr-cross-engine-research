# Capcom RE Engine

*One page per engine family this account has at least one conversion project on. This page holds
the **shared, cross-game truth** for the family; everything game-specific lives in each project's
`ENGINE-DOSSIER.md`, linked below. The [engines index](../engines-index.md) has the one-line
orientation row. Curated by the cross-project research sweep.*

## Identity

- **Engine:** Capcom's RE Engine (Resident Evil 7 onwards, Devil May Cry 5, Monster Hunter
  Rise, and others).
- **Render API:** Direct3D 11 / Direct3D 12 (Vulkan on some platforms).
- **Known public VR path:** **turnkey** — the engine ships its own OpenVR path, and
  [REFramework](https://github.com/praydog/REFramework) (praydog and contributors) activates it.
  The best-supported non-Unreal case in this library. REFramework also exposes a Lua scripting
  API and a native C++ plugin API, which is where our own work in this family lives.

## Our projects on this engine

| Game | Engine dossier | Project repo |
| --- | --- | --- |
| Resident Evil Village (2021) — picture-in-picture sniper scope — native C++ REFramework plugin | [`ENGINE-DOSSIER.md`](https://github.com/TefMeister/re-village-scope-vr/blob/main/engine-research/ENGINE-DOSSIER.md) | [`re-village-scope-vr`](https://github.com/TefMeister/re-village-scope-vr) |
| Resident Evil 2 Remake (2019) — Visceral | [`ENGINE-DOSSIER.md`](https://github.com/TefMeister/visceral-re2-vr/blob/main/engine-research/ENGINE-DOSSIER.md) | [`visceral-re2-vr`](https://github.com/TefMeister/visceral-re2-vr) |
| Resident Evil 3 (2020) — Visceral RE3, a port of the RE2 work (same REFramework) | [`ENGINE-DOSSIER.md`](https://github.com/TefMeister/visceral-re3-vr/blob/main/engine-research/ENGINE-DOSSIER.md) | [`visceral-re3-vr`](https://github.com/TefMeister/visceral-re3-vr) |
| Resident Evil Village (2021) — Visceral RE8, Andyalpa's "Hands Off" pack ported to C++ (added 2026-10-26) | none yet | [`visceral-re8-vr`](https://github.com/TefMeister/visceral-re8-vr) |
| Resident Evil 4 (2023) — Visceral RE4, small add-ons for Talemann's RE4 VR mod (added 2026-11-01) | private repo for now | `visceral-re4-vr` (private) |
| Resident Evil 2 Remake (2019) — arcade controls — retired; superseded by Visceral | [`ENGINE-DOSSIER.md`](https://github.com/TefMeister/arcade-controls-re2-vr/blob/main/engine-research/ENGINE-DOSSIER.md) | [`arcade-controls-re2-vr`](https://github.com/TefMeister/arcade-controls-re2-vr) |

## Shared findings

*Seeded 2026-08-26; first filled 2026-08-31, from both RE Engine projects' own work plus public
sources. Each item carries a tag for how well it is actually known.*

### Spawning a visible object is prefab instantiation, not component assembly

`[verified-live 2026-08-28, n=1 game (RE Village), five recipes tried]` A GameObject built up at
runtime from components — create the object, add a mesh component, point it at a mesh, assign a
material — will read as fully configured on every reflectable flag and still never render. The
engine-sanctioned route is `via.Prefab`: make the instance, point it at a shipped `.pfb` path,
confirm the prefab resolved, then instantiate it into a folder at a position. The engine assembles
and registers the whole object itself, and it is born visible.

Public precedent for the same conclusion sits in alphazolam's **EMV Engine**, which supports
spawning prefabs across every RE Engine title it covers and warns that its own component-level
spawner does not cope with complicated GameObjects. Treat hand-assembly as the exception.

⚠️ **Narrowed 2026-11-10: hand-assembly DOES draw on RE2 and RE3, once two traps are avoided.** A GameObject made with
`via.GameObject.create(name, folder)` plus a `via.render.Mesh` component, `setMesh` and `set_Material` with holders from
`sdk.create_resource`, drew in both eyes, lit by the room and fixed in the world `[verified-live 2026-11-10, simulator,
n=1 each game]`. The traps, both met: **created with no folder it draws nothing**; and **the first request for a
model's files in a session gives an object that never draws** (material not ready, 0 materials; re-handing the files
does not help), while a NEW object made a moment later draws at once, so build, wait a few frames, and remake it if it
is not ready (once was enough, n=2). Whether the five Village recipes above fell to one of these two traps is
`[hypothesis]`. Live page pictures: `Mesh.updatableMaterial()` must be called before `setMaterialTexture`, which
otherwise throws; swapping in another of the game's own textures then works `[verified-live, n=1]`, while a texture
file of our own making did not load yet `[measured 2026-11-10, n=3]`. Source:
[`visceral-re2-vr`](https://github.com/TefMeister/visceral-re2-vr) `modding-notes/2026-11-10-options-book-first-milestone-and-design-answers.md`.

**Corollary worth stealing:** a title's shipped `.pfb` and `.rtex` paths can be enumerated offline
from the published file lists in Ekey's **REE.PAK.Tool**, without unpacking anything — the
game-relative path is the listed path minus the archive prefix and the trailing numeric suffix.

Generalised from [`re-village-scope-vr/external-research/`](https://github.com/TefMeister/re-village-scope-vr/tree/main/external-research)
(`topics/2026-08-29-runtime-mesh-spawning-via-prefab-instantiate.md`).

### A mirror's real control panel is its own render layer — and you get it by hooking

`[verified-live 2026-08-30, n=1 game (RE Village)]` `via.render.Mirror` itself exposes very little:
register and unregister a scene, a visibility flag, a render target. The properties that actually
matter live on the **`via.render.layer.Scene` instance the engine creates per mirror** — clipping
enable and clip plane, background colour, image quality, the layer's camera, its output render
target, size and region.

Two consequences worth carrying to any other title in the family:

1. **That layer instance cannot be looked up.** Neither the scene-view nor the scene type exposes
   any layer accessor, and a full sweep of the type database (291 render-layer types) confirmed the
   catalogue has no sky layer either. The way in is an **observe-only hook on one of the layer's own
   accessors that retains every `this` pointer it sees** — reference-counted, keyed by address — and
   then matches your own instance by comparing the mirror it returns against the mirror you created.
   "Hook to acquire a handle the API will not hand you" is not RE-specific; see
   [techniques](../techniques/README.md#hook-to-acquire-a-handle-the-api-will-not-give-you).
2. **Turning that layer's clipping off removes the clip-plane cut in the mirror image, live.** In
   our case one property retired a compromise that had shaped the design for a week.

Generalised from [`re-village-scope-vr/modding-notes/`](https://github.com/TefMeister/re-village-scope-vr/tree/main/modding-notes)
(`2026-08-30-abi-root-cause-clipping-kill-layer-control-panel.md`).

### Scalar floats passed to `invoke` from the native C++ plugin SDK can land as zero

`[measured 2026-08-30, n=1 project]` **The most expensive single bug either RE Engine project has
hit.** In the REFramework native plugin SDK, arguments travel through pointer-width argument slots.
A `float4` passed as a pointer-to-value arrives intact; a **scalar float written as raw bits into
the argument slot arrived as 0.0 on every call.** Because 0.0 is also a plausible value, every write
of 0 appeared to succeed and every other write read back as a failure — which sent a long
investigation chasing an engine behaviour that did not exist. The encoding that verified was
**double bits in the argument slot**: floats double-promote on the *argument* path just as they are
long known to on the *return* path (the familiar `get_FOV` case).

**The rule this produced:** never trust a property write without reading it back, and **never read
back against the neutral value** — pick a probe value a broken path cannot produce. The robust form
is an encoding probe: try each candidate encoding in turn, read back after each, and lock the first
that verifies. We have found no public write-up of the argument-path behaviour; this is our own
first-party measurement, published so nobody pays for it twice. The general form is in
[techniques → silent no-ops](../techniques/README.md#silent-no-ops-verification-that-cannot-see-the-failure).

### The live exposure value is readable, so a custom pass can match the game's grading

`[verified-live 2026-08-30, n=1 game (RE Village)]` `via.render.ToneMapping`'s exposure getter, on
the main camera's GameObject, tracks the engine's own auto-exposure in real time — measured gliding
from a bright exterior to a dark interior over roughly a second and a half. Anything you composite
yourself — a scope image, a picture-in-picture, an overlay — can scale its exposure from that number
instead of being tuned once and then being wrong in every other lighting condition.

### The game's tone curve is a published one, and its parameters are readable

`[measured 2026-08-30]` for the values, `[inferred-static 2026-09-03]` for the identification, `n=1
game (RE Village)`. `via.render.ToneMapping` on the main camera exposes a *triple-section* tonemap
whose fields — a linear section given as **begin + length**, a toe, a shoulder to a white point, a
contrast — carry the live values 0.22 / 0.40 / 1.33 / 1.0. That vocabulary and those numbers are
**Hajime Uchimura's GT tonemap** (Polyphony Digital, CEDEC 2017) at its published defaults to the
digit. The engine's own algebra has not been read, and several fields (`SDRToe`/`HDRToe`,
`WhiteRange`, `TonemapRange`) do not map one-to-one onto the published parameter list, so this is a
strong fingerprint rather than a proof; nothing built on it depends on the identification, only on the
measured shape. Two consequences for anyone compositing into this family:

- **The white-point fields move with the zone** (`MinWhitePoint` 5.6 → 8.0 and `WhiteRange` 0.9 → 0.8
  going indoors, same session), so a custom pass that copies the curve should read them live, as the
  exposure section above already does — the scope plugin now samples the component at ~2 Hz.
- **In GT the straight section spans `m .. m + (P − m)·l / a`**, 0.22 → 0.532 at these values, **not**
  `m .. m + l` `[verified-numerically 2026-09-03]` for our implementation of the published formula;
  the game's own span is inferred. The "length" is a fraction of the headroom.

The curve was built as *one file compiled twice* so it could be checked with no launch — the method is
on the techniques page as
[test a runtime-compiled shader without the game](../techniques/README.md#test-a-runtime-compiled-shader-without-the-game-one-file-two-compilers).
Source: [`re-village-scope-vr/engine-research/`](https://github.com/TefMeister/re-village-scope-vr/tree/main/engine-research)
(dossier §7) and `modding-notes/2026-09-03-tone-curve-gt-shoulder.md`.

### A Lua GUI callback's `false` return was broken for nine days in 2026

`[reported]` `on_pre_gui_draw_element` returning `false` is the documented way to stop an element
drawing, and it is how HUD-hiding scripts across this family work. A refactor merged as
[PR #1503](https://github.com/praydog/REFramework/pull/1503) (2026-08-19) silently broke it; it was
fixed by **ErwinGunsmith** in [PR #1809](https://github.com/praydog/REFramework/pull/1809), merged
2026-08-28. **A REFramework build from that window runs your suppression script without error and
draws the element anyway.** If a HUD-hiding script "does nothing", check the framework revision date
before debugging your own code. The cause generalises — see
[techniques → silent no-ops](../techniques/README.md#silent-no-ops-verification-that-cannot-see-the-failure).

### The framework's release is eighteen months behind its master, and the Lua fixes are on master

`[reported 2026-09-04]` REFramework's newest tagged release is still **v1.5.9.1 (2025-03-05)**, while
`master` is committed to daily — read from the GitHub releases API and the commit list on 2026-09-04.
That gap is not a curiosity for anyone writing Lua on this family; it decides which bugs you have.

The first days of September 2026 alone carried a run of **Lua data-model fixes** on master — array
element setting, array element **type confusion**, and string/number ambiguity, plus managed-array and
managed-string creation fixes made while adapting to a newer RE Engine title — none of which is in any
release. The `on_pre_gui_draw_element` fix in the section above (PR #1809, 2026-08-28) is in the same
category.

**⚠️ Corrected 2026-09-04 — "release or master" is a false choice, and the third state is the common
one here.** A project on this family answered the question and its build is **neither**: it runs a
**fork** build taken for a feature no upstream branch offers, and that fork **publishes no releases at
all**, so every release check ever run against it returns nothing `[verified-live 2026-09-04]`. **A
fork build's version is a commit date and nothing else.** Ask for the date, not the tag.

**Three practical consequences, and the third is the one that gets missed:**

- **On a release build**, a script that mishandles an array element or confuses a numeric string may be
  hitting known, already-fixed framework behaviour. Check the revision before rewriting your own code.
- **On a master build**, you get those fixes and also any regression of the week — the 2026-08 GUI
  callback break lived on master for nine days.
- **On a fork or pinned build, a fix newer than your build is not evidence you have the bug.** Whether
  an upstream fix repairs a long-standing defect or a **recent regression** decides whether an older
  build is affected at all, and a commit title cannot tell you which. The project above is pinned to a
  build from **March 2026**, months before the GUI regression window, so the one fix that would have
  argued for upgrading was one it never needed — and its standing rule against upgrading stands
  unopposed as a result.

**What to do instead of resolving the unresolvable: bound the exposure.** That project could not settle
whether September's array fixes applied to a March build, so it checked which of its own code touches
the surface — **none of the five scripts in its shipped release reads a managed array**; the exposure
is entirely in the **recon probes**, where a data-model bug returns a **wrong answer rather than an
error** `[inferred-static 2026-09-04]`. That is a materially different conclusion, reached without
answering the original question.

**So record the exact REFramework revision beside every Lua result you write down**, the same way you
would record a game patch version — and especially beside any result that came from iterating an
engine collection. On this family, "it worked yesterday" is a statement about two programs, not one.
The general form is on the techniques page as
[dating a dependency](../techniques/README.md#dating-a-dependency-a-fix-newer-than-your-build-is-not-evidence-that-you-are-affected).

✅ **Closed 2026-09-04: the sibling project has now recorded its revision**, and the result is worth
knowing because it is not the same program on both of this account's machines. One machine runs the
same **fork build (2026-03-11)** as the project above; the other runs an **upstream nightly from
2026-08-20**. Results from the two machines are results about two different frameworks, and the
project's dossier now says so beside each. The exported plugin API version is the same on both, which
is exactly why the difference is easy to miss.

**Upstream continued to move on the same surface, 2026-09-04 → 09-05** `[reported 2026-09-05]`, read
from the commit list and the pull request directly. `master` gained three Lua data-model commits —
array element setting, general array handling, and string-versus-number ambiguity — of which the
array one is the substantive change: the managed-array creation length was widened to a signed 64-bit
type so a negative length can no longer wrap into a huge allocation, index validation was centralised
into one checked helper (integer, in range), and out-of-range indexing now returns nothing or raises
instead of behaving undefinedly. **On a March fork build, none of that is present**, and the shape of
the exposure is the one described above: wrong values rather than errors, in recon code. Worth
knowing concretely, because a project on this family has independently measured its build's managed
array layout (element count and data at fixed offsets) and derives those offsets live at hand-over
rather than assuming them — which is the right defence against exactly this drift.

### 🚨 A game patch can move a `via.render.Texture` field, and the crash has no framework in its stack

`[reported 2026-09-05]` — read from the merged pull request and the repository API firsthand.
[REFramework PR #1822](https://github.com/praydog/REFramework/pull/1822) by **porlock2**, merged
2026-09-05, is the clearest public example this family has produced of a hazard that applies to every
project here.

A March 2026 title update re-laid-out `via.render.Texture` to match a sibling title's layout: the
description field moved to a different base, and the graphics-API resource container moved by 0x18.
The framework's **static offset accessors** kept reading the old positions. The symptom was a crash at
the publisher logo on startup under VR multipass, **on game worker threads with no framework frame in
the call stack**, with or without upscaling enabled — which is precisely why it read for months as
something other than a framework problem. The fix is four lines: a per-title branch selecting the new
values, measured rather than estimated.

**What every project on this engine should take from it:**

- **Those texture accessors are what render-target and upscaler code leans on.** If you are building a
  native render target, a mirror, or a second view, you are on this exact surface.
- **The offsets are per-title *and* per-game-version.** "RE Engine support" is really "these titles,
  at these versions".
- **Date your framework build against the game's patches, not only against upstream.** A build
  predating a title's layout change carries the pre-change path by definition, and no release check
  will tell you. Both of this account's builds predate the change above, and neither project works on
  the affected title — but the general exposure is the same for any title that re-lays-out a struct.

General form, including why the empty call stack is misleading:
[the version that moves is usually the game's](../techniques/README.md#-the-version-that-moves-is-usually-the-games--and-a-moved-struct-field-crashes-with-your-framework-nowhere-in-the-stack).
Credit: **porlock2** and **praydog**.

### Custom animation and locomotion levers, cross-title

`[reported]` The motion system is engine-level rather than per-game, so these public techniques
should port across titles in the family:

- **Registering your own motion lists at runtime** — build the motion-list resource, hold it, attach
  it to the actor's motion component as a dynamic motion bank, then drive a layer to play the clip.
  The trap is the motion state machine: leave it running and it re-drives the same layer in the same
  frame, so it must be paused and disabled for the duration. Root motion has to be applied by hand,
  moving both the transform and the character controller. Described from godlock2000-eng's
  **ResidentEvil2_CustomAnimationFramework_NonRTX**, whose docs folder is a reference-quality
  write-up of the motion and motion-list formats.
- **Changing movement speed without foot-sliding** — scale the motion layer's playback speed *and*
  the movement driver's returned speed together, so animation and translation stay in step
  (Junh2x's **RE9-Movement-Speed-Mod**).
- **Fire origin is a shipped enum, not something you have to build.** RE Engine titles fire from the
  camera in flat play; REFramework's per-game VR code flips an existing bullet-origin enum value so
  shots start at the weapon's muzzle joint instead. The transferable part is the shape, not the
  enum: **look for a dormant variant of the engine's own enum before writing a mechanism to replace
  it** — the same instinct that found id Tech 6's dormant stereo modes.

### What did *not* work, twice, on the player's aim pose

`[disproved 2026-08-30]` Both RE2 projects tried to replace the braced weapon-ready body pose by
attacking the animation system — swapping motion lists, spoofing the weapon category, poisoning bank
resolution so it falls through to the unarmed set, and forcing the animation's target bank type.
Every one of those changed the *animation* (confirmed in live motion-layer dumps) and none of them
fixed the symptom, because the symptom was never an animation problem. What it actually was, and the
one-line fix, is in
[techniques → the HMD-anchored body float](../techniques/README.md#vr-body-height-the-hmd-anchored-float).
Recorded here so a third project on this engine does not walk it a third time.

### ⭐⭐ And what DID work, 2026-09-05: the support hand is placed by overriding a getter, not by calling a setter

`[verified-live 2026-09-05, n=1 launch per weapon, 2 weapons]` The third attempt on the same problem,
and the one that landed. It is recorded here because the levers named are engine-level, not
title-level, and because the four negatives around it are worth as much as the positive.

**Every setter on the engine's IK controller was a dead end**, in four distinct ways
`[disproved 2026-09-05]`: the arm-fit target setter accepts a value every frame and moves nothing —
the game rewrites the target from its own source before the solve; the ARM solver kind cannot be
enabled by either the direct-ABI route or the reflective invoke route, with the enabled flag reading
back zero on every frame after; the arm target setter throws an internal exception on every index;
and the two-arm and hand solver objects are **null** on both weapons, at bind pose and while holding.
What remains enabled is arm-fit configured as a wrist solver — and that solver is reachable, just not
through its own interface.

**The lever is a managed getter on the weapon side.** Each weapon carries an *aid joint* — an anchor
on the **weapon** skeleton, not on the player — and the wrist solver reads its world matrix through a
two-deep getter chain, called **once per frame each** at equal counts. Post-hooking either getter and
editing the returned translation moves the player's wrist by exactly that amount; editing both is
additive; switching off returns it to zero, including under the game's own aim state. The solver
**snaps**, so any smoothing is the mod's to add in the value it returns.

Two engine-level details that generalise across titles here:

- **The weapon-to-hand joint constraint on the implement is the *attach* joint (the right hand), not
  the aid joint.** A decompile of the constraint update shows it reading the attach field and never
  the aid field, which is what settled *anchor vs. follower* — the aid joint is an anchor.
  `[inferred-static 2026-09-05]`
- **A `Nullable<via.mat4>` return arrives through a hidden return-buffer pointer**: at return, the
  hook's return value is a pointer to that buffer, with the has-value byte at offset 0 and the matrix
  at +0x10. Dereference once and check the byte before touching the payload.

**🚨 The trap that costs launches:** the getter is called at a point in the frame where the joint is
in a **pre-update pose** — measured at 0.18–0.20 m and about 48° away from its final pose on one
weapon, 18° on another — and the solver carries the **offset** you introduce across into final space
rather than the absolute value. So an absolute target expressed in final space misses by exactly that
gap, while still responding convincingly to a relative test. The working form is *blend in final
space, then map back*, with the mapping recomputed live each frame from the un-hooked value and the
engine's own world-matrix accessor for the joint. Full method, and the general rule about establishing
which space and moment a hooked value lives in:
[own the getter the solver reads](../techniques/README.md#-when-every-setter-is-a-dead-end-own-the-getter-the-solver-reads).

Also confirmed natively on this family the same day: the input-system force call raises and drops the
full aim state within a frame, and the attack kind fires a real shot (ammunition decremented, shoot
clip on its own layer) — so aim and fire are both drivable from a plugin without touching the
animation system. `[verified-live 2026-09-05, n=1]`

### Scoped optics are a fullscreen FOV zoom plus a GUI mask — there is nothing to reuse

`[verified-live 2026-08-22, RE Village, n=1]` Aiming down a sniper scope narrows the **primary
camera's** FOV from about 63° to **24.37°** and draws a mask-and-reticle GUI element
(`via.Transform` + `via.gui.GUI` + the game's scope component) over the whole frame. There is no
second camera, no offscreen scope render and no render texture — so a VR scope on this engine has to
create the magnified image from scratch, and the flat implementation contributes nothing but the
bore-sight reference. REFramework's own VR code already computes the true aim impact point with an
async physics raycast (`via.physics.System.castRayAsync`), which is the natural thing to sight
against. The equipped weapon is **its own GameObject**, not a component of the player, so the lens
quad's mount joint is found on the weapon. Engine-agnostic form:
[a flat game's "scope" is a fullscreen FOV zoom](../techniques/README.md#a-flat-games-scope-is-a-fullscreen-fov-zoom-and-vr-cannot-use-it).

### Finding anything: three parallel hierarchies, and same-frame ordering

Working blind through reflection, "where does X live" has **three structurally different answers**,
each a different call, and absence from one says nothing about the others: a **named joint** on the
skeleton (`get_Joints`), a **child GameObject** in the transform hierarchy (`get_ChildCount` /
`get_Child`), or a **component** on the object you are already holding (`get_Components`). Gameplay
objects carry 20–100 components, and the real driver is usually a generically-named manager rather
than the class with the feature's name in it. **"Zero children" is not evidence that nothing is
attached** — native systems routinely parent visual props by joint or by manager, which never appears
as a transform child.

Two field traps worth knowing before a batch of "no effect" results is believed: a type-mismatched
write **fails silently** inside a `pcall` guard, so filter by field type before concluding a field is
inert; and a per-frame IK or correction target may be **legitimately `nil`** outside the exact pose
context it serves, so re-test under the state the effect needs rather than under "player exists".

**On timing:** `re.on_pre_application_entry` / `re.on_application_entry` hook named engine frame
phases, and two callbacks that both fire "before rendering" can still fire in the wrong order
relative to each other. Sample the same value at an early and a late hook in one frame and compare —
the general form is in
[prove the value you are debugging is the one the feature reads](../techniques/README.md#prove-the-value-you-are-debugging-is-the-one-the-feature-reads).

### 🚨 2026-09-05/06: `via.render.Mirror` reflects the VIEWING camera — steering the plane cannot make it a scope

> ⚠️ **Read the next section with this one.** Its measurements stand; its *explanation* was corrected
> on 2026-09-07 — the head-following is REFramework overwriting the mirror's projection, not the
> engine's mirror following the viewing camera.

`[verified-live 2026-09-05, n=3 headset launches]` This qualifies the mirror section above. The
measurements below are the most useful set this account has taken on that component; the reading
placed on them at the time did not survive two days, which the next section records.

A mirror rigged to a weapon and steered by rotating its plane behaves correctly in flat play and **not** in
VR, for a structural reason: the reflected view direction belongs to the **viewing camera**, not to the
plane. In flat aim-down-sights the viewing camera sits on the weapon's bore, so a scope built this way looks
right and every flat test agrees with it. Put on a headset and the viewing camera becomes the head, so the
picture in the glass turns with the head no matter what the plane does.

The measurements, with steering off: rotating the pane 40° about its own normal changed nothing in the glass;
rotating 20° about the bore **rolled** the image and moved its direction not at all; a 60° steering rotation
changed nothing `[verified-live 2026-09-05, n=1 each, headset]`. All three are exactly what a true planar
reflection of a mirror rigid to the weapon predicts.

- **Consequence:** pane steering is `[disproved 2026-09-05]` as a VR lever for decoupling the picture from
  the head. The plane's remaining job is roll.
- **What is left is the crop.** For a given head pose, the scope's content is a *region* of the head's
  reflected render — so the lever is which region you sample, not where the plane points. That has its own
  usage limit, now measured: **the mirror can only show what the (reflected) head camera sees**, so the
  weapon has to be inside the head's view at all.
- **⚠️ Honest status:** *"the pane sets only roll"* is `[hypothesis]`, not a disproof of the reflection
  mechanism — the null results above are also what a correct reflection produces, and one model's zero
  change is explained by its rotation axis being the pane normal. A bisector-plane steering (normal along
  the eye's offset from the bore line, plane through the midpoint, which puts the reflected camera *on* the
  bore line) is **not** ruled out.

Generalised out of [`re-village-scope-vr`](https://github.com/TefMeister/re-village-scope-vr) §8–§9g.

### ⚠️ 2026-09-07, same day: the section above describes a SYMPTOM whose cause is the framework, not the engine

`[verified-live 2026-09-07, n=1 source read]` This supersedes the *reading* of the section
immediately above — not its measurements, which stand exactly as recorded.

That section reports that a mirror rigged to a weapon shows a picture that turns with the head in VR,
and reads it as *"the reflected view direction belongs to the viewing camera"*. The measurements are
right and the reading is wrong at the layer it blames. What praydog's own source shows:

- **Natively, the Mirror renders with its OWN camera and projection.** `via.render.layer.Scene`
  carries a `via.Camera*` immediately followed by a `via.render.Mirror*`, and REFramework's own
  helper treats a mirror-bearing layer as *not* the main view by construction:
  `is_fully_rendered() { return is_enabled() && get_mirror() == nullptr && has_main_camera(); }`
  (`shared/sdk/Renderer.hpp`). praydog, on issue #698 (2023-03-27): *"The way scopes work is they
  create a separate scene, yes."*
- **🎯 But REFramework forces the HMD eye projection onto every camera.** In `src/mods/VR.cpp`, the
  primary-camera guard inside `VR::on_camera_get_projection_matrix` is **commented out**, while the
  equivalent guard in `on_camera_get_view_matrix` is **live**. The mirror render therefore gets the
  current eye's asymmetric, off-centre HMD **projection** on top of the mirror camera's own, non-eye
  **view matrix** — and a projection that changes with head pose over a view matrix that does not is
  precisely *"the picture inside is moving where I look and tilt."*

**What this changes for the project.** The `[disproved]` on pane steering as a VR lever stands — it
was never going to cancel a projection override — but the *reason* moves from "the engine's mirror
follows the head" to "our injector overwrites the mirror's projection", and that has a different and
much better fix: **exempt the mirror's camera from the override.** praydog did exactly that for RE4's
scope in 2023 (commit `20a3ec54`, *"VR (RE4): Fix scope not being zoomed in"*), matching the camera's
GameObject name against a `ScopeCamera` prefix and returning early. ⚠️ **That block is not in current
master** — a 2026-04-25 refactor replaced the per-game `#ifdef`s with runtime game-identity checks and
it did not survive — so it is a design to re-implement, not a switch to find. RE8 uses a Mirror where
RE4 used a named camera, so the *match condition* differs; the remedy does not.

**Also worth reading before spending a headset launch:** a fork's multi-pass rendering mode may
already exempt mirror-bearing layers by filtering them out of the set it duplicates, which restores
their own projection as a side effect. Whether that applies is a property of **branch and setting**,
so record both beside every observation — this project's two machines run two different framework
builds, and results from them are results about two frameworks.

The engine-agnostic form, with the habits that found it:
[techniques → the framework you inject through applies its transform to every camera](../techniques/README.md#-the-framework-you-inject-through-applies-its-transform-to-every-camera--including-the-one-your-feature-depends-on).

Credit **praydog** (REFramework — the source, the 2023 fix and the issue comment). Verified firsthand
via the GitHub API on 2026-09-07; no code taken. Route first identified by this account's `/gr` lane.

### ⭐ 2026-09-06: an `.rtex` is a 64-byte descriptor — you can author render targets the game never shipped

`[verified-live 2026-09-06, n=1 launch]` · `[verified-numerically 2026-09-06, n=2 files]`

The engine-owned-render-target trick (borrow a target the engine already registers, because a target you
create yourself has no pipeline backing) has no resolution ceiling after all.

- **The file is a header, not a texture.** An `.rtex.5` is **64 bytes**: `RTEX`, version 5, a 4, the DXGI
  format, width, height, then `1, 0, 0, 1, 0, 0, 0, 1.0f, 1.0f, 0` `[measured 2026-09-06, n=6 files]`. The
  engine makes the GPU allocation from those numbers at load.
- **A descriptor written from scratch is honoured.** A 2560×1448 `.rtex` authored by hand and dropped in as
  a loose file produced `mirror RT: using movie/rtex/movie_2560_1440.rtex (2560x1448)`, a latch, and then
  the pipeline's own raw-HDR upgrade at the new size. So **REFramework's LooseFileLoader serves a path the
  pak does not contain** — it is a loader, not only an override.
- **Validate the writer by round-trip.** The author tool reproduces the shipped 1920 and 1280 files **byte
  for byte** before any novel size was attempted. See
  [techniques → when the shipped inventory has nothing big enough](../techniques/README.md#when-the-shipped-inventory-has-nothing-big-enough-the-limit-is-on-borrowing--not-on-having).
- **Shipped heights are name + 8.** `movie_1920_1080` is really 1920×**1088** and `movie_1280_720` is
  1280×**728** — the "padded" sizes a latch observes are in the file, not runtime rounding. `movie_1144_1048`
  is really 1144×808.
- **Format signature of the movie targets:** every one is DXGI format **29** (`R8G8B8A8_UNORM_SRGB`);
  `mirror_env.rtex` is format **26** (`R11G11B10_FLOAT`) at 1024×1024.

Credit **Ekey** (REE.PAK.Tool, whose published format description made the descriptor readable) and
**praydog** (REFramework).

### Two reflection-API facts about resources on current builds

- **`sdk.find_type_definition("via.render.RenderTargetTextureResource")` returns nil while
  `sdk.create_resource` resolves the identical string** and hands back a working object
  `[verified-live 2026-09-05, n=1]`. Resource types are not managed TDB types on that build — take the type
  from the returned object, never from the failed lookup.
- **`getMaterialTexture` returns a fresh `via.render.TextureResourceHolder` wrapper on every call**, with no
  accessor for the underlying resource among seven names tried `[verified-live 2026-09-05, n=2]`. Wrapper
  pointers are therefore useless as identities, and a guard built on comparing them cannot work. The general
  lesson — that a list of absent guessed names describes the guess and not the object — is in
  [techniques](../techniques/README.md#-all-seven-candidate-accessors-are-absent-describes-your-guess-not-the-object).
- **A material float can be un-writable through `setMaterialFloat` with no error.** One lens parameter read
  back its original value under a single write, under a three-value ladder, and under a **frame-rate hold
  sustained for ~1.5 s**, on two materials across three launches `[verified-live 2026-09-05, n=3 launches]`.
  The hold is what rules out a per-frame writer; what remains is that the write never lands. Do not open a
  hunt for a writer on this API before running that ladder — see
  [techniques → a read-back that returns the same number under every write](../techniques/README.md#a-read-back-that-returns-the-same-number-under-every-write-is-three-hypotheses-not-one).
- **Player movement speed is TWO levers, not one — plan for both.** The obvious lever is the motion
  layer's playback rate (`via.motion` `TreeLayer.set_Speed`, with a `PlaySpeed` property on the
  component above every layer). `visceral-re2-vr` recorded that, because RE Engine locomotion is
  root-motion driven, a playback-rate clamp therefore scales travel, leg cycle and footstep events
  together "by construction". **Two independent public implementations decline that assumption**: both
  pair the layer write with a **return-value hook on the movement driver's own speed getter**
  (`app.MovementDriver.getMoveSpeed` in Requiem; the `app.ropeway.*` equivalent in RE2 is not named by
  any public source found so far), applying the same factor to both, with separate walk and run
  factors `[reported 2026-09-09, from source, n=2 independent implementations]`. If clamping the layer
  rate alone moved the character, neither author would have written the second half. **Treat "the
  animation rate drags travel with it" as `[hypothesis]` on this engine until measured**, and expect a
  speed feature to need both halves kept in sync. ⚠️ Evidence about the implementers, not a
  measurement of the engine. Credit **Junh2x** and **Namsku**; general form:
  [read a public mod for how many levers it writes](../techniques/README.md#read-a-public-mod-for-how-many-levers-it-writes-not-just-which-one).

### Bullet spread is a scattered rotation the bullet is BUILT with (RE Village, 2026-09-21)

From our `re-village-scope-vr` (dossier §9bd–§9bl) `[verified-live 2026-09-20/21]`. In RE Village the gun
core fires in this order: use a round → create the bullet from a ray → build the bullet from a position
and a rotation → set up the spread from two rotations. The ray is always the exact muzzle axis. The game
turns it into a rotation and scatters it **before** the bullet is built; the later spread step is handed
the scattered and the clean rotation, but by then the bullet exists, so every change made there measured
perfectly and did nothing. The cancel that works replaces the rotation argument **at the build step**
with the clean shortest-arc rotation from +Z onto the ray (five hip shots with 5–12° of scatter each flew
within 0.04°). Measured sniper scatter: 0.005° aimed, 8.4° average and 14.9° worst from the hip.

Traps on the way `[verified-live 2026-09-20]`: a value-type argument **cannot be written from a
REFramework Lua hook** by either route (reassigning the argument, or writing through a value-type copy);
reading works. In the native plugin API's pre-hook, argument type entries are **handles, not pointers**,
and the argument count does not equal the declared parameters plus two — validate the data instead (a
rotation must be a unit quaternion). ⚠️ Likely shared across the family's gun cores, **unchecked outside
RE8**. The method is in `techniques/` → "Find the step that BUILDS the thing".

### A read-only Lua hook on the scope's own update broke the scope (2026-09-21)

See `techniques/` → "A read-only hook on the hot path of the feature you ship is not read-only". RE
Engine specifics: the hooked method was the gun core's per-frame scope update, under REFramework's VR
double submit `[verified-live 2026-09-21, n=1]`.

### RE4 remake's scope is a camera the game already renders; Village has none (2026-09-20)

Our `re-village-scope-vr` §9ba `[inferred-static]`: RE Engine keeps its type names in the executable, so
whether a game ships a separate scope camera can be answered by searching the exe's strings, with nothing
running. RE4 remake has one; Village does not, which is why Village needs its own mirror/crop route.

### A cloned camera: what it misses, and where its finished picture is (RE Village, 2026-09-26/27)

From our `re-village-scope-vr` (dossier §9cx–§9db, `modding-notes/2026-09-27-the-golden-glass-is-beaten.md`),
building a scope from a cloned `via.Camera` + `via.render.RenderOutput`:

- **A clone pointed at an authored render target gets the scene before grading, clamped at 1.0.** Exposure,
  tone-mapping, bloom and auto-exposure changes on the clone did nothing outdoors `[verified-live 2026-09-26, n=1
  each]`. The graded picture is the output of the clone layer's **PrepareOutput** stage; flat, that texture is
  shared with the main view and must be copied mid-frame — see `techniques/` → "A shared intermediate target
  holds the LAST view at Present". Under the VR framework the same output was the desktop path, and the VR build
  renders the clone into an authored **float** target instead `[reported 2026-09-26, the wearer]`.
- **Film grain on a second view stops short.** A speckled band over the bottom quarter of the clone's picture was
  `via.render.RetroFilm`; leaving that component out of the clone removed it `[verified-live 2026-09-26, n=1 each]`.
  Why only a quarter: probably a pass sized from the view, which REFramework's upscaler spoofs to the render size
  `[hypothesis]`.
- **REFramework's temporal upscaler ignores the clone.** It only processes scene layers whose camera GameObject
  name starts with `MainCamera` `[inferred-static 2026-09-26]`, so a differently-named clone is neither upscaled
  nor a second DLSS view.
- **Golden highlights.** Outdoors the clone's bloom plus the hard ceiling turned warm-lit snow yellow (red and
  green clip before blue). Bloom off and the clone three brightness steps darker than the main view fixed it —
  once our own sync loop stopped copying those two settings back every tenth frame `[reported 2026-09-27]`.
- **Hiding the barrel:** put the clone's near plane just past the muzzle joint (distance along the view axis
  + 5 cm, clamped), re-read every frame `[verified-live 2026-09-26, n=1]`; the trade is that very close walls get
  cut.
- Framework split, from the `/gr` read of REFramework's source: its VR mod writes **FOV and aspect only on the
  primary camera** but hands the per-eye projection to **every** camera (see "the framework applies its transform
  to every camera" in `techniques/`) `[inferred-static 2026-09-29]`, so a clone whose FOV drifts is being driven
  by something else unless it has become the primary camera
  ([`external-research/topics/2026-09-29-reframework-writes-fov-only-on-the-primary-camera.md`](https://github.com/TefMeister/re-village-scope-vr/blob/main/external-research/topics/2026-09-29-reframework-writes-fov-only-on-the-primary-camera.md)).

### Animation and flow findings from RE2 (2026-09-27)

From our `visceral-re2-vr` (`modding-notes/2026-09-27-*.md`):

- **Shot kicks are additive layers.** The handgun shot motions carry all-zero weapon offsets where full poses carry
  a fixed one `[inferred-static 2026-09-27]`, and splicing lowered-arm poses under them threw the gun sideways on
  every shot while the vanilla raised-arm aim did not `[reported 2026-09-27, one run per build]`. Reading: an
  additive layer authored over one base pose misbehaves on another `[hypothesis]`. Swapping only the arm and
  weapon bone tracks inside a motion (grafting) is the next test; bone names in motion files can be recovered by
  hashing guesses (murmur3 of the UTF-16 name).
- **A skipped engine request may still owe its callback.** Suppressing a title-camera change the menu flow waits
  on left the menu without text; calling the flow's callback inside the hook was too early, and calling it **one
  frame later** worked `[verified-live 2026-09-27, n=1 per round]`. Worth trying first whenever you swallow a
  request that the caller awaits.
- **REFramework's two-hand grip aims along the ANIMATED left-hand socket** (shared by its RE2, RE3, RE7 and Village
  code), so a trigger pull or a shot kick that moves the animated hand re-aims the gun. Freezing the socket while
  gripping fixed it in Village (rifle, 4.8° → ~1.5°) and RE2 (pistol swing gone, worn 2026-10-02); freeze it in a
  settled pose and reset it per weapon. Full write-up:
  [techniques](../techniques/README.md#a-two-hand-grip-that-aims-along-an-animated-socket-turns-every-animation-change-into-a-gun-jerk).

### Single Frame Multipass is the rendering choice to pair with DLSS (2026-10-15)

From our [`visceral-re2-vr`](https://github.com/TefMeister/visceral-re2-vr) home-PC session and RE7 testing. REFramework's VR tab offers three
rendering techniques (config key `VR_RenderingTechnique_V2`): `0` Alternating/AFR, `1` Two Frame Sequential, `2`
**Single Frame Multipass**, which draws both eyes in one game frame. Andyalpa's advice for his RE7 VR RELOADED is to
use single pass "for better performance and DLSS".

- **RE7** (RE7 VR RELOADED v1.0.3) with Single Frame Multipass and `TemporalUpscaler_Enabled=true` (DLSS, quality 1):
  the wearer: "that single frame multipass works really well!" `[verified-live 2026-10-15, n=1]`, about speed and DLSS.
  **Corrected 2026-10-29:** the picture was not fine: each eye showed different lighting ("re7 didn't look fine")
  `[reported 2026-10-29]`. See the next section.
- **RE2** (Visceral) has run the same two settings since before that; the wearer on 2026-10-09: "there DLSS makes a massive
  difference" `[reported 2026-10-09]`.
- **Village** runs DLSS off by choice (scope sharpness), so the pairing is untested there.
- Why it should matter `[hypothesis]`: a temporal upscaler keeps a history per frame; with the eyes on alternate
  frames that history mixes two viewpoints.
- **Setting it before the first launch works:** a `<game>_fw_config.txt` holding only those keys is merged by
  REFramework on start, and the game fills in the rest (done for RE7, 2026-10-15).

### The cost of Single Frame Multipass: the two eyes can differ (2026-10-29 to 11-01)

On the `pd-upscaler` builds (the branch with the clone camera that Single Frame Multipass uses), a family of
one-eye faults is reported, on our PCs and in public:

- **Lighting differs per eye**: RE7 and RE2 on the home PC under Single Frame Multipass `[reported 2026-10-28]`;
  every RE game there moved to Two Frame Sequential (`VR_RenderingTechnique_V2=1`) on 2026-10-28.
- **UI background opacity differs per eye** in RE3 under Single Frame Multipass; AFR and Two Frame Sequential cure it
  (praydog/REFramework #1506) `[reported]`.
- **Shadows in one eye only** (RE3, RE2): NOT cured by changing the technique, cured by the stable non-upscaler build
  (#1339, papoulou; turning contact shadows off reduces it) `[reported]`.
- **Foliage missing in the right eye** in RE4, plain REFramework, in the forest after the opening window jump
  (#1143, oneup03, open since 2024-10-31); the VRto3D wiki lists it for the pd-upscaler build only `[reported]`. Seen
  in RE4 with Talemann's RE4 VR on the home PC, with DLSS on and off `[reported 2026-10-31]`.

Two mechanisms are on the table, and they predict different tests `[hypothesis]`:

1. **Once-per-frame work reused by the second eye**: auto exposure, temporal history, fog, ambient occlusion, a shadow
   or culling pass computed from one eye inside the one game frame. Predicts: switching that one effect off evens
   the eyes.
2. **One shared eye switch**: in the branch's source (`pd-upscaler` 8c209b1), both cameras' view and projection come
   from one counter set when each eye's scene layer starts its update; a camera read anywhere else gets the eye set
   last `[inferred-static 2026-11-01]` (from `visceral-re4-vr`). Predicts: faults only under Single Frame Multipass,
   gone under Two Frame Sequential.

#1339 surviving every technique says at least part of the family is neither. The cheapest separating look is the
same spot under Two Frame Sequential.

### A joint's Euler angles are in the order YXZ (RE Village, 2026-11-05)

`via.Joint.get_LocalEulerAngle` / `set_LocalEulerAngle` use **YXZ**: the joint's turn is qY(y) * qX(x) * qZ(z), so the
Z turn is applied first `[measured 2026-11-05, 12,000 samples on 30 finger joints, 0.0000 deg error, n=1 game]`. Any
tool that writes hand or finger poses as angles (Hand Poser, Animation & Timing) must convert with that order; a
quaternion converted with the usual XYZ gives a pose that is close and wrong. `via.Joint` is shared engine code, so
the same order is expected on RE2, RE3 and RE4 `[hypothesis]`. Source: [`visceral-re8-vr`](https://github.com/TefMeister/visceral-re8-vr)
dossier §7.

### A menu that hides the world hides scene FOLDERS, not objects (RE2, 2026-11-05)

RE2's get-item screen switches whole `via.Folder`s off (`set_DrawSelf(false)`: `Environments` and about fifteen
more), so every object inside reads `get_Draw` false while its own `DrawSelf` stays true, and writing the objects does
nothing; `set_DrawSelf(true)` on the folder brings the world back, and the game restores its own state when the screen
closes `[measured 2026-11-05, n=2]`. The folder tree starts at `via.Scene.get_FirstFolder` and chains by `get_Child` /
`get_Next`, or `findFolder(name)`. In VR, where a menu should float in the world rather than blank it, this is the
first place to look on any RE Engine game whose menu empties the scene `[inferred-static]`. Source:
[`visceral-re2-vr`](https://github.com/TefMeister/visceral-re2-vr) dossier, "The get-item screen hides the world by
scene folder".

### ⚠️ Do not hook a method with an `out` / `ref` float argument on pd-upscaler builds (noted 2026-11-01)

REFramework's HookManager treated an `out`/`ref System.Single` argument as a float in an XMM register, while it is a
pointer in an integer register, so the hooked method was handed a bad pointer and memory was corrupted (#1853)
`[reported]`. Fixed on master on 2026-11-01 (`bda3f6d`, and `1813bf3` for by-value doubles; nightly 01435 and
later). The `pd-upscaler` branch has had no commits since 2026-10-10, so the RE2, Village and RE4 VR builds we use
do not have the fix `[measured 2026-11-01]`. Hook a neighbouring method, or read the value after the call.

**Update 2026-11-07** `[reported, from the PR text]`: the 11-01 fix was partial. PR #1885 (wdre9, merged 2026-11-04,
nightly 01438) also saves and restores the first float argument's register, so a pre-hook that CHANGES that argument
is honoured; it also catches exceptions thrown in pre/post callbacks before they reach the game, stops a failed hook
from leaving a half-made entry, and puts hook adding and removing behind a lock. #1887 (2026-11-03) skips inline hooks
on ARM64EC code (Windows on ARM only). `pd-upscaler` is still unchanged since 2026-10-11 and has none of it
`[measured 2026-11-07, GitHub API]`. Source: <https://github.com/praydog/REFramework/pull/1885>.

### One REFramework download for every game (noted 2026-10-23)

The nightly builds now ship one `REFramework.zip` that detects the game at run time, plus `VR.zip` and
`csharp-api.zip`; the per-game zips (`RE2.zip`, `RE8.zip`, ...) are gone, and the old non-ray-tracing builds of RE2,
RE3 and RE7 are not supported by it `[reported 2026-10-23, from the nightly release page; the single zip is listed
since at least nightly-01421, 2026-09-10]`. <https://github.com/praydog/REFramework-nightly/releases>

### A crash at a normal quit can be the framework's (master, 2026-11-16)

REFramework master `55d377c` (2026-11-16) fixed an access violation on a normal menu quit in its integrity-check bypass
(issue #1895, Dragon's Dogma 2 on nightly 01439, the stock framework with no scripts or plugins); nightly 01441
(2026-11-17) carries it, with a kananlib update for a start-up deadlock when freezing threads `[reported 2026-11-21,
commit list and issue]`. So on a nightly older than 01441, an exit crash with nothing of yours loaded may be the
framework's own; retest on 01441 or later before chasing it in a mod. See also "At process exit, do not tear your
framework down" in [techniques](../techniques/README.md). <https://github.com/praydog/REFramework/issues/1895>

**What that deadlock is** (added 2026-11-25): REFramework freezes every other thread while it installs a hook
(kananlib's thread suspender). kananlib `114de171` (cursey, 2026-11-17) added the process heap lock to the locks a
frozen thread must not hold: a thread frozen inside the heap while owning its lock hangs the next allocation, and
the suspender, its logging and every hook set-up allocate. Its own words: an intermittent start-up hang "in a game
that was loading, i.e. allocating hard, while the world was frozen" `[reported 2026-11-25, the commit]`. What it
looks like: the game stops with almost no CPU in use, and it comes and goes. Any REFramework older than nightly
01441 has it, the `pd-upscaler` build our RE2 and Village mods run (`76298bd`, 2026-03-11) included `[measured
2026-11-25, their logs]`; a Village freeze of that night is being tested against it (`visceral-re8-vr`). The same
hazard applies to any tool that freezes threads to patch, so the general line is in
[techniques](../techniques/README.md). <https://github.com/cursey/kananlib/commit/114de171>

### Frame warping (AFW) exists for RE Engine, as per-game builds of a forked framework (noted 2026-11-21)

PureDark's REFramework fork carries his Alternate Frame Warping for RE9, Pragmata and (on branches) the RE4 remake;
nothing for Village or the RE2 / RE3 remakes was found `[reported 2026-11-21]`. It replaces the framework rather than
adding to it, needs DLSS or DLAA on, and puts debug keys on the numpad. Details, and the volumetrics fix its RE4 branch
names: [runtime layers → AFW](../runtime-layers/README.md#frame-warping-as-a-plug-in-puredarks-afw). From our
[`visceral-re8-vr`](https://github.com/TefMeister/visceral-re8-vr) research.

### Ask the running game: RE Engine MCP (2026-10-23)

praydog's [RE Engine MCP](https://github.com/praydog/re-engine-mcp) is a REFramework.NET (C#) plugin plus an MCP
server that reads the engine's own type database while the game runs: types, fields, methods, singletons and live
calls `[reported 2026-10-23, from its README; not yet run against our games]`. It needs a recent nightly REFramework
with its C# support. ⚠️ **If the log says `REFramework.NET has an exception in reframework_plugin_required_version,
skipping...`**, suspect the .NET runtime before the build (added 2026-11-11): that function only writes three version
numbers, but in a mixed managed/native DLL the first call in is where the .NET runtime starts, so the line reads as
"the runtime could not start" `[inferred-static 2026-11-11, from REFramework's source]`; REFramework issue #1739
(several games, ordinary nightlies) was cured for one user by installing the **.NET 10.0 Desktop Runtime**
`[reported 2026-08-02]`. Check that both `Microsoft.NETCore.App 10.x` and `Microsoft.WindowsDesktop.App 10.x` are
listed, then the files beside the DLL. <https://github.com/praydog/REFramework/issues/1739>; via
[`visceral-re8-vr`](https://github.com/TefMeister/visceral-re8-vr) `external-research/topics/2026-11-11-the-dotnet-connector-error-is-a-runtime-start-failure-not-the-build.md`. For this family it turns "which field holds X" from a static hunt into a question. More, and the
Unreal twin (UEVR-MCP), in [techniques](../techniques/README.md) → "Ask the running engine itself".

### A crash inside the engine's own effect request: the scratch-page nesting counter (2026-10-23)

From [`visceral-re2-vr`](https://github.com/TefMeister/visceral-re2-vr) (RE2, 2026-10-17, live debugger). Calling the
effect request from our own code crashed inside the engine; the game's own calls never did. The engine's per-thread
context hands out short-lived arrays from a bump-allocated **scratch page**, and a nesting counter decides when that
page is rewound: an allocation made *inside* the request brought the counter back to zero, the page was rewound and
zeroed, and the request's own temporary array was overwritten `[verified-live 2026-10-17, n=2 + a hardware
write-watch]`. The game's own call runs with the counter already at 1; ours ran at 0. Holding the counter one higher
for the length of our call cured it. The layout read on RE2 (counter at context `+0x78`, current page at `+0x60`)
is RE2's; whether other RE Engine titles share it is `[hypothesis]`. **The transferable rule:** when an engine
function crashes only when *you* call it, compare the thread's engine-side state at entry between its own call and
yours before suspecting the arguments.

### The standing origin is retaken from the head at VR start and on every recenter (2026-10-26)

Read in praydog's REFramework source by our `/gr` lane for [`visceral-re8-vr`](https://github.com/TefMeister/visceral-re8-vr)
`[inferred-static 2026-10-26]`. The VR runtime starts with its "reset origin" flag already set, so on the first frame
with valid poses the **standing origin becomes the headset's position, all three axes**; nothing is saved or read back
from the config. On OpenXR the same reset runs whenever the runtime reports a reference-space change, which is what a
recenter sends. The menu's "Set Standing Height" takes only the height; "Recenter View" only the facing.

**Why it matters for every REFramework VR game** (RE2, RE3, RE7, Village and the later titles): a body, arms or a gun
placed relative to the player's height comes out different on each launch, depending on whether the wearer sat or
stood when VR came up, and can jump mid-session after a recenter. **The stop-gap is to pin the height**: save a
calibrated y and write it back after the first valid poses and after any change, keeping x and z, through the Lua API
(`vrmod:get_standing_origin` / `set_standing_origin`, documented in the community REFramework book). The C plugin API
has no origin call, so a native plugin goes through the Lua bridge `[inferred-static 2026-10-26]`. Cheap check: log
the origin's y at start and every few seconds; two launches in two poses should give two numbers, a recenter a jump.
Full write-up: `visceral-re8-vr/external-research/topics/2026-10-26-the-standing-origin-is-taken-from-the-head-at-vr-start-and-on-every-recenter.md`.

### REFramework's own menu is drawn after the eyes are copied, on OpenXR (RE2, 2026-10-24)

From [`visceral-re2-vr`](https://github.com/TefMeister/visceral-re2-vr) (dossier, menu-text squish) `[inferred-static
2026-10-24]`: on OpenXR the eye images are copied out in the present callback **before** the REFramework menu is
drawn, so the menu never reaches the headset; it is drawn 1:1 at the window's client size into the corner of the
eye-sized back buffer (2688x2880 measured), and the desktop window then shows that buffer shrunk to 16:9, which
flattens the text. Setting the menu library's framebuffer scale to back buffer ÷ client while the headset is on undid
it, with no change to the mouse `[compile-verified 2026-10-24]`. Any plugin that draws its own window through
REFramework's overlay on OpenXR meets the same two facts: the overlay is desktop-only, and its pixels are not the
window's pixels.

### REFramework's arm solve runs several times a frame, and one of them is far off (RE Village, 2026-11-10)

From [`visceral-re8-vr`](https://github.com/TefMeister/visceral-re8-vr) `modding-notes/2026-11-10-the-free-left-hand-was-drawn-from-an-old-reading.md`.
A probe on every arm solve of a frame found the hand target praydog's VR code writes is right on solves 1, 3 and later
(0 mm still, a few mm swung), but **solve 2 is 18–73 cm off, every frame, for both hands** `[measured 2026-11-10,
simulator, n=2 runs]`. Our own code read that far-off solve as "the game docked the hand" and put the free hand back
on a frame-start snapshot, which it then held over the later, correct solve: the drawn hand lagged by an amount that
changed every frame, which is exactly the stepped "jitter" a wearer reports (the left hand wandered 7.6 cm, the right
0.6 cm) `[inferred-static, from the code path plus the numbers]`. Trusting REFramework's own dock flag instead gave 0
put-backs in ~300 frames `[verified-live 2026-11-10, simulator, n=2; not worn yet]`. **The rule for any code that
corrects a hand after REFramework's IK:** judge only the last solve of the frame, or the framework's own flags, never
an intermediate one. What solve 2 is remains open `[hypothesis: the game's own IK pass or a solve before the camera is
set]`.

### Joint writes and joint hooks at the wrong moment freeze other things on screen (2026-11-28 sweep)

From [`visceral-re8-vr`](https://github.com/TefMeister/visceral-re8-vr) `engine-research/ENGINE-DOSSIER.md` §9 (2026-11-25).
Two ways a plugin's skeleton work stopped the engine drawing OTHER objects anew while their animation kept running (a
character standing frozen, moving platforms and held guns in the wrong place):

- **Writing any `via.Joint` at BeginRendering** froze them; the same writes at PrepareRendering alone were fine
  `[measured 2026-11-25, Village, flat, n=2 + 2 controls]`.
- **A REFramework hook on any `via.Joint` setter** (`set_LocalRotation`, `set_Rotation`, `set_LocalPosition`,
  `set_Position`, `set_LocalScale`) froze them too, with nothing else of the plugin running `[measured 2026-11-25, Village,
  a repeatable test: FAIL 315/115 frames changed with the hooks, PASS 3143/3453 without]`.

**The rule for any RE Engine title:** write joints at PrepareRendering (they still show in both eyes and carry attached
objects with them `[verified-live 2026-11-26, Village, headset]`), and never hook the joint setters. Not yet checked on
RE2, RE3 or RE4; a frozen NPC there after a joint change is the first thing to suspect.

Also from the same section: **a hand-built mesh must name the same materials, in the same order, as its `.mdf2`**, or
the engine takes none and draws its dark checker pattern; and a material's first load takes seconds, so load every
material a script may swap to once play has started `[verified-live 2026-11-25, Village, n=1 each]`.

### REFramework callbacks now run inside the engine's managed frame (nightly 01470, 2026-12-11)

From `visceral-re8-vr`'s research lane `[reported 2026-12-12]`. The game's script runtime frees short-lived objects in
batches at the end of a "managed frame"; REFramework's callbacks (Lua `re.on_frame`, plugin application-entry
callbacks, GUI drawing, `on_message`, a plugin's own threads) ran outside one, so heavy per-frame calls into the game
could free an object while the same thread still allocated from its page: a use-after-free crash in the engine's own
clean-up. Issue #1910 (RE4), fixed by PR #1912 (merged 2026-12-11, nightly 01470) for every supported game; plugin
API 1.17 adds `begin_managed_frame` / `end_managed_frame` for a plugin's own thread. Any mod that calls into the game
every frame from a callback, or from its own thread (a pipe or socket bridge), wants 01470 or later; test a nightly
swap on a copy first (a third-party Village helper reported a recent nightly broke its DLL + Lua bridge).
<https://github.com/praydog/REFramework/pull/1912>

### Hands against the world: sweep a ball or a capsule, not a ray (2026-12-12)

From `visceral-re8-vr`'s research lane. `via.physics.System` offers `castSphere`, `castCapsule` and `closestSphere`
besides `castRay` (godlock2000-eng's public notes on RE2's type database) `[reported 2026-12-12]`. A ray has no
thickness: a hand slips past edges and stops early on rough surfaces (Tefa on our ray wall: "very finicky"). Sweeping a
hand-sized ball from last frame's hand to this frame's gives a stop point that already allows for the hand's size; a
capsule fits a forearm; `closestSphere` pushes a hand back out after a teleport. Check each game's own type database
for the same names before relying on them.

### REFramework handed OpenXR a layer description that had already expired; fixed in nightly 01476 (2026-12-23 sweep)

From `visceral-re8-vr`'s research lane. The projection layer was declared inside the "should render" block, its address put in the list, and the
list read by `xrEndFrame` after the block had ended. Fixed by armax9's PR #1898 (merged 2026-12-19, nightly **01476**). Every older nightly has it,
and so does `pd-upscaler`, old and new `[measured 2026-12-23, read in the source at 22c713ce, 76298bd and today's branch]`. No in-game symptom has been
tied to it. Any DLSS build made from `pd-upscaler` should carry the one-line move. It is a trap for any hand-written OpenXR layer: **everything
`xrEndFrame` is pointed at must live until the call returns.** <https://github.com/praydog/REFramework/pull/1898>

Also open upstream (#1920, tested by its author in RE4): removing **one** hook on an object's method drops every other hook on that object, so
one script's clean-up can silence another's.

### Hands, guns and doors against the world: three rules from three games (2026-11-16 to 11-19, read in the 2026-12-23 sweep)

From `visceral-re2-vr`, `visceral-re3-vr` and `visceral-re8-vr`:

- **Measure the wall layer, do not look it up.** Layer numbers differ per game, and RE2 has no named list. Cast 12 level rays from the head on each layer and
  take the one with the most "Terrain" hits (layer 2 in RE2 and RE3; "Bullet", 12, in Village) `[measured 2026-11-18, simulator]`.
- **A gun that meets a wall turns at the wrist, the hand stays put:** the smallest turn away from the wall that keeps the muzzle 3 cm off, eased
  `[verified-live 2026-11-18, simulator, n=1 per game]`. Sliding the hand back instead takes the hand away from where the wearer's own hand is.
- **Doors are not walls** (skip hits whose object or a parent is named door or gate), **and not physics either:** the leaf's body only follows
  its animation, so a hand can start the game's own opening but cannot swing the leaf. Silent Hill 2's doors are the opposite: driven by a force the
  game understands, so a hand can push them.

### Made objects: switching one material off removes the whole piece (2026-12-22)

On a piece made at run time, `via.render.Mesh.setMaterialsEnable(i, false)` stopped the whole piece drawing, and switching it on again did not bring
it back `[disproved as a way to show one material, 2026-12-22, Village, n=8]`. Any model in the game's files draws with its own material when both are
asked for by path first and the model goes on 2 s later `[verified-live 2026-12-22, simulator, n=4 models]`.

## See also

- [engines index](../engines-index.md) — the "Capcom RE Engine" row.
- [techniques](../techniques/README.md) — the engine-agnostic forms of several findings above.
