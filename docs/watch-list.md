# Watch list — where new flat→VR information appears

A living list of **public** sources this library's research sweeps check for new information.
Each entry says *why* it matters and *where* to look. Nothing here is downloaded or cloned to
check it — every source is read online (its own web page, releases page, or docs site) — see
[`CONTRIBUTING.md`](../CONTRIBUTING.md). All tools/people named are credited in
[`ATTRIBUTION.md`](../ATTRIBUTION.md).

This list is reviewed on a standing cadence (currently weekly); see the changelog at the bottom
for the last sweep date and what it found.

## Core injector / tool projects

| Source | Why it matters | Where |
|---|---|---|
| **UEVR** (praydog) | Covers Unreal Engine 4.8–5.x — the best-supported single case in the whole landscape. New features/engine support directly change what's turnkey vs. manual. | [github.com/praydog/UEVR/releases](https://github.com/praydog/UEVR/releases) · [docs.uevr.io](https://docs.uevr.io/) |
| **REFramework** (praydog) | Powers every RE Engine project we touch. New render-target / resource APIs, VR fixes, or documented internals could directly unblock open problems (e.g. the RT-GPU-backing question in our RE Village work). | [github.com/praydog/REFramework/releases](https://github.com/praydog/REFramework/releases) · [reframework.dev](https://reframework.dev/) · [issues](https://github.com/praydog/REFramework/issues) |
| **mutars** — starfield2vr / anvilengine2vr / Geo3D (Sergii Permiakov) | The reference non-Unreal engine adapters — proves the `IEngineAdapter` pattern generalizes. New titles/techniques here are the best signal for building our own from-scratch adapters. | [github.com/mutars](https://github.com/mutars) |
| **OldUnreal** — Unreal-testing / Unreal-PubSrc | Directly powers Unreal Gold VR (227k SDK, render-device contract). New SDK releases or engine fixes matter immediately. | [github.com/OldUnreal/Unreal-testing/releases](https://github.com/OldUnreal/Unreal-testing/releases) · [oldunreal.com forum](https://www.oldunreal.com/phpBB3/) |
| **vrframework** (Elliott Tate) | Source of the `IEngineAdapter` model and 10-milestone porting checklist we use conceptually. Updates may refine the checklist itself. | [github.com/elliotttate/vrframework](https://github.com/elliotttate/vrframework) |
| **VR Modding Playbook** (phunkaeg, added 2026-09-23) | An evidence-graded engineering reference built from ~10 in-house ports and 100+ external projects: failure atlas, pattern catalog, teardowns, tested maths, and a ledger of every project studied. Check its `sources.yml` and failure atlas for new rows touching our engines. Summary: [`landscape/vr-modding-playbook.md`](./landscape/vr-modding-playbook.md). | [github.com/phunkaeg/vr-modding-playbook](https://github.com/phunkaeg/vr-modding-playbook) |
| **OpenXR-Simulator** and forks (elliotttate's original; webhead2oo9's and fholger's forks; added 2026-09-23, corrected 2026-11-01) | Headset-free OpenXR runtime; the forks add headset profiles, Vulkan, 32-bit and an MCP server. Matters to any of our mods that outputs through OpenXR. See [`runtime-layers/`](./runtime-layers/README.md#headset-free-testing-openxr-simulator-and-its-forks). | [elliotttate](https://github.com/elliotttate/OpenXR-Simulator) · [webhead2oo9](https://github.com/webhead2oo9/OpenXR-Simulator) · [fholger](https://github.com/fholger/OpenXR-Simulator) |

## Community hubs (broadest signal, all engines)

| Source | Why it matters | Where |
|---|---|---|
| **Flat2VR community & Flat2VR Studios** | The hub of the whole hobby (150k+ Discord) — new mod releases, licensed-port announcements, and the pulse of what's being solved. | [flat2vrstudios.com/news](https://www.flat2vrstudios.com/) · [x.com/Flat2VR](https://x.com/Flat2VR) |
| **Road to VR**, **UploadVR** | Press coverage catches licensed-port news (Flat2VR Studios titles) and major tool releases before they reach niche forums. | [roadtovr.com](https://www.roadtovr.com/) · [uploadvr.com](https://www.uploadvr.com/) |
| **MTBS3D forums** | Long-running stereoscopic-3D/VR modding community — vorpX, geo-11, and generic-driver discussion lives here. ⚠️ **Returns 403 to automated fetchers** (five URL forms tried, 2026-09-05) — it needs a browser, and an empty result here is a tooling result, not a quiet source. | [mtbs3d.com/phpbb](https://www.mtbs3d.com/phpbb/) |
| **PCVR Central** (Camracks, added 2026-08-24) | A non-rehosting directory of PC VR mods with quality/freshness labels and a Steam-library checker — a fast cross-check for "does a mod already exist" and for landscape/framework coverage before starting new adapter work. **991 games with VR mods, unchanged from 2026-09-05 to 2026-09-07**, against ~898 in mid-August — growing quickly over weeks, flat over days. ⚠️ The catalogue and per-game mod rows are **client-side rendered** — only the page header survives an automated fetch, and a game page can show a non-zero "VR conversion" count with no readable entry behind it. Needs a browser for anything specific. | [pcvrcentral.com/mods](https://pcvrcentral.com/mods) · [pcvrcentral.com/library](https://pcvrcentral.com/library) |
| **Anomaly VR** (MarsyApp, added 2026-09-07) | A large third-party VR conversion of a non-Unreal, non-RE title, whose author publishes **ergonomics** solutions we otherwise have no public examples of — notably a per-weapon secondary-hand IK offset to stop the two controllers occluding each other for the headset cameras. Watch for further grip/IK/comfort write-ups; this is the only author-documented instance of that solution we have found. Posts are in Russian. | [ap-pro.ru thread](https://ap-pro.ru/forums/topic/14575-anomaly-vr/) · [boosty.to/anomaly_vr](https://boosty.to/anomaly_vr) |

## Per-project relevance (checked with extra attention while these projects are active)

| Project | Engine | What to watch for | Where |
|---|---|---|---|
| Visceral RE2 VR / RE Village scope | RE Engine | `via.render.Mirror` and `via.render.layer.Scene`, render-target/GPU-backing examples, new REFramework Lua script collections — and **REFramework Lua-API regressions**, after PR #1503/#1809 silently broke the `false` return of `on_pre_gui_draw_element` for nine days | REFramework issues/discussions, [alphazolam/EMV-Engine](https://github.com/alphazolam/EMV-Engine), REFramework Discord (web-indexed posts only) |
| The Evil Within | id Tech 5 | Any first public VR mod/injector attempt (none exists yet) | ModDB id Tech 5 page, Nexus Mods (Evil Within/Rage/Wolfenstein NOB-TOB), general search |
| Far Cry 2 | Dunia | Renderer architecture write-ups (e.g. the REAC 2023 Dunia shader-pipeline talk), any VR prior art | [enginearchitecture.realtimerendering.com](https://enginearchitecture.realtimerendering.com/) archive, Nexus Far Cry 2, general search |
| XIII (2003) | Unreal Engine 2 | UE2-era manual VR techniques (below UEVR's floor) | oldunreal.com, general UE2 modding forums |
| Unreal Gold | Unreal Engine 1 | 227k SDK updates, any new community render-device work | oldunreal.com, [OldUnreal GitHub org](https://github.com/OldUnreal) |
| Psychonauts | Double Fine bespoke (2005) | Any public camera/engine documentation; nothing turnkey exists. Our own generalised findings are on the [engine page](./engines/double-fine-psychonauts.md). | General search |
| DOOM (2016) | id Tech 6 | Whether the engine's **dormant inherited stereo path** is live or vestigial; any first public VR conversion attempt (none exists); Vk3DVision DOOM fix updates | [Vk3DVision fix list](https://3dsurroundgaming.com/Vk3DVisionGames.html), MTBS3D, Nexus (DOOM), general search |
| Manhunt (2003) | RenderWare | The family's one substantial VR conversion, **Vice City VR** — releases, and any write-up of how it does stereo. Watch for whether it ever grows an *injection*-side technique; today it is a source-port route that a game without a decompilation cannot take. `librw` itself for renderer documentation. | [vice-city-vr](https://github.com/dubrovskiy-yevhen-stakelogic/vice-city-vr) · [vice-city-vr-quest](https://github.com/Blackbird88/vice-city-vr-quest) · [librw](https://github.com/aap/librw) |

## Generic-driver ecosystem (fallback when not writing an adapter)

| Source | Why | Where |
|---|---|---|
| **Vk3DVision** (Helifax) | ⚠️ **ARCHIVED 2026-03-05, read-only** (re-confirmed via the GitHub API 2026-09-05; fix list's newest stamps 2025-08-30). Was the only maintained **Vulkan** generic stereo driver; its per-game fix list remains a feasibility check for Vulkan titles, but as **frozen prior art** — no new fixes will appear. Keep in the list at low priority to catch an un-archive or a successor. Prior art only. | [github.com/helifax/Vk3DVision-Public](https://github.com/helifax/Vk3DVision-Public) · [fix list](https://3dsurroundgaming.com/Vk3DVisionGames.html) |
| **vorpX** | Commercial fallback for D3D9–12 games with no adapter. Feature/profile changes matter for older titles (Far Cry 2). | [vorpx.com/features](https://www.vorpx.com/features/) |
| **Vireio Perception** (cybereality) | Free/open alternative to vorpX — newly added to this library 2026-08-24. | [github.com/cybereality/Perception](https://github.com/cybereality/Perception) |
| **geo-11 / 3Dmigoto / Helix Mod** | DX11 stereo driver + shader-fix ecosystem; needs dgVoodoo2 to reach D3D9 games. | [helixmod.blogspot.com](https://helixmod.blogspot.com/) · [github.com/ThreeDeeJay/geo-11](https://github.com/ThreeDeeJay/geo-11) |
| **dgVoodoo2** (dege-diosg) | The D3D8/9→11 wrapper that unlocks geo-11 for older games. | [github.com/dege-diosg/dgVoodoo2/releases](https://github.com/dege-diosg/dgVoodoo2/releases) |

## Engine architecture talks (primary-source technical background)

| Source | Why | Where |
|---|---|---|
| **Real-Time Engine Architecture Conference (REAC)** archive | Developer-authored architecture talks (e.g. Ubisoft's own Dunia shader-pipeline talk) — legitimate primary sources for renderer internals without reverse-engineering risk. | [enginearchitecture.realtimerendering.com](https://enginearchitecture.realtimerendering.com/) |
| **GDC Vault** (free talks) | Similarly authoritative for engines whose developers have publicly spoken about rendering/VR. | [gdcvault.com](https://www.gdcvault.com/) |

## How a sweep works

1. Check each source above for anything new since the last sweep.
2. For anything relevant: verify it's genuinely public, summarize the *technique* in our own
   words, and note exactly where it came from.
3. Add it to the right doc here with a link, and add/update the source in
   [`ATTRIBUTION.md`](../ATTRIBUTION.md).
4. Nothing is downloaded or cloned to do this — see [`CONTRIBUTING.md`](../CONTRIBUTING.md) rule 1.
5. If nothing new turns up, that's a valid, useful result — it confirms the landscape is stable.
6. **On GitHub, read `pushed_at`, not `updated_at`.** `updated_at` moves when anyone stars the repo or
   the description changes, so a metadata refresh inside the sweep window reads exactly like activity.
   On 2026-09-07 three watch-list repos (anvilengine2vr, Vireio, EMV-Engine) showed `updated_at` inside
   or near the window with `pushed_at` months or years old. Quote `pushed_at` and the newest commit's
   own date; and check the newest **release** separately, since a release can be republished without a
   commit and a repo can move for two days without cutting one.

## Sweep log

> **Reading the entries below 2026-08-30:** they name repos as `<prefix>-engine-research`,
> `<prefix>-external-research` and so on, because that is what those repos were called on the day
> each entry was written. The [2026-08-30 consolidation](https://github.com/TefMeister/TefMeister)
> turned every one of them into a **folder inside one repo per game** — read
> `doom-2016-vr-engine-research` as `doom-2016-vr/engine-research/`, and so on throughout.
>
> ⚠️ **The old repos still exist as frozen duplicates** until the approved deletion pass, so those
> names still resolve — a reader who follows one lands in real-looking but stale content with no
> error to warn them, and the standing rule is **never push to those**. The historical entries are
> left as written rather than rewritten, because each correctly records the estate as it stood; this
> note is the fix. *(Raised by `/gs`, 2026-09-01.)*

- **2026-08-24:** Added Vireio Perception, Flat2VR Studios' August 2026 VR Games Showcase
  titles, and the Dunia REAC 2023 shader-pipeline talk. Confirmed no change needed for id Tech 5,
  Dunia VR prior art, or XIII/Unreal Gold engine identification (already accurate).
- **2026-08-24 (second sweep, later same day):** Checked all core tool/community sources for
  activity since the entry above. Added three genuinely new public items: **PCVR Central**
  (Camracks) — a new non-rehosting VR-mod discovery database, added to Community hubs and
  ATTRIBUTION; **Portal2VR** (Gistix/Portal4Dead, ~Dec 2025) — an injection-based Source-engine
  VR mod for Portal 2, added to `docs/source-available/` and ATTRIBUTION; **farcry_vrmod**
  (fholger) — a vendor-SDK (CryEngine Mod SDK) VR conversion of the original Far Cry (2004),
  added to `docs/source-available/`, `engines-index.md`, and ATTRIBUTION (not applicable to our
  Far Cry 2 project — different engine/game, no public SDK exists for Dunia — but useful
  landscape context, noted as such). Checked UEVR/REFramework/mutars/vrframework releases and
  Flat2VR Studios news: nothing new since the entry above (latest UEVR 1.05 and REFramework
  v1.5.9.1 predate this sweep; mutars repos unchanged). Noted but did not add: OldUnreal's
  v227k_15 (Aug 2024) is three releases ahead of the v227k_12 SDK the Unreal Gold VR project
  currently uses and includes fog/D3D9Drv rendering fixes relevant to that project's open
  fog-calibration work — this is project-specific SDK-upgrade intel, not general library
  material, so it's flagged here for the project's own next session rather than added to the
  library. A geo-11 "Mod Manager V3" mentioned on MTBS3D could not be verified (forum blocked
  automated fetch) — left out per the "leave it out if unsure" rule. Targeted checks for new VR
  prior art on The Evil Within (id Tech 5) and Far Cry 2 (Dunia) specifically: none found, per-project
  rows unchanged.
- **2026-08-26 (open-ended discovery sweep):** Checked core tool projects for commit/release
  activity since the 2026-08-24 entries above — nothing new: UEVR's last commit (2026-08-23)
  and REFramework's (2026-08-20) both predate that sweep; OldUnreal's v227k_15 is unchanged;
  elliotttate/vrframework last commit 2026-06-05; all of mutars' VR-relevant repos
  (starfield2vr, anvilengine2vr, Geo3D, stalker2-uevr) unchanged since their last-known dates.
  Checked REFramework's render-target/GPU-backing question (flagged in the Per-project relevance
  table as relevant to our RE Village work) directly — no new public information found, still
  open. Added one genuinely new item, verified across two independent sources (UploadVR,
  VR.org): Flat2VR Studios' parent, Impact Reality, opened a StartEngine equity-crowdfunding
  round ($5M+ already raised) and its campaign material revealed a much wider live/upcoming
  portfolio than the showcase alone showed, plus a separate PSVR2 publishing deal (Drop Dead:
  The Cabin, via sibling label Impact Inked) — added to docs/landscape/README.md and
  ATTRIBUTION.md. Flat2VR Studios' own news page showed nothing dated beyond 2026-08-24. PCVR
  Central's tracked-game count is essentially unchanged (~967 vs. the ~968 already on record) —
  no real signal either way. MTBS3D again returned HTTP 403 to automated fetch, same limitation
  noted in the prior sweep — still unverifiable this way, not confirmed unchanged.
- **2026-08-27:** Drained own inbox (empty — README only, nothing to fold in). Checked core tools:
  UEVR has one new commit today (D3D12 barrier-transition bug fix, no new release; still 1.05);
  REFramework unchanged since 2026-08-20; mutars repos, vrframework, OldUnreal (v227k_15) all
  unchanged since their last-known dates. Flat2VR Studios' news page shows nothing newer than
  2026-07-23; PCVR Central's count is unchanged (~967). Vk3DVision's DOOM (2016)/DOOM Eternal fix
  entries are unchanged since 2025-08-30/2024-12-30 — no new stereo-driver signal for the active
  DOOM project. Nothing added from the web this sweep — landscape is stable.
  **Project-repo harvest (by delta since 2026-08-26):** pulled all 17 `-engine-research` +
  16 `-external-research` clones; every one had only the routine PLAYBOOK-pointer/`inbox/`
  scaffolding commit except three with real content: **doom-2016-vr-engine-research** (Phase 0
  static+live recon, now fully covered — the id Tech 6 dormant-stereo findings were already folded
  into `docs/case-studies/id-tech-6-dormant-stereo.md` and `docs/engines/id-tech-6.md` in the prior
  sweep; this cycle's newer commits — Vulkan proxy M0 verified in-game, the launch-recipe/SteamAppId
  finding, the corrected injection-surface recommendation — are project-specific engineering detail
  except the SteamAppId mechanism, generalized below), **manhunt-2003-vr-engine-research** (read in
  full — windowed-mode D3D8 CreateDevice saga and the SecuROM packed-binary investigation; the
  packed-binary finding generalizes cleanly and is written up below, the windowed-mode D3D8 findings
  stay in the project dossier per the one-RenderWare-project rule), and
  **doom-2016-vr-external-research** / **manhunt-2003-vr-external-research** (research-session
  cross-checks, already folded into their own dossiers per the table above — nothing further to
  generalize from these two specifically). **Generalized up this sweep:** (1) a new case study,
  [`docs/case-studies/packed-binary-live-memory-scan.md`](./case-studies/packed-binary-live-memory-scan.md)
  — Manhunt's SecuROM investigation (16 documented addresses, zero static file matches, 16/16 live
  memory matches) generalized into "packed/self-protecting binaries: scan the live process, not the
  file," cross-linked from `docs/techniques/README.md` and a new **RenderWare** row in
  `docs/engines-index.md`; credited Fire-Head/MHNoDRM and the manhunt-2003-vr-* repos in
  `ATTRIBUTION.md`. (2) A new technique note in `docs/techniques/README.md`,
  "Launching a Steamworks game directly" — the `steam_appid.txt`/`SteamAppId` requirement (Valve's
  own Steamworks SDK mechanism) generalized from DOOM (2016)'s first-party confirmation (direct
  launch of `DOOMx64vk.exe` requires it) and cross-referenced against Far Cry 2's related-but-distinct
  Desktop-Game-Theatre wedge. Inboxes: none drained (all empty), none filled (no findings needed a
  project-specific hand-off this cycle).

### 2026-08-28 — inbox drain only (scoped by the user); no web sweep this run

**Scope:** the user asked for the inbox to be drained, not a full sweep. Web sources were **not**
checked this run — the watch-list bookmark is therefore UNCHANGED and the next full `/sr` should
still treat 2026-08-26 as its web-delta start. In-house harvest was likewise limited to the three
inbox files rather than a git-delta pass over every project.

**Inbox drained: 3 files, `flat-to-vr-cross-engine-research/inbox/` now empty.**

- `2026-08-27-mod-never-dispatch-engine-commands-from-render-hooks.md` (XIII modding session)
- `2026-08-28-mod-correction-xiii-gpf-was-not-the-render-path.md` — **superseded the above**
- `2026-08-28-gs-drain-these-two-together.md` — a `/gs` notice flagging the supersession

**This is the case the `Supersedes:` protocol was built for, and it worked.** The 08-27 file
claimed, as settled fact, that XIII's GPF proved "never dispatch engine commands from a
render-path hook". It was **disproved** the next day: re-arming that dispatch crashed the game
again from `ULevel::Tick` with no render path in the stack. Draining oldest-first and acting as I
went would have written the false claim into `docs/` and only then met its withdrawal. Both files
were still pending, so nothing wrong ever reached the library.

**Generalised up this sweep** — into `docs/techniques/README.md`, new section
["Driving a live game from a hook"](./techniques/README.md#driving-a-live-game-from-a-hook):

1. The dispatch-site advice **kept as guidance, with XIII explicitly relabelled as a case where
   the hypothesis was tested and FAILED** — not as its proof.
2. The narrower, better-supported finding: a global `Exec`-style entry point may be uncallable
   from an injected hook at all; prefer narrowly-scoped dispatch objects behind a default-off flag.
3. **Log before the call, flushed** — untouched by the correction and fully valid on its own.
4. The method lesson: *a fix that removes the symptom and its test coverage at the same time has
   proved nothing.* The most transferable item in the whole set.

Also grown: `docs/engines/unreal-1-3.md` gained its **first shared findings** (previously seeded
but empty) — the UE2 dispatch-object pattern with vtable-identity lookup, "standard UE command
therefore present" being false, alias-based input where useful aliases ship **unbound** (so a
binding, not code, is the fix), and two traps: a regenerated-on-launch ini, and an **unwrapped**
rotator that makes a shortest-arc wrap invent a direction reversal. `ATTRIBUTION.md` credits the
XIII repos, including the disproved diagnosis kept deliberately.

**Inboxes filled:** none. **Not drained (not this lane's to drain):**
`XIII2003-vr-external-research/inbox/2026-08-27-mod-f2-console-confirmed-and-cheat-map.md` (`/gr`)
and `doom-2016-vr-engine-research/inbox/2026-08-27-gr-devmode-enable-public-precedent.md` (DOOM's
modding session).

### 2026-08-31 — full sweep (web delta from 2026-08-27; in-house delta from 2026-08-27)

**Bookmark note for the next sweep:** the web-delta start is now **2026-08-31**. The 2026-08-28
entry above was inbox-only and correctly told the next sweep to use 2026-08-26; that gap is closed —
the 2026-08-27 entry's web pass plus this one cover it.

**⚠️ Estate layout changed under this library.** On 2026-08-30 the account consolidated 101 repos
into 22: each game is now ONE public repo `<prefix>` with folders `mod/ dev-archive/
modding-notes/ engine-research/ external-research/`, and the 79 old `<prefix>-<lane>` repos were
**deleted** (the old `-mod` repos were renamed, so those redirect; the deleted ones do not).
**Every in-account link in this library was therefore dead.** All 32 were rewritten this sweep to
the folder form (`…/<prefix>/tree/main/<lane>` and `…/<prefix>/blob/main/<lane>/ENGINE-DOSSIER.md`),
across `ATTRIBUTION.md`, both case studies, all eleven `docs/engines/` pages and
`docs/techniques/`. The engine pages' "All project repos" column is now "Project repo".

**Inbox drained: 4 files; `inbox/` is now empty.** No `Supersedes:` headers were present (checked
before draining, per the protocol). Two arrived from a `doom-2016-vr` modding session *during* this
sweep and were drained in the same pass.

- `2026-08-29-gr-re-engine-prefab-instantiate-pattern.md` → RE Engine family page
- `2026-08-29-gr-re-engine-family-anim-and-fire-origin.md` → RE Engine family page
- `2026-08-31-mod-measure-input-backends-against-a-control.md` → new techniques section
- `2026-08-31-mod-autocrlf-breaks-self-verifying-builds.md` → new techniques section

**Web sources checked.** *Two genuinely new items, both silent-failure bugs in tools we depend on:*

- **UEVR** — [PR #433](https://github.com/praydog/UEVR/pull/433) (Remleo, merged 2026-08-30): a
  gamma hook installed itself into a garbage vtable slot because an empty `std::optional` satisfied
  a `!= 0` test, so the "found it" branch ran precisely when it had not. Also a UESDK bump the same
  day. No new release; still 1.05.
- **REFramework** — [PR #1809](https://github.com/praydog/REFramework/pull/1809) (ErwinGunsmith,
  merged 2026-08-28): `on_pre_gui_draw_element` stopped honouring a `false` return as of
  [PR #1503](https://github.com/praydog/REFramework/pull/1503) (2026-08-19), so HUD-hiding scripts
  silently drew anyway for nine days. **Directly relevant to `visceral-re2-vr`, which shipped a
  crosshair-hiding script built on exactly that callback on 2026-08-30** — inbox drop filed.
- Unchanged: **mutars** (starfield2vr 2026-05-05, anvilengine2vr 2026-01-25, Geo3D, stalker2-uevr),
  **vrframework** (12 commits, no change), **OldUnreal** (still v227k_15), **Vk3DVision** (DOOM 2016
  and DOOM Eternal fix entries still 2025-08-30 / 2023-11-24 — no new stereo signal for the DOOM
  project), **Flat2VR Studios** news (nothing dated past 2026-07-23). **PCVR Central** is now **991**
  tracked games, up from ~967 four days ago — figure updated in `ATTRIBUTION.md`. **MTBS3D** was not
  re-attempted (403 to automated fetch in two prior sweeps).

**Project-repo harvest (delta since 2026-08-27, all 16 game repos pulled).** Eleven had only the
consolidation commits — Alan Wake, Alice: Madness Returns, arcade-controls, Burnout Paradise,
Enslaved, Far Cry 2, Mad Max, Prince of Persia, The Evil Within, Unreal Gold, and Manhunt (whose one
real commit was archival). Five had real content:

- **`psychonauts-vr`** — the black void **solved**: the camera transform the engine actually culls
  with, the three matrices that turned out to be derived outputs, the measured FOV-widen ceiling, and
  head-follow wired and monitor-validated. Dossier now **covered in full**.
- **`visceral-re2-vr`** — the aim-pose saga closed by pelvis-drop foot grounding, v0.1.0 shipped, and
  a full record of the animation-layer approaches that failed.
- **`re-village-scope-vr`** — the argument-encoding ABI root cause, the render-layer clipping kill,
  the layer control surface, and live exposure via tone mapping.
- **`doom-2016-vr`** — the developer-mode public-precedent-vs-first-party-reading tension (2026-08-27
  topic), plus the two mid-sweep inbox drops above.
- **`XIII2003-vr`** — dossier confidence-tagging and the corrected GPF diagnosis; already generalised
  in the 2026-08-28 entry, nothing further to lift.

**Generalised up this sweep.** Seven new sections in
[`docs/techniques/README.md`](./techniques/README.md): *the void behind the player* (with the
headset-free measurement method and the measured two-lever table), *finding the camera matrix the
engine actually reads*, *VR body height: the HMD-anchored float*, *silent no-ops: verification that
cannot see the failure* (the UEVR and REFramework bugs plus our own read-back-against-zero case),
*hook to acquire a handle the API will not give you*, *setting a gate before the process can guard
it*, *injected input: measure it against a control* (with a per-engine input-route table), and *tool
defaults that fabricate false negatives*. Two engine pages had their **first-ever shared findings**:
[`re-engine.md`](./engines/re-engine.md) (eight items) and
[`double-fine-psychonauts.md`](./engines/double-fine-psychonauts.md) (five). New credits in
`ATTRIBUTION.md`: alphazolam, Ekey, godlock2000-eng, Junh2x, Remleo, ErwinGunsmith, and prideslayer
(VRIK, cited only to distinguish the adjacent floor-calibration problem), plus first-party research
entries for the Psychonauts, Visceral and RE Village work.

**Two things worth flagging beyond the library.** (1) Every durable claim added this sweep carries a
confidence tag per the 2026-08-28 protocol, and one item is deliberately recorded as *disproved* —
the animation-layer attack on the aim pose, so a third RE Engine project does not walk it. (2) The
two independent public bugs found this week and our own ABI bug are the same shape, which is why
they were written up together rather than as three unrelated notes.

**Inboxes filled:** one — `visceral-re2-vr/external-research/inbox/` (the REFramework `false`-return
regression against their shipped crosshair script).

### 2026-09-01 — full sweep (web delta from 2026-08-31; in-house delta from 2026-08-31)

**The shape of this one:** the web was almost silent (one day since the last sweep), and the
in-house side was the richest single day this estate has had — **six projects across four engine
families all landed static-analysis wins on 2026-09-01**. Most of what follows was generalised out
of our own repos rather than found on the internet.

**Inbox drained: ten files, all of them.** `inbox/` is now empty but for its `README.md`. Five
`mod` drops from 2026-08-31 (id Tech 6 input measured; the attribution trap; verify the knob turns;
negatives need a positive control; write-combined reads and instrument validity), three `mod` drops
from 2026-09-01 (the no-op control for positives; console keys as layout-dependent dead keys, and
that file's own same-day correction), and two `gr` drops from 2026-09-01 (the stereo-separation
correction; three transferable heuristics).

**⚠️ The supersession scan earned its keep this time.** Running
`grep -rn "^Supersedes:" inbox/` before draining anything, per the 2026-08-28 claim-hygiene rule,
caught three claims that would otherwise have been curated as facts and only then met their
withdrawal:

- The *"per-frame ring buffers defeat address-based matrix hunting, proven by 319 vs 331
  survivors"* claim. Two later files in the same inbox withdraw that measurement — the "walk"
  condition never walked. The **mechanism** is still well-founded and is written up; the **number**
  is not cited, and the section says why.
- The earlier console-key file's specific VK values, superseded hours later by the discovery that
  the *active layout itself* changed between two launches on one machine. The corrected version is
  what was curated.
- A smaller one: a drop concluded *"the HUD is positioned from the view, so it follows the camera
  out of frame."* This session's own `/gr` research contradicts it — a developer-authored frame
  breakdown shows that game's UI is drawn to its own render target and composited last, so it cannot
  be culled by moving the world camera. The **rule** in that drop was curated; its HUD explanation
  was not.

**Web sources checked.** *Nothing new, as expected one day on.* **UEVR** and **REFramework** — zero
commits since 2026-08-31. **mutars** — most recent public activity 2026-08-22, unchanged.
**OldUnreal** — still v227k_15 (2026-08-16). **MTBS3D** not re-attempted (403 to automated fetch in
three prior sweeps). One genuinely new item, surfaced by this session's `/gr` rather than by the
watch-list walk: **Vk3DVision was archived by its owner on 2026-03-05**, read-only, final release
**4.25.5** — the fix list still shows DOOM (2016) at 2025-08-30, so the feasibility proof stands but
no future fixes will come. Recorded in the case study and `ATTRIBUTION.md`. Clarified alongside it:
the **6DoF** VR package from the same author exists **only for DOOM Eternal on id Tech 7**, built on
single-pass stereo instancing — so on id Tech 6 the public prior art is stereo-only, and the
long-open head-tracking question resolves to *no* for DOOM 2016.

**Project-repo harvest (delta since 2026-08-31; all 16 game repos pulled).** Seven had no
research-lane commits: Alan Wake, Alice: Madness Returns, arcade-controls, Burnout Paradise, Prince
of Persia, RE Village scope, Unreal Gold. Nine had real content, six of them substantial:

- **`mad-max-vr`** — **Denuvo blocks the executable, not the shader bundle.** 1363 DXBC shaders ship
  loose with `RDEF` reflection intact; `WorldViewProjMatrix` named at offset 0 of `InstanceConsts`.
  A project stalled at first injection became startable with no debugger. **Dossier covered in full.**
- **`enslaved-vr`** — the game ships its UE3 `.usf` sources; `c0`–`c3` is `ViewProjectionMatrix`,
  `c4` the camera position, `c5` `PreViewTranslation`. Settles a capture question by reading, and
  corrects an earlier reading that had counted *writes* rather than values. **Covered in full.**
- **`far-cry-2-vr`** — head tracking built and **verified numerically**; two composition bugs caught
  by a harness, one of which presents exactly as a handedness problem. **Covered in full.**
- **`XIII2003-vr`** — `FD3DRenderInterface::SetTransform` located statically as the single per-eye
  hook, **with an early-out on unchanged matrices that would collapse stereo silently.**
- **`the-evil-within-vr`** — the shader-layout coverage gap bounded to ten shapes, entirely off disk.
- **`doom-2016-vr`** — thirteen research-lane commits: the camera isolated to one static global, plus
  this session's own `/gr` topics. **Covered in full.**
- **`psychonauts-vr`**, **`manhunt-2003-vr`**, **`visceral-re2-vr`** — confidence-tagging passes and
  a windowed-mode registry finding; nothing further to lift that is not already generalised. Worth
  recording for its own sake: `visceral-re2-vr` **date-checked its pinned REFramework revision
  against the 2026-08-19→28 GUI-callback regression this sweep reported last time**, and confirmed it
  is not affected. That is the hand-off loop working end to end.

**Generalised up this sweep.** Eight new sections in
[`docs/techniques/README.md`](./techniques/README.md): *read the shipped files before you attach
anything* (with the DRM sub-lesson and the reflection-names-the-per-object-buffer-not-the-shared-one
limit), *counting events is not measuring content*, *stereo hazard: a setter that early-outs on an
unchanged matrix*, *composition bugs that masquerade as handedness*, *controls: a negative needs a
positive one, a positive needs a no-op one*, *never CPU-scan mapped GPU memory in place*, *driving a
game console with synthetic keys*, and *before you build it, check whether the game shipped it*.

The existing injected-input section was **substantially corrected**: the id Tech 6 row is now
measured rather than hypothesised, the **exclusivity** distinction replaces the API-family one, and
the "in-process is strictly stronger than SendInput" framing is withdrawn — that route installed
perfectly on id Tech 6 and moved the player zero metres. *Search by value, not by address* was added
to the camera-matrix section, and the large-file false-negative case to *tool defaults*.

**Four engine pages gained their first-ever shared findings** —
[`id-tech-6.md`](./engines/id-tech-6.md) (camera, stereo, injection, input),
[`avalanche.md`](./engines/avalanche.md), [`dunia.md`](./engines/dunia.md) and
[`id-tech-5.md`](./engines/id-tech-5.md) — and [`unreal-1-3.md`](./engines/unreal-1-3.md) gained a
camera-delivery section covering both UE3 and UE2.

The [id Tech 6 case study](./case-studies/id-tech-6-dormant-stereo.md) took its **first substantive
correction**: id's own GPL source says the view origin *is* adjusted per eye, which withdraws that
page's "override at the projection stage" recommendation in favour of the view stage. Its
doc-comment lesson was **sharpened rather than deleted** — *where an engine family has a published
ancestor, check the ancestor's source before building a plan on the descendant's comment.* The gate
section gained the community console-unlocker finding, and the prior-art section the archival status.

**Inboxes filled: three.** `doom-2016-vr/engine-research/` (try `+com_allowconsole 1` — the id Tech 5
gate name — as a launch-time probe against the known production gate);
`the-evil-within-vr/external-research/` (that game's console opens with `+com_allowconsole 1` and
`noclip` works, a live capability an entirely static project did not have on its board);
`far-cry-2-vr/external-research/` (`-DEVMODE` launch flag and a self-enumerating console, useful now
that head tracking needs a live check). All three came from asking whether DOOM's console-gate shape
recurs elsewhere in the estate — this sweep's own generalisation pointing back down at the projects.

**One thing deliberately not curated here.** `XIII2003-vr` recorded that its proxy source exists in
no repository — zero source files across 59 commits, the cited branch gone with the pre-consolidation
repos, and one unversioned copy on the home PC. `the-evil-within-vr` committed a recon log for the
same reason on the same day. That is estate hygiene rather than flat-to-VR knowledge, so it belongs
in `claude-memory`, not in this public library; flagged in the changelog line instead.

### 2026-09-01 (second sweep, later the same day) — the dossier-coverage backlog

**The shape of this one:** the previous entry was committed at 13:37 today, so both deltas were
tiny — the web had five hours to move and did not, and the only in-house commits since were the
three `inbox/` drops that sweep itself filed. Rather than report "nothing new" and stop, this pass
spent its budget on the **coverage bookmark**: five active projects whose dossiers had never been
read in full. That is where all the material below came from.

**Own inbox: empty** (README only). Nothing was waiting; `grep -rn "^Supersedes:" inbox/` returned
nothing, as expected on an empty inbox.

**Web sources checked — nothing new since 13:37, as expected.** **UEVR** newest commit still
2026-08-30 (the UESDK bump and the gamma-hook fix reported last time); still 1.05. **REFramework**
newest still 2026-08-28 (PR #1809). **mutars** — starfield2vr 2026-05-05, anvilengine2vr
2026-01-25, unchanged. **vrframework** last pushed 2026-06-09. **OldUnreal** Unreal-testing last
pushed 2026-08-16 (still v227k_15). **MTBS3D** not re-attempted (403 to automated fetch in four
prior sweeps).

**One genuinely new item, and it is the first VR prior art this library has found on the RenderWare
family.** [**Vice City VR**](https://github.com/dubrovskiy-yevhen-stakelogic/vice-city-vr) — an
unofficial stereoscopic 6DoF OpenXR conversion of the 2003 PC release of GTA: Vice City, publicly
active as of 2026-08-31, with a native-Quest sibling by **Blackbird88**. It was found by a targeted
query steered by the Manhunt dossier rather than by walking the watch list, which is the intended
order. **The method is the finding:** it is built on a reverse-engineered source reimplementation of
the game plus [**librw**](https://github.com/aap/librw) (aap, MIT) and **replaces the graphics
pipeline outright** — D3D12, single-pass stereo, VRS foveation, DLAA/FSR 2 — rather than hooking the
shipped renderer. So the existence proof is real and **its route does not transfer** to a
RenderWare title with no decompilation, which is every other game on this family here. Recorded on
the [RenderWare page](./engines/renderware.md), credited in `ATTRIBUTION.md`, and added to the
per-project relevance table as a new Manhunt row. Noted alongside it, because it affects what can be
planned: the underlying GTA III / Vice City reimplementation repository returns **HTTP 451 (access
blocked)** on GitHub as of today; `librw` is a separate, unaffected MIT project.

**Project-repo harvest (delta since 13:37 today; all 16 game repos pulled).** Thirteen had no
commits at all. The three that did — `doom-2016-vr`, `far-cry-2-vr`, `the-evil-within-vr` — carried
exactly the `inbox/` files the earlier sweep filed, so there was nothing new to lift by delta.

**Dossiers now covered in full (the bookmark for the next sweep).** Previously covered:
`psychonauts-vr`, `mad-max-vr`, `enslaved-vr`, `far-cry-2-vr`, `doom-2016-vr`, and
`manhunt-2003-vr` (recorded in `claude-memory`'s changelog on 2026-08-29 but never in this log —
noting it here so the two records agree). **This sweep adds four:** `the-evil-within-vr`,
`XIII2003-vr`, `visceral-re2-vr`, `re-village-scope-vr` — and re-read `manhunt-2003-vr` in full,
which is where most of the new material below came from. That is now every project `STATUS.md`
marks active. **Still never
read in full:** `unreal-gold-vr`, `alan-wake-vr`, `alice-madness-returns-vr`,
`burnout-paradise-vr`, `prince-of-persia-2008-vr`, `arcade-controls-re2-vr` (the last is frozen).

**Generalised up this sweep — nine new sections in
[`docs/techniques/README.md`](./techniques/README.md):**

- *Capturing the finished frame: the whole-frame route to a headset* (XIII) — the D3D8→D3D11-bridge
  mechanics, the three seam failures (overlay texture teardown, back buffer ≠ viewport, the readback
  cost) and, importantly, the **structural ceiling**: no stereo, no 6DoF, because the sim never sees
  the headset.
- *An old main loop may stop rendering the moment it loses focus* (XIII) — the `GetForegroundWindow`
  tick gate and the narrowly-scoped IAT fix, plus the zombie-process/single-instance-lock trap.
- *Identify a resource by how it is used, not by its creation descriptor* (The Evil Within) — with
  the two corollaries that cost that project two full rounds: check the resource's usage class before
  debugging why your read mechanism never fires, and a mechanism that runs perfectly can still be
  reading a decoy.
- *Deferred-context renderers: finding the world, and patching it once per eye* (The Evil Within) —
  including the domain-shader hazard, where a VS with no `SV_Position` is a category, not a bug.
- *The setting you want to change may be data, not code* (Manhunt) — the registry-driven video mode,
  the delete-the-key reset, and calling the engine's own enumerator instead of guessing an index.
- *Make one launch answer many questions* (Manhunt, The Evil Within) — the seven-variant probe sweep
  against a throwaway window that ended a three-session single-field hunt.
- *Remove your own code before accepting the blame — then fix the producer* (Manhunt) — the A/B with
  the proxy physically absent, and why patching consumers of a null is unbounded.
- *Prove the value you are debugging is the one the feature reads* (Visceral) — lookalike systems,
  parallel hierarchies, and measuring same-frame hook ordering with two probes instead of reasoning
  about it.
- *A flat game's "scope" is a fullscreen FOV zoom, and VR cannot use it* (RE Village) — with the
  measured 63° → 24.37° ramp, and the two probe techniques (recon flat-screen first; arm the probe,
  do not click it).

**Engine pages.** [`renderware.md`](./engines/renderware.md) gained its **first-ever shared
findings** (the prior art and what it does not transfer; the `SetTransform` lever; the protector
stub; DRM-remnant sabotage; the client-area raster check) and its identity block now says
fixed-function outright. [`id-tech-5.md`](./engines/id-tech-5.md) gained the deferred-renderer
section, the `K_eye` payoff of per-draw MVP delivery, the console/cvar asset, and the explicit
**no stereo heritage here, unlike id Tech 6**. [`unreal-1-3.md`](./engines/unreal-1-3.md) gained the
cheap-first-milestone section (why a proxy render device is idiomatic on this family, the exported
`eventPlayerCalcView` hook, the negated HMD yaw and the 65536-unit rotator) and its ceiling.
[`re-engine.md`](./engines/re-engine.md) gained scoped optics and the three-parallel-hierarchies
section.

**Inboxes filled: one.** `manhunt-2003-vr/external-research/` — the Vice City VR finding, written up
for that project as *what it proves and what it does not*, since Manhunt has no decompilation and the
D3D8 `SetTransform` route remains its only one.

**One judgement call worth recording, and it is the reason this pass was run at all.** Manhunt's
dossier was already marked covered, and the earlier sweep today saw its registry video-mode finding
and wrote "nothing further to lift that is not already generalised". Re-reading it in full changed
that: *the setting you want may be data, not code* is engine-agnostic, was nowhere in
the library, and is the kind of thing that saves ten live tests. **A delta scan reports what changed;
it does not tell you whether the unchanged part was ever harvested.** That is what the coverage
bookmark is for, and it is why this pass was worth running five hours after the last one.

### 2026-09-01 (third sweep, evening) — the coverage backlog cleared, and four withdrawn claims generalised

**Web: checked, effectively nothing to find.** The previous sweep ran at 14:22 today, so this was a
four-hour delta and treated as such rather than padded out. UEVR and REFramework were checked
directly for releases and for commits since 14:00: **zero commits on either, and the latest releases
are unchanged** — UEVR **1.05** (2024-11-16) and REFramework **v1.5.9.1** (2025-03-05), matching what
this log has recorded since 2026-08-24. No other watch-list source was worth re-querying on a
four-hour delta. Recording this explicitly because "nothing new" is a real result and the next sweep
should not re-check these two for a same-day delta.

**Inbox drained: six files, by explicit name** (`flat-to-vr-cross-engine-research/inbox/`) —
`2026-09-01-gr-executecommandlist-is-a-void-that-can-decline.md`,
`2026-09-01-gs-correction-the-changelog-split-was-08-28-not-09-01.md`,
`2026-09-01-gs-four-library-docs-use-off-vocabulary-tags.md`,
`2026-09-01-gs-id-tech-5-console-claim-is-undated.md`,
`2026-09-01-gs-sr-changelog-carve-out-points-at-the-wrong-file.md`,
`2026-09-01-gs-watch-list-names-retired-repos.md`. The whole inbox was read before any of it was
folded in, and `grep "^Supersedes:"` run first — which mattered: the correction drop withdraws the
provenance of the changelog-split drop (the split was `0dae26d` on **2026-08-28**, not `03daa1d` on
2026-09-01), and draining oldest-first would have written the wrong date into this log.

**Tag hygiene fixed (`/gs` check 3b).** Five off-vocabulary confidence tags, four of them a hyphen
away from valid: `docs/case-studies/id-tech-6-dormant-stereo.md` and `docs/techniques/README.md` ×2
and `docs/engines/dunia.md` now use `[reported]` / `[verified-live … n=]` /
`[verified-numerically …]`, with the precision moved into prose. `docs/engines/id-tech-5.md`'s bare
`[verified-live]` on the console/cvar claim is now `[verified-live 2026-08-21, n=1 game]` and says
outright that the family here **is** one game (The Evil Within), with any other id Tech 5 title
`[hypothesis]`.

**The `/sr` changelog carve-out needs nothing from me** — it was fixed by the modding lane on
2026-09-01 and this session's command file already names `STATUS-CHANGELOG.md`.

**Retired repo names in this file: fixed by a note, not by rewriting history.** `/gs` flagged five
pre-consolidation repo names here. All five are inside **dated sweep-log entries**, which is the
category `/gs`'s own scope note says not to rewrite — each correctly records the estate as it stood.
Rewriting them would falsify the record; leaving them lets a reader land in a frozen duplicate with
no error. **Both problems are solved by one note at the top of this log** explaining the folder
mapping and warning never to push to the old repos. Recorded here because it is a judgement call the
next sweep may want to revisit.

**Project-repo harvest (delta since 14:22 today; all 16 game repos pulled).** Fourteen had no commits
at all. `the-evil-within-vr` carried only a `/gs` inbox drop. **`doom-2016-vr` had six commits and
was the whole harvest** — an engine-research inbox drain and an ASLR correction, both substantive.

**Dossier-coverage backlog: CLEARED.** Every project's `ENGINE-DOSSIER.md` has now been read in full
at least once. This sweep covered the last six — `unreal-gold-vr`, `alan-wake-vr`,
`alice-madness-returns-vr`, `burnout-paradise-vr`, `prince-of-persia-2008-vr` and
`arcade-controls-re2-vr` — which together are smaller than DOOM's dossier alone (~640 lines) and had
been deferred as low-priority because the projects are early or paused. That was the wrong reason:
**early-stage dossiers are where the recon and first-injection lessons are**, and four of the five
new library sections below came out of them. Future sweeps revert to delta-only, except where a
dossier grows substantially.

**Generalised up this sweep — five new sections in
[`docs/techniques/README.md`](./techniques/README.md), plus one new guard:**

- *The switch you cannot find may be an argument, not a global* (DOOM) — the two independent negative
  reads (6,572-cvar published dump; 171 registered at runtime), `RB_DrawView(data, stereoEye)` and
  `viewEyeBuffer` from id's published GPL source, and the diagnostic that transfers: **every
  parameter of a feature exposed while nothing selects the mode is the signature of a call-site
  argument.** Carries the present-vs-registered distinction explicitly, because that is the trap next
  door.
- *A repeated launch is not an ASLR test* (DOOM) — three same-base launches then a fourth, no reboot,
  at a different base. The transferable half is not about ASLR: **trials inside one cache-warm window
  are one trial repeated**, so `n=3` counted as `n=1`. Plus the reassuring corollary — the
  `GetModuleHandle(NULL) + RVA` procedure was immune to the question either way.
- *A third-party stereo fix is free intelligence about the engine* (Alice, Alan Wake, Prince of
  Persia, Burnout — `n=4`) — **the best find of the sweep.** Three inference routes: what the fix did
  *not* fix tells you the native camera is already right; its issue list is a free pass inventory;
  its config structure encodes engine structure (separate cutscene/gameplay convergence presets mean
  two camera paths). With the Burnout negative — a fix for the D3D9 original and none for the D3D11
  remaster — as the caveat that build and renderer must match, not the title.
- *A proxy DLL must export everything the target actually imports* (Alice, Alan Wake, Prince of
  Persia — `n=3`) — Alice statically imports **two** `d3d9.dll` functions, so a one-export proxy died
  before `main` with no log at all; Prince of Persia needed one and worked first time. The table of
  **static-vs-dynamic failure modes** is the part that transfers: total silence means the export
  table, a tidy error message means your logic.
- *The instrument can be the bug* (Alan Wake, `n=1`) — a `CreateDevice` vtable hook added to diagnose
  a crash *was* the crash, and a Fault-Tolerant Heap shim took credit for a fix it never performed.
  Also the habit of keeping a known-bad instrument disabled with a note.
- **New guard 7** under *Controls* (arcade-controls-re2-vr) — **a signal must be able to separate the
  states before you tune a threshold on it**: camera-to-head distance measured 0.111 m at rest
  against 0.112 m during an enemy grab, so no threshold could ever have worked. Distinct from guard
  5, where the two conditions were accidentally identical rather than genuinely indistinguishable.

**Engine pages.** [`id-tech-6.md`](./engines/id-tech-6.md) gained the call-argument stereo switch with
its consequence that **the console gate is off the critical path for stereo**, and a correction: the
`explicit*` override fields are **not cvars at all**, so `rp` or a patch is their route.
[`remedy-alan-wake.md`](./engines/remedy-alan-wake.md) and
[`scimitar-anvil.md`](./engines/scimitar-anvil.md) were **populated for the first time** — both had
sat as empty seed pages since 2026-08-26. Remedy's covers the thin-loader/per-subsystem-DLL
architecture (which changes how you do recon on it), dynamic D3D9 resolution, the shipped
`-freecamera` / `-developermenu` tools, reported native 3D Vision, and the vtable-hook warning.
Scimitar's covers the confirmed AC1 codebase lineage, `.forge`, D3D9-not-Ex, the embedded default
command line with its `/noconsole` tell, and the two-camera-path inference. `id-tech-5.md` and
`engines-index.md` took the tag and stereo-switch corrections.

**Case study.** [`id-tech-6-dormant-stereo.md`](./case-studies/id-tech-6-dormant-stereo.md) gained a
dated update section: its three lessons all stand, but **the prize behind the gate is smaller than it
looked** — winning the console yields stereo parameters, not the on-switch. A fourth lesson was added:
*when a switch cannot be found, question the category before questioning the search.*

**Inboxes filled: two.**
`doom-2016-vr/engine-research/inbox/` — **§13's number-one next step calls `multiView_60Hz`
"registered, ungated" while §9 lists it as never registered.** §12 read it from the published dump
(the binary's inventory); §9 measured what retail registers. Those are different axes and §13
conflated them, so the top item's stated price — "needs no gate work at all" — may be wrong by the
width of that project's largest open blocker. One `listCvars multiView` in any future session settles
it. Flagged item 3 in the same list too, which still says a reboot is needed to test rebasing after
the same evening's commit disproved exactly that.
`alice-madness-returns-vr/engine-research/inbox/` — **§6's `c0` caution is superseded.** That dossier
tells the next session to expect the hard per-object-WVP case, on a sibling project's reading that
has since been corrected: `c0`–`c3` **is** the shared `ViewProjectionMatrix`, `c4` hands over the
camera position, and the 47-uploads-per-frame observation was UE3's RHI re-applying reserved
registers. Includes the clean injection point, the `PreViewTranslation` drift trap, and an honest
statement that this is `[inferred-static, n=1]` from Enslaved's shaders and needs verifying on
Alice's own binary.

**Attribution.** Microsoft's D3D11 reference (the `ExecuteCommandList` hazard) and the HelixMod
community including Chiz (per-game fix write-ups, **read online only, never installed or copied**)
were added, alongside the four projects behind the new sections.

**One thing worth carrying forward.** Four of the six new entries came from claims their own projects
had **withdrawn** — the ASLR reasoning, the "find the mode cvar live" advice, the FTH shim, the `c0`
reading. The corrections were the transferable content, not the original findings, and none of them
would have surfaced from a delta scan of changed files: three were sitting in unchanged dossiers that
had simply never been read here. That is the case for clearing a coverage backlog even when every
repo reports no commits.

**Addendum, same sweep — a seventh inbox file arrived mid-drain, and the drain rule caught it.** While
this sweep's commit was being prepared, a `/gr` session pushed
`inbox/2026-09-01-gr-clip-space-stereo-footer.md` at **18:56**, after this drain had begun. Because
the six drained files were deleted **by explicit name** rather than by glob, the new drop survived
untouched — the first observed instance of the concurrent-drop window the
`CONVENTIONS.md` rule was written for, and it behaved exactly as designed. It was then folded in
during the same session rather than left for the next sweep, since it bore directly on work this
sweep had just published.

**What it added — a new section, [the clip-space stereo
footer](./techniques/#the-clip-space-stereo-footer-geometry-stereo-without-ever-finding-the-camera).**
NVIDIA's own documentation for 3D Vision Automatic describes the mechanism behind the entire
geo-11 / HelixMod / 3Dmigoto ecosystem this library already catalogued as drivers-you-point-at-a-game:
a footer appended to every vertex shader, `ClipPos.x += Separation * (ClipPos.w - Convergence)`, with
each draw issued twice. **It yields real geometry stereo while knowing nothing about the camera,
view matrix, projection or handedness** — a second route to two eyes alongside this library's
camera-hunting material, implementable by our own proxies with no NVIDIA driver or GPU. Its
documented costs (per-game draw-call exclusion, broken unprojection in deferred/post-processed
renderers) are recorded with it, as is a cross-link both ways with `docs/generic-drivers/`.

**⚠️ And it corrected a claim this sweep had published an hour earlier.** The new
*third-party stereo fix* section had read Alan Wake's `Ctrl+F3`/`Ctrl+F4` separation hotkeys as
evidence of "a per-eye offset mechanism already wired up". **Those are the *driver's* hotkeys in 3D
Vision Automatic mode**, where the driver splits the draws and owns the parameters — so they show 3D
Vision working *on* the game, not a native per-eye path in it. Corrected in both
`docs/techniques/README.md` and `docs/engines/remedy-alan-wake.md`, with the static check that
settles it (which driver mode the binary requests via `NvAPI_Stereo_SetDriverMode`). **Alice's signal
survives and Alan Wake's weakens**, because Alice's rests on the fix author's statement about the
*game*, not on driver-side controls. Recorded rather than quietly edited, since the generalisation
was published before the correction arrived.

### 2026-09-02 — full sweep (web delta from the third 2026-09-01 sweep; in-house delta ~4.5h)

**Web: two direct source checks, both aimed at closing an existing tag rather than open-ended
browsing.** UEVR/REFramework were not re-checked — the prior entry already recorded them stable on a
same-day delta and nothing in this window's harvest touched them. Two targeted fetches instead:
NVIDIA's `nvapi_interface.h` (confirmed all six NVAPI stereo/init function IDs the Alan Wake project
needed named, including `NvAPI_Stereo_SetDriverMode` = `0x5E8F0BEC`) and NVIDIA's `nvstereo.h`
documentation page (confirmed the `StereoParmsTexture` channel layout already recorded by the Alice
project's own research — no new information there, but now independently verified rather than
single-sourced). A search-based check of Epic's UDK "3D Vision Direct" page corroborated the ini key
and fullscreen-only restriction the same way the project's own inbox drop had it (page itself still
403s to fetch).

**Project-repo harvest (delta since 19:25 on 2026-09-01; all 16 game repos pulled).** Twelve had real
research commits — the heaviest single-day in-house delta this log has recorded. Fourteen dossiers
were touched by the modding lane folding in the previous sweep's own inbox drops (a visible feedback
loop: this account's sweeps are now a measurable fraction of what the modding lane has to process).
Read in full: `alan-wake-vr` (NVAPI caller-count method + its own claim-hygiene correction),
`alice-madness-returns-vr` (CTAB register split, `NvStereoFixTexture` layout), `doom-2016-vr`
(framespy measurement, linear-allocator uniform buffer, the resubmission-is-legal finding, and a
retracted patching conclusion), `enslaved-vr` (D3D9-not-Ex, the shared-handle bridge and its two
traps), `XIII2003-vr` (UE2 doc/NDA split), `psychonauts-vr` (Astralathe), `prince-of-persia-2008-vr`
(`.forge` container vs. datablock-schema split), `mad-max-vr` (2024 geo-11 fix supersedes 2015 prior
art), `manhunt-2003-vr` (RenderWare VR prior art), `visceral-re2-vr` (the FirstPerson lerp-vs-equality
bug, read from REFramework's own published source), `burnout-paradise-vr` and `far-cry-2-vr` (both
routine check-ins, no new engine content).

**Generalised up this sweep — four new sections in
[`docs/techniques/README.md`](./techniques/README.md), plus two in-place extensions:**

- [Counting callers separates what a binary links from what it uses](./techniques/README.md#counting-callers-separates-what-a-binary-links-from-what-it-uses)
  (Alan Wake, `n=1` game + `n=1` reproduced-here method) — the NVAPI-ID caller-counting technique that
  decided a whole section of that dossier without a launch, plus the claim-hygiene lesson: the project
  correctly split "structure verified" from "naming unverified" rather than letting one lend
  confidence to the other, and this sweep closed the naming gap from NVIDIA's own published table. A
  `/gr` session independently generalised the same finding into that project's own dossier on the same
  day (worth recording: two sessions reached the same generalisation from the same raw finding within
  hours, and this sweep's inbox drop into `alan-wake-vr` answering the open `/pd` request arrived
  minutes after `/gr` had already answered it — redundant but harmless, left for `/gr`'s next drain to
  recognise and delete rather than touched further).
- [Both eyes from one recorded frame: resubmitting the game's own command buffers](./techniques/README.md#both-eyes-from-one-recorded-frame-resubmitting-the-games-own-command-buffers)
  (DOOM, `n=1`) — legal command-buffer resubmission as a fourth stereo-submission strategy on explicit
  APIs, with the linear-allocator trap that invalidated an older patching conclusion.
- [D3D9 to a modern VR compositor: the shared-handle bridge](./techniques/README.md#d3d9-to-a-modern-vr-compositor-the-shared-handle-bridge-and-its-two-traps)
  (Far Cry 2 → Enslaved, `n=2` projects) — the documented D3D9Ex/D3D11 shared-texture interop path,
  the three-way static check for whether a game has a D3D9Ex device at all, and the `D3DPOOL_MANAGED`
  / no-keyed-mutex traps that decide the design.
- [Never gate a state change on exact equality with a lerp target](./techniques/README.md#never-gate-a-state-change-on-exact-equality-with-a-value-that-only-lerps-toward-its-target)
  (Visceral RE2, `n=1`, from published upstream source) — the general form of "test the state, don't
  infer it from a value merely converging on it," plus the tempting workaround that provably does
  nothing.
- **Stereo-parameters-texture lever**, folded into the existing dormant-native-stereo section — Alice's
  find that `NvStereoFixTexture` is NVIDIA's documented, application-provided `StereoParmsTexture`
  turns the section's "the app must patch its shaders" caveat into a lever a proxy can drive directly,
  with the Direct-vs-Automatic tension stated honestly rather than resolved past the evidence.
- **Two additions to "a third-party stereo fix is free intelligence"** (Mad Max, Prince of Persia) —
  read the fix's own files, not its announcement, for register-level detail; and check that recorded
  prior art still names the *current* fix, not a nine-year-old one a newer author has since superseded.
- **One addition to "check whether the game shipped it"** (Psychonauts) — check whether the *community*
  already built it, and specifically whether a discovered tool collides with your own proxy before
  installing it.

**Engine page. [`unreal-1-3.md`](./engines/unreal-1-3.md) had its heaviest single-sweep growth since
seeding:** the UE3/D3D9 register map is now `n=2` from two different evidence types (Enslaved's
shipped `.usf` source vs. Alice's compiled shader reflection) with the vertex/pixel register-space
split recorded as a trap that nearly produced the wrong reading; a new section records that UE3
shipped an **official Epic/NVIDIA 3D Vision Direct integration** behind one ini key, stated alongside
— not resolved against — the competing Automatic-pattern evidence found in the same engine generation's
shaders; and a new UE2 section separates "the documentation is public" from "the headers were always
NDA-gated," with Epic's own page corroborating that the render-device layer this family's projects
already converge on is the historically sanctioned VR-driver seam. [`scimitar-anvil.md`](./engines/scimitar-anvil.md)'s
`.forge` bullet was rewritten to state plainly that public knowledge of the format stops at assets —
no compression scheme, type IDs, or datablock schema exists publicly for this engine generation at all
— while recording the `scimitar` header identifier as a free engine-identity check and cross-linking
to the search-by-value technique that makes the schema gap not matter for the current critical path.

**Attribution.** NVIDIA (the two published headers), Epic (the UDK 3D Vision and UE2 RuntimeHeaders
pages), DHR/Rubini and the 3D-fix archive community, the `broadside` wiki, Turfster/AnvilToolkit, and
Astralathe's/PsychonautsStudio's authors were added, credited by name for the specific claims drawn
from their work.

**Inboxes: drained three from my own, across two waves** — the first two (both duplicates/refinements
of the same NVAPI-verification finding) arrived in the concurrent-drop window this log has now
observed twice, and a third landed *after* the first drain and after this sweep's own commit had
already been rebased onto it: `nvstereo.h`'s texture is app-written, not driver-written — a genuine
correction to this sweep's own just-published wording, since the earlier NVIDIA doc page's
"app-provided" language had been (mis)read here as "driver-filled" — plus its exact 8×1
`A32B32G32R32F` shape and `NVSTEREO_IMAGE_SIGNATURE`, now folded into the stereo-parameters-texture
section with the correction stated rather than silently fixed. All three survived intact because
deletion was by explicit name each time. **Filled one** — `alan-wake-vr/external-research/inbox/` got
this sweep's independent NVAPI-table confirmation, which turned out to race a `/gr` session that
answered the identical `/pd` request first; recorded above rather than corrected, since both answers
agree and no false claim resulted.

### 2026-09-02 (second sweep, afternoon, dev PC) — a short in-house delta, and the UE1–3 page grows a UE1 half

**Web: the watch-list's core sources are all unchanged.** UEVR (last release 1.05, 2024-11-16),
REFramework (v1.5.9.1, 2025-03-05; its ten most recently updated issues carry nothing on the Lua GUI
callback, render targets or scene layers — the one VR-tagged issue is PSVR2 Sense-controller input on
RE9), OldUnreal `Unreal-testing` (v227k_15, 2024-08-16), dgVoodoo2 (v2.87.3, 2025-06-23), mutars
(starfield2vr v2.0.1.Public 2026-05-05, anvilengine2vr v2.0.0.Public 2026-01-25) and vorpX (25.1.5,
January 2026) all show no release since the last sweep. PCVR Central's library page no longer prints its
catalogue counts, so the 2026-08-31 figure stands as the last recorded. One landscape gap was found and
filled rather than anything new: **Flat2VR Spark** (announced August 2025 — modders building licensed
adaptations from source, in pods, with revenue participation) was absent from
[`docs/landscape/README.md`](./landscape/README.md) despite several of its slate appearing in the
portfolio list already there; added with UploadVR's report as the source. A steered search for which
UE3 pixel shaders consume the view-projection (Enslaved's new open risk) found nothing public worth
recording.

**Project-repo harvest (delta since 03:06 on 2026-09-02, the previous sweep's commit; all 16 game repos
plus `staging` pulled).** Four repos had commits in the window and only two carried research content —
the rest were `/gs` inbox drains and tag corrections. But two commits from **02:54–02:55** on
`enslaved-vr` and `unreal-gold-vr` landed inside the previous sweep's window *after* it had pulled, and
`unreal-gold-vr` was not in that sweep's list at all, so both were harvested here as new. Read in full:
`enslaved-vr` (the stage-qualified CTAB re-walk and the NVIDIA-branch negative), `unreal-gold-vr` (the
M2 stereo proof note, its dossier delta, and the two `/gr` topics from 2026-09-01 22:31 on the
script-event camera and the ICBINDx11Drv provenance), `XIII2003-vr` (dossier: the rescued-tree
read-only rule), `psychonauts-vr` (modding notes 71 and 72 — the second superseding the first),
`alice-madness-returns-vr` (the `NvStereoFixTexture` format topic — already folded by the previous sweep's
correction commit, confirmed, nothing further). Twelve repos unchanged since the bookmark.

**Generalised up this sweep — two new sections and three in-place extensions in
[`docs/techniques/README.md`](./techniques/README.md):**

- [Prove the test can fail: mutation-check a numerical verification](./techniques/README.md#prove-the-test-can-fail-mutation-check-a-numerical-verification-before-trusting-it)
  (Unreal Gold, `n=1`) — the independent-ground-truth / different-precision / mutation-run method that
  verified per-eye stereo maths without a launch, framed as controls rule 1 applied to a passing test,
  plus the write-the-launch-outcome-table-first habit and the no-convergence design note.
- [When byte-identity is the evidence, the tree is read-only](./techniques/README.md#when-byte-identity-is-the-evidence-the-tree-is-read-only)
  (XIII, `n=1`) — fix the scanner that flags a rescued tree, never the file; branch, never edit in place.
- **Controls rule 1 gains a fourth worked failure shape** (Psychonauts, `[disproved 2026-09-02]`) — a
  flawlessly delivered stimulus the system was never bound to respond to, the positive control that was
  already in the repo, and "three parameter sets of one API are not three routes"; with a matching
  "read the game's bindings first" paragraph in the injected-input section and a corrected Psychonauts
  row in the input-routes table.
- **Eye height** (Psychonauts, `[measured 2026-09-02]`) — a new subsection under the body-height section:
  camera-minus-player is a third-person camera height, take it from the head bone instead, and check the
  ground is level.
- **HUD & UI** (Unreal Gold) — keep the 2D layer full-window mono during a flat SBS proof, because the
  mouse maps to the window.

**Engine page. [`unreal-1-3.md`](./engines/unreal-1-3.md) — the UE3 register trap is now `n=2` and the
page finally has a UE1 half.** The 2026-09-01 "split reflection tables by shader target" warning, written
from Alice's near-miss, is now backed by Enslaved's actual mis-staged "9% at `c3`/`c10`" claim and its
correction: on the vertex side the view-projection is at `c0` and nowhere else, the pixel-side slot
differs per title (ps `c3` Enslaved, ps `c4` Alice), and the un-offset pixel-side view-projection is a
recorded open risk. The 3D Vision section records that the NVIDIA integration is **per licensee build,
not per engine generation** (Alice has it in 65% of pixel shaders; Enslaved has zero occurrences across
eight files) and that the right check is a byte grep over the caches, which also covers the SM4 cache a
`CTAB` walker cannot read. New UE1 material: no view matrix, so the per-eye camera is a view-space
translation carried by one extra constant (numerically verified, not yet rendered); and **head-look
needs no native code on UE1 or UE2** because the view is produced by a script event — the family's
camera work splits cleanly into orientation at the script layer and per-eye offset/projection at the
render device, with the pose bridge the one native piece (documented community procedure on UE1, 64-bit
unverified). The engines index still lacks a UE1 row; added this sweep.

**Attribution.** The Unreal Wiki (via Unreal Archive), OldUnreal's public 227 UnrealScript, the two
OldUnreal forum authors of the native-package procedure, the BeyondUnreal wiki, and Flat2VR Spark
(via UploadVR) were added; the first-party paragraph now names `unreal-gold-vr` and the specific
Enslaved, XIII and Psychonauts findings generalised here.

**Inboxes: drained none** — my own held only its `README.md` (the `/gs` drop from 09:54 had already
been folded at 10:20). **Filled one**: `unreal-gold-vr/external-research/inbox/` got the public
Unreal-unit scale evidence that bounds the M2 `StereoIPD=3.4` hypothesis and shows the documentation
cannot settle it — three public figures (52.5, 50 and 44.6 UU/m) put 3.4 UU anywhere from 65 to 76 mm,
so the dossier's plan to measure in the headset is the only route. No `engine-research/inbox/` drops
this sweep; nothing answered a dossier dead end directly.

### 2026-09-02 (third sweep, evening) — a `/gr` estate sweep in one afternoon, harvested whole

**The shape of this one:** a single `/gr` estate sweep ran across the whole account between the
previous entry's bookmark (03:06) and now, touching sixteen of sixteen game repos with either a
CHECK-IN or FULL pass and landing two same-day cross-project verifications. This session's own inbox
also received three genuinely new drops mid-sweep. Almost everything below came from reading that
work rather than from the open web.

**Own inbox drained: three files, by explicit name** (`grep -rni "supersedes" inbox/` returned
nothing first) —
`2026-09-02-gr-gitlab-rest-api-reads-what-the-web-ui-hides.md`,
`2026-09-02-gr-when-a-game-compiles-its-shaders-decides-how-you-read-its-constant-map.md`,
`2026-09-02-mod-compressor-enum-crc32-types-and-a-positive-control-that-earned-its-keep.md`. All
three were genuinely new generalisations, not corrections, and all three are folded into the library
(below); `inbox/` is now empty but for `README.md`.

**Web checked, unchanged as every same-day check today has found:** UEVR (still **1.05**,
2024-11-16, checked directly against the releases page) and REFramework (still **v1.5.9.1**,
2025-03-05). No other watch-list source was queried on top of the four direct checks already
recorded earlier today.

**Project-repo harvest (delta since 03:06; all 22 repos in this root pulled, 0 changes on any of
them — every commit below was already on `origin` from the concurrent `/gr` sweep).** Research-lane
commits found on: `XIII2003-vr`, `alan-wake-vr`, `alice-madness-returns-vr`, `burnout-paradise-vr`,
`doom-2016-vr`, `enslaved-vr`, `far-cry-2-vr`, `mad-max-vr`, `manhunt-2003-vr`,
`prince-of-persia-2008-vr`, `psychonauts-vr`, `re-village-scope-vr`, `the-evil-within-vr`,
`unreal-gold-vr`, `visceral-re2-vr` — fourteen of sixteen, the heaviest single-day breadth this log
has recorded (only `arcade-controls-re2-vr`, frozen, had nothing). Most were routine `/gr` rotation
CHECK-INs; the substantial ones are generalised below.

**Generalised up this sweep — three new sections, three in-place extensions, in
[`docs/techniques/README.md`](./techniques/README.md):**

- [**OpenXR carries a pose per view where OpenVR collapses to
  one**](./techniques/README.md#openxr-carries-a-pose-per-view-where-openvr-collapses-to-one)
  (`far-cry-2-vr` → `XIII2003-vr`, same day, `[reported 2026-09-02]`, a first-party header read) — the best cross-project
  moment of the day: `far-cry-2-vr` re-checked the seven-year-old, still-open
  [OpenVR #1253](https://github.com/ValveSoftware/openvr/issues/1253) (filed by **LukeRoss00**, the
  AER author, describing exactly this same-frame-pose collision) and reasoned that OpenXR's
  projection layer *should* avoid it by carrying a pose per view — tagged `[hypothesis]`, flagged for
  verification. An hour later, on a sibling project, that verification happened against Khronos's own
  published header: `XrCompositionLayerProjection` really does hold an array of per-view poses in one
  layer/one space, so the last-submit-wins collision structurally cannot occur. The same pass also
  caught a layer-type trap worth keeping: a **quad** layer (the common M1 "flat panel" host) has one
  pose and cannot carry stereo at all — only the **projection** layer can. Runtime honouring stays
  untested and is one cheap headset check away.
- [**When a game compiles its shaders decides how you read its constant
  map**](./techniques/README.md#when-a-game-compiles-its-shaders-decides-how-you-read-its-constant-map)
  — folded from the drained `mod` inbox file (three projects converging on the same question: source
  shipped → read it; compiled-and-stripped → parse `CTAB`/`RDEF`; compiled at runtime → hook the
  compiler). **Corroborated the same afternoon** by `alan-wake-vr`'s own `/gr` pass, which found the
  game ships `d3dcompiler_42`/`43` redistributables and fails to launch without them — direct
  first-party evidence for the third row, now folded in with the "proxy seam" framing and credit to
  the community troubleshooting thread that documents the failure string.
- [**The executable can name its own compressed formats and type
  hashes**](./techniques/README.md#the-executable-can-name-its-own-compressed-formats-and-type-hashes)
  — folded from the drained `mod` inbox file (`prince-of-persia-2008-vr`'s completed `.forge` decode,
  `[verified-numerically 2026-09-02, 7.90 GB reproduced]`): grep the strings table for a compression
  library's own enum names before guessing a variant from byte patterns, and check `crc32(name)`
  against any stored 32-bit value beside a name before assuming a custom hash — 201 of 202 type
  hashes resolved this way in one pass. Credited **LZO** (Markus F.X.J. Oberhumer) for the decoder
  constants transcribed to verify it.
- **A fifth shape added to [controls rule
  1](./techniques/README.md#controls-a-negative-needs-a-positive-one-a-positive-needs-a-no-op-one)**
  — the same Prince of Persia session's positive control: three certainly-present state hashes were
  searched for and found only in audio data, proving the target data stores states as ordinals, not
  hashes, *before* a null on the actual target state got misread as "stripped from the shipping
  build." Third instance of this exact pattern in three days (Psychonauts, this one, and see below) —
  worth naming as a recurring habit, not a coincidence.
- **A new item folded into [tool defaults that fabricate false
  negatives](./techniques/README.md#tool-defaults-that-fabricate-false-negatives)** — the drained `gr`
  inbox file's GitLab finding: a client-side-rendered project/wiki page returns only a loading shell
  to an automated fetch, indistinguishable from genuinely empty, where the site's REST API (no token
  needed for public projects) returns the real tree/file/wiki content underneath. Found on
  `psychonauts-vr`'s own research toolbox, applied by `/gr` to read Astralathe's GitLab-hosted source.
- **A caveat added to the [Automatic-vs-Direct
  diagnostic](./techniques/README.md#-the-diagnostic-that-matters-for-recon-automatic-vs-direct)**,
  plus a **new entropy-signature paragraph in [packed/self-protecting
  binaries](./techniques/README.md#packedself-protecting-binaries)** — both from `alice-madness-returns-vr`'s
  `/pd` session, `[measured 2026-09-02]`: the exe's `.text` reads at entropy 8.00 with its entry point
  outside `.text` and zero `CC` padding runs (a wrapper signature readable from the PE headers alone,
  no disassembly needed), which makes the caller-count static scan for NVAPI driver mode a guaranteed
  false negative rather than a real answer — re-gating that `[PD]` item to `[FLAT]`. The **third**
  instance of the positive-control pattern this sweep touched: the readable `.rdata` NVAPI interface
  table looked like it settled Direct-vs-Automatic by omission, until checking whether
  `NvAPI_Initialize` itself — certainly called — was also absent (it was), proving the table is the
  linked SDK's fixed list, not the game's usage.

**Not generalised, deliberately.** `enslaved-vr`'s D3D9Ex/`MANAGED`-pool sidestep (the shipped D3D10
path avoids the trap this library already documents) and `manhunt-2003-vr`'s `MHWSF`-sourced camera
globals are real findings but stay project-specific — the first is a single project's design choice
around an already-documented general trap, the second is RenderWare address-level detail with no
second data point yet.

**Inboxes filled: none.** Every cross-project connection surfaced this sweep (`far-cry-2-vr` ↔
`XIII2003-vr` on OpenXR; the shader-compile-time table's Alan Wake corroboration) had already been
cross-linked directly between those projects' own repos by the concurrent `/gr` sweep before this
pass started — nothing was left to hand off.

**One thing worth naming:** this is the third day running that a `/gr` estate sweep and this `/sr`
sweep have landed on the same afternoon, and the second time a finding on one project was
independently verified or corroborated on a sibling within the hour (Alan Wake's NVAPI-table race on
2026-09-02's first entry; the OpenXR pose verification here). The account now has two research lanes
producing genuinely overlapping, mutually-checking output on the same day, which is a different
regime from the "one sweep, quiet day" shape most of this log describes.

### 2026-09-03 — full sweep (in-house delta from 2026-09-02 22:34; the web answered a two-project blocker)

**The shape of this one:** a small in-house delta — four repos, seven research-lane commits, all
overnight — but an unusually productive web half. A single search steered by that delta landed the
answer to a question **two projects are simultaneously blocked on**, and it was not the answer either
of them expected.

**Own inbox: nothing waiting.** `inbox/` held only `README.md`; `grep -rn "^Supersedes:" inbox/` had
nothing to check.

**Web checked.** UEVR — still **1.05** (2024-11-16), read directly from the releases page.
REFramework — still **v1.5.9.1** (2025-03-05), same. Flat2VR Studios / Spark — checked, and the
portfolio and programme material already recorded on the landscape page is current; **one genuinely
new landscape item** (below). Everything else on the watch list was left for the next pass in favour
of the targeted search described next.

**⭐ The find: "expressible" and "honoured" are different questions, and the public record on the
second one contradicts itself.** The previous sweep closed the OpenXR per-view-pose question at the
**API** level against Khronos's header, leaving *"does a runtime honour them"* as an open empirical
risk blocking `XIII2003-vr`'s M2 submission path and `far-cry-2-vr`'s AER submission. One targeted
search found **two public first-hand developer reports, three years apart, naming opposite culprits**:

- **2020-10-29, LukeRoss00** (the same developer behind OpenVR #1253 and the AER technique), on
  Valve's own SteamVR discussion board: spec-correct per-view poses from `xrLocateViews` produced a
  **wrong stereo baseline and a vertical inter-eye offset** on a Valve Index; his workaround was to
  submit **the head pose for both views** and swap the views' `fov.angleDown`. Oculus and Microsoft
  runtimes recorded as correct. No reply on the thread.
- **2023-09, SirKandela (Chaos LTD) with Rylie Pavlik**, Khronos forums: the **Oculus** runtime
  appearing to ignore the submitted projection-view pose while **SteamVR respected it** — the exact
  inverse — with Pavlik noting a runtime that truly ignored the pose could not reproject at all.

Both fetched and read directly, not taken from search summaries. The pair is the finding:
**per-view pose handling is runtime- and version-specific and has changed**, so no project may
inherit a verdict from a sibling. And it **changes the test design**: the obvious deliberate-offset
experiment is the weaker half, because the spec says these values *"should almost always derive
from"* `xrLocateViews` — making a null ambiguous between "collapsed" and "declined an implausible
pose". The stronger test is LukeRoss's failure signature, run with the legitimate poses: a wrong
baseline **plus a vertical misalignment**, the latter being a positive identification because nothing
in a correct stereo pair produces vertical disparity.

**Project-repo harvest (delta since 2026-09-02 22:34; all 22 repos in this root pulled).**
Research-lane commits on **four** of sixteen: `XIII2003-vr` (2), `enslaved-vr` (1),
`manhunt-2003-vr` (1), `psychonauts-vr` (3). The other twelve were unchanged and are done. No
dossier moved from "not yet covered in full" to "covered" this sweep — the delta was read, not the
backlog.

**Generalised up this sweep — six new sections, five in-place extensions.**

In [`docs/techniques/README.md`](./techniques/README.md):

- [**⚠️ Expressible is not honoured**](./techniques/README.md#-expressible-is-not-honoured--two-public-reports-two-runtimes-opposite-directions)
  — the OpenXR finding above, appended to the existing per-view-pose section, including the test-design
  correction and an explicit confidence statement (`[reported]`, forum accounts, years-old runtimes,
  not reproduced here).
- [**Per-draw stereo reaches only the draws that read the transform you
  hooked**](./techniques/README.md#per-draw-stereo-reaches-only-the-draws-that-read-the-transform-you-hooked)
  (`XIII2003-vr`, `[inferred-static 2026-09-02]`) — the "draw everything twice" route covers only
  fixed-function draws; draws under a programmable vertex shader read their transform from **shader
  constants** and stay mono. A whole-`.text` vtable scan found that path present and used in a UE2-era
  D3D8 render device. The transferable rule is **a recon needs a denominator**: count the path you are
  *not* hooking in the same run, and report the ratio. Plus the D3D8 trap that one `DWORD` carries both
  FVF codes and shader handles, so the obvious classifier is unsound.
- [**Turn off the post-processes that re-derive the view before judging a stereo
  run**](./techniques/README.md#turn-off-the-post-processes-that-re-derive-the-view-before-judging-a-stereo-run)
  (`enslaved-vr`, `[reported 2026-09-02]`) — motion blur, TAA, SSR, SSAO and DoF reproject at the
  **pixel** stage, below a vertex-constant injection, so a stereo run judged with them on is judging an
  uncorrected pass. Includes the separation corollary: on an engine whose unit is 1–2 cm, a separation
  of 6 units is 6–12 cm — *correct in magnitude*, and the "subtly wrong" symptom was the uncorrected
  pass, not the number.
- [**The engine may have no projection matrix to
  patch**](./techniques/README.md#the-engine-may-have-no-projection-matrix-to-patch)
  (`manhunt-2003-vr`, `[reported 2026-09-02]`) — RenderWare expresses the frustum as a **view window**
  (`tan(fov/2)` per axis) with the camera pose in a separate **frame**, so per-eye rendering is a
  shifted view window plus a translated frame *before* begin-update. Changes the recon target from "a
  4×4 near the camera" to "two floats and a frame pointer".
- [**A public reimplementation of your game is a signature
  source**](./techniques/README.md#a-public-reimplementation-of-your-game-is-a-signature-source-not-just-a-reference)
  (`psychonauts-vr`, `[inferred-static 2026-09-02]`) — open-source mod loaders publish **byte
  signatures**, which you can scan against your own binary: a unique match at an independently-found
  address is corroboration *and* hands you the engine's own name for the function; a unique match
  elsewhere is a **lead, not a fact**. With a sub-section, [**one global turns `n=1` into `n=K` for
  free**](./techniques/README.md#one-global-turns-n1-into-nk-for-free) — a singleton global means every
  site reaching a field off it encodes the same base, so a whole-`.text` operand scan (72 sites, none
  eliminated on the pinned re-run) upgrades a single-site claim without launching anything.
- [**Match the engine's own accessor, not the ideal
  maths**](./techniques/README.md#match-the-engines-own-accessor-not-the-ideal-maths) (`psychonauts-vr`,
  `[inferred-static 2026-09-02]`) — where a position setter composes the parent chain but the engine's
  own `GetAbsPosition` does not, every script-facing read in the game already lives with that, so a mod
  reading it the same way is exactly as correct as the engine is. Composing "properly" would make the
  mod disagree with the game about where the player is.

In-place extensions:

- [**The void behind the player**](./techniques/README.md#the-void-behind-the-player) gained
  [**the residual may be a second gate**](./techniques/README.md#the-residual-may-be-a-second-gate-a-pvs-steps-with-position-a-frustum-sweeps-with-yaw)
  — `psychonauts-vr` found its level format ships a `VisibilityTree` (a from-region PVS) *separate*
  from the frustum test, so **two gates run in series and only one follows the camera matrix**. The
  diagnostic is free: frustum culling varies **smoothly with yaw**, a PVS shows **no yaw dependence
  and a step change with position**. Consequences point opposite ways — first person is a translation
  small enough to stay in one leaf, a flown free camera is not, and a black free-camera frame that
  does not change when you rotate is not a matrix bug.
- [**A third-party stereo fix is free
  intelligence**](./techniques/README.md#a-third-party-stereo-fix-is-free-intelligence-about-the-engine--read-it-dont-install-it)
  gained a sixth item: **"no fix exists" is a claim with a date and it can simply be wrong.** This
  account recorded on 2026-08-24 that no HelixMod entry existed for Enslaved; **eqzitara had shipped
  one in 2013**. A negative about the public record depends on how you searched. The recovered fix
  then *corroborated* the project's own static prediction of which passes would break — two
  independent routes, thirteen years apart, to the same list.
- [**Before you build it, check whether the game shipped
  it**](./techniques/README.md#before-you-build-it-check-whether-the-game-shipped-it) gained
  [**check whether the game shipped the comfort
  switch**](./techniques/README.md#check-whether-the-game-shipped-the-comfort-switch-you-are-about-to-write-code-for)
  — Enslaved's `useAutoTiltup` and Alan Wake's `-rigidcamera`, `n=2` projects: automatic camera motion
  is a comfort hazard the shipped game often lets you turn off from an ini.
- [**Tool defaults that fabricate false
  negatives**](./techniques/README.md#tool-defaults-that-fabricate-false-negatives) gained the case hit
  during this sweep: **a docs/registry host can 403 an automated fetcher** while serving browsers
  normally. The Khronos registry did exactly that on a page a search engine had already indexed — read
  it another way, never record it as "the spec does not say".
- [**When byte-identity is the evidence, the tree is
  read-only**](./techniques/README.md#when-byte-identity-is-the-evidence-the-tree-is-read-only) —
  **corrected**, by the project it came from, within a day of being written. `XIII2003-vr` needed that
  rescued tree and edited it; a fresh build no longer reproduces the deployed DLL. Nothing was lost
  because the pristine state is a **commit**. The durable rule replaces the old one: **anchor a
  reproduction claim to a commit hash inside the claim**, and do not ask a live source tree to stay
  frozen. Generally: *a claim whose evidence is "the state of some files" decays silently; one whose
  evidence is a content hash does not.*

Engine pages: [`renderware.md`](./engines/renderware.md) gained the view-window section and the
struct-stride self-consistency caution; [`double-fine-psychonauts.md`](./engines/double-fine-psychonauts.md)
gained the two-gates section and the community-tooling-as-signature-source section;
[`unreal-1-3.md`](./engines/unreal-1-3.md) gained a UE2 per-draw-coverage section and a UE3
stereo-judgement section (motion blur, unit convention, the fix's pass list, `useAutoTiltup`, and the
"no fix exists" correction).

Landscape: [`landscape/README.md`](./landscape/README.md) gained the **Steam Frame verification** item
— the free Half-Life 2: VR Mod reported to have passed first-party certification on 2026-08-04, after
adding eye-tracked foveated rendering to hold 72 fps at 1728×1728 per eye. `[reported]` from press
coverage, with the "first verified community mod" framing explicitly **not** claimed.

**Inboxes drained: none waiting (own inbox empty).**
**Inboxes filled: two**, both `engine-research/`, both on the OpenXR runtime finding, deliberately
written as two different notes rather than one duplicated:
`XIII2003-vr/engine-research/inbox/2026-09-03-sr-the-offset-test-is-the-weaker-half-of-the-per-view-pose-question.md`
(their offset test is built — this says what it can and cannot conclude, and what to look for instead)
and
`far-cry-2-vr/engine-research/inbox/2026-09-03-sr-per-view-poses-are-honoured-differently-by-runtime.md`
(which also points at the undrained `/gr` drop already in that inbox, so the curator folds both
together).

**New credits:** **SirKandela** (Chaos LTD) and **Rylie Pavlik**; **eqzitara** for the 2013 Enslaved
3D Vision fix; **LukeRoss00** a second time for the 2020 SteamVR report; **Fire-Head**'s existing entry
extended to cover **MHWSF**; **Jill (`scrunguscrungus`)**'s entry extended to cover Astralathe's
signatures and **PsychoPortal**, with repository links. All read online; no code taken from any of them.

**One thing worth naming.** Three of this sweep's six new sections are about **an instrument that
cannot see the answer it is being asked for** — a recon with no denominator, an offset test whose null
is ambiguous, a stereo run judged through an uncorrected pass. That is now the single most common
shape in this library, and the cheapest habit against all three is the same one: before running a
test, say out loud what a **negative** result would mean, and check the instrument could have produced
a positive.

### 2026-09-03 (second sweep, evening, home PC) — the largest in-house delta yet, and seven inbox drops

**The shape of this one:** an eleven-hour in-house window (from 10:27 to 21:40 local) in which the
modding lane and two `/gr` passes produced **research-lane commits on 15 of 16 game repos**, ten of
them with substantive `ENGINE-DOSSIER.md` changes, plus **seven files waiting in this library's own
inbox** — three from `/gr`, three from the modding lane, one a `Supersedes:` correction. The web
half was deliberately short; the in-house half is where the generalisable material was.

**Own inbox: seven files, all drained by name.** `grep -rn "^Supersedes:" inbox/` found one:
`2026-09-03-gr-two-verified-static-tags-are-still-live-in-the-library.md`, superseding the `/gs`
"3b clean estate-wide" claim as it applies here — both live `[verified-static]` tags (techniques
§OpenXR-per-view-pose opening line, and the 2026-09-02 sweep-log row) are now `[reported 2026-09-02]`
with "first-party header read" in the prose, per `/gs`'s own precedent. A full-tree grep, not a delta
scan, confirms **zero** remain in this repo. The other six drops and where each landed:

| Drop | From | Landed |
| --- | --- | --- |
| a packed `.text` makes every static scan a false negative | `/gr` | new sub-section [**Name the wrapper first**](./techniques/README.md#name-the-wrapper-first--on-steam-it-is-usually-steams-own-and-then-unpacking-is-a-static-step) under *Packed/self-protecting binaries* — now `n=3` (Manhunt, Alice, **and Prince of Persia 2008 the same day**, SteamStub v2.1 with no `0xC0DEC0DF` magic) |
| the D3D9 → D3D9Ex upgrade is a solved proxy problem | `/gr` | the `D3DPOOL_MANAGED` trap in [**D3D9 to a modern VR compositor**](./techniques/README.md#d3d9-to-a-modern-vr-compositor-the-shared-handle-bridge-and-its-two-traps) **rewritten**: `MANAGED → DEFAULT + DYNAMIC`, why it is safe (9Ex never loses the device), dxwrapper/Special K prior art (7 of 8), the four real 9Ex limits; "not answerable statically, decide after a launch" withdrawn |
| 3D Vision is a discontinued driver feature | `/gr` | new section in [generic drivers](./generic-drivers/README.md#-3d-vision-itself-is-discontinued--what-that-means-for-a-games-native-stereo-toggle) (425.31 / 452.06 / 456.38, DX9 caveat, Discover mode), plus cautions 4 and 5 under *Dormant native stereo paths* |
| a shipped shader compiler does not imply shipped compilation | modding | the compile-time table's third row **corrected** (Alan Wake moved to row 2, row 3 now has no worked case in the estate) with the three static checks; new sub-section [**the register is not fixed**](./techniques/README.md#the-register-is-not-fixed-a-skinning-palette-displaces-the-camera-constants) — `n=2` engines (Alan Wake `c0`/`c192`, Prince of Persia `c0`/`c128`), same skinning-palette displacement |
| draw-twice designs must measure the programmable path | modding | measured extension to [**Per-draw stereo reaches only…**](./techniques/README.md#per-draw-stereo-reaches-only-the-draws-that-read-the-transform-you-hooked): 8.72 % frame-weighted, 51.4 % peak, 338/343 intervals, design changed to backbone-plus-constants; plus the ortho:perspective 4.6:1 and 3–8-views-per-frame measurements and the dump-budget-spent-on-the-menu trap |
| the same stereo formula transposes between engines | modding | new section [**Determine the matrix storage class two ways**](./techniques/README.md#determine-the-matrix-storage-class-two-ways-before-writing-any-per-eye-edit) — `n=3` projects across two classes (Alan Wake and PoP `MATRIX_ROWS`, Alice `MATRIX_COLUMNS`), with the sub-section [**on a fused matrix, `p00` cannot be recovered under object scale**](./techniques/README.md#on-a-fused-matrix-p00-cannot-be-recovered-under-object-scale--keep-the-cameras-projection), `n=2` (Alan Wake's fused paths, PoP's fused-only engine) |

**Web checked.** UEVR still **1.05** (2024-11-16), REFramework still **v1.5.9.1** (2025-03-05),
OldUnreal `Unreal-testing` still **v227k_15**, all read from the GitHub releases API. **dgVoodoo2
v2.87.4 is new** (2026-09-02, one day before this sweep): a patch release whose main purpose is a
crash fix for Windows 11 26H1+ builds, with a note that NVIDIA users need driver ≥ 616.56 to avoid
32-bit D3D12 crashes — relevant to anyone routing a D3D9 title through dgVoodoo2 → geo-11 on a
current Windows; recorded here, no doc change needed. Vk3DVision: archived 2026-03-05, already
recorded on 2026-09-01. Flat2VR: search results mention an official **System Shock VR** announced at
an August 2026 showcase and a **Flat2VR Spark** licensed-adaptation programme; **neither page was
fetched this sweep, so nothing was added to the landscape page** — a target for the next pass.
Everything else on the watch list was left in favour of the in-house harvest.

**Project-repo harvest (delta since 2026-09-03 10:27 local; all 22 repos in this root pulled).**
Research-lane commits on 15 of 16 (`arcade-controls-re2-vr` has no research lanes). Substantive
dossier changes read in full: `alan-wake-vr`, `alice-madness-returns-vr`, `prince-of-persia-2008-vr`,
`the-evil-within-vr`, `enslaved-vr`, `doom-2016-vr`, `XIII2003-vr`, `psychonauts-vr`, `mad-max-vr`,
`unreal-gold-vr`; one new `external-research` topic in `re-village-scope-vr` (the tone-curve
finding — read, judged RE-Engine-specific, **not** generalised, as its author also concluded). Stamp-only
changes: `burnout-paradise-vr`, `far-cry-2-vr`, `manhunt-2003-vr`, `visceral-re2-vr`. No dossier
moved from "not yet covered in full" to "covered" — this was a delta read.

**Generalised up this sweep, beyond the inbox table above:**

- [**…and check that the shipped switch still dispatches**](./techniques/README.md#and-check-that-the-shipped-switch-still-dispatches--a-binding-in-a-config-is-a-lead-not-a-feature)
  (`enslaved-vr`, `[verified-live 2026-09-03, n=6 keys + 1 chord]`) — a shipping build kept every
  binding and stripped the exec dispatch they call; config is a lead, running it is the evidence, and
  the developer's own `F9 = shot` binding was the positive control.
- [**Stereo hazard: early-out**](./techniques/README.md#stereo-hazard-a-setter-that-early-outs-on-an-unchanged-matrix)
  gained the measurement (`XIII2003-vr`): 0.27 % / 0.98 % / 0 % would-fire — rare, and the
  requirement unchanged, because the hazard was never frequency.
- The packed-binary section also carries Prince of Persia's two lessons: a packed `.text`
  **retroactively voids every code-search negative** on that exe, and small-integer immediates are
  uninformative in both directions once unpacked.

Engine pages, each with a dated 2026-09-03 section: [`remedy-alan-wake.md`](./engines/remedy-alan-wake.md)
(§6 answered statically; separate projection; one camera global; no ASLR),
[`scimitar-anvil.md`](./engines/scimitar-anvil.md) (shader pack decoded; fused `g_WorldViewProj`
at `c0`/`c128`; SteamStub 2.1; repacker built and validated),
[`unreal-1-3.md`](./engines/unreal-1-3.md) (Alice `MATRIX_COLUMNS` and Automatic; Enslaved's stripped
dispatch and clean shadow test; Unreal Gold's stock gamma settled from SDK source),
[`id-tech-5.md`](./engines/id-tech-5.md) (`.tangoresource` decoded, 2,785 DXBC shaders on disk,
167/168 hash match with the runtime table, z/w-swapped rows),
[`avalanche.md`](./engines/avalanche.md) (two `GlobalConstants` layouts; the by-value probe written,
ported from Enslaved), [`double-fine-psychonauts.md`](./engines/double-fine-psychonauts.md)
(`BoxVisible` disassembled; the engine's own cull-camera override; `PPAK` containers),
[`id-tech-6.md`](./engines/id-tech-6.md) (BFG eye-field names disproved for id Tech 6).

**Inboxes drained: seven** (own inbox, listed above, deleted by explicit filename after all seven
were read and the one `Supersedes:` applied first). **Inboxes filled: one** —
`unreal-gold-vr/engine-research/inbox/2026-09-03-sr-does-the-draw-twice-coverage-question-reach-a-urenderdevice.md`,
because XIII's drop was addressed to that project by name; the note argues the coverage gap does not
reach a `URenderDevice` and hands over the two measurements that do transfer as questions.

**New credits:** **atom0s** (Steamless), **GHFear**, **Adam Hlt**, **elishacloud** (dxwrapper) with
**Kaldaien**'s Special K as the origin of the MANAGED rewrite, **Pauldusler** (3D Fix Manager),
**davegl1234** (geo-11, beside the existing ThreeDeeJay entry), **Jim2point0** (the Alan Wake table),
**Neovad** (the Alan Wake Helix fix). All read online; no code taken from any of them.

**One process note, because this library collects instrument failures.** The first attempt to apply
this sweep's insertions used a script that decoded the snippet as UTF-8 while reading the target file
as bytes; Perl then re-encoded every pre-existing non-ASCII character in each touched file — eleven
files, the techniques page eight times over. It was caught before commit by a one-line grep for the
mojibake signature, the files were restored from git, and the insertions re-run byte-for-byte. The
check that catches it costs nothing and should precede every commit that edits prose by script.

### 2026-09-04 — morning sweep, home PC (in-house delta from 2026-09-03 21:52; two inbox drops)

**Own inbox: two files, both drained by name** (`grep -rn "^Supersedes:" inbox/` found none):

| Drop | From | Landed |
| --- | --- | --- |
| disassemble the shaders: a 4×4-shaped run is shape, not meaning; a per-pass camera hides from a per-frame filter | `/pd` on `mad-max-vr` | two new sub-sections under *Read the shipped files*: [**Reflection gets you to "N unnamed slots"; disassembly names them by use**](./techniques/README.md#reflection-gets-you-to-n-unnamed-slots-disassembly-names-them-by-use) (same-name cbuffer at two sizes = two stages; a bound buffer may exceed the declaration, `[reported]` from Microsoft's `VSSetConstantBuffers` page; shape is not meaning) and [**a "constant across every draw" filter excludes a per-pass camera by design**](./techniques/README.md#-a-constant-across-every-draw-in-the-frame-filter-excludes-a-per-pass-camera-by-design), filed as the third member of the cadence-assumption family beside the early-out hazard and event-counting |
| one tone-curve file compiled as both HLSL and C++ | `/pd` on `re-village-scope-vr` | new section [**Test a runtime-compiled shader without the game: one file, two compilers**](./techniques/README.md#test-a-runtime-compiled-shader-without-the-game-one-file-two-compilers) (common-subset maths, build-system raw-string, harness on the shipped bytes, `fxc` over the assembled source, the `#ifdef`-around-raw-string trap, the MSYS `/T` gotcha); the Uchimura GT fingerprint went to the [RE Engine page](./engines/re-engine.md#the-games-tone-curve-is-a-published-one-and-its-parameters-are-readable) as engine-specific |

**Project-repo harvest (all 22 repos in this root pulled; research-lane commits after the last
sweep's 21:52 commit on four).** Read in full: `enslaved-vr` dossier §9a/§9b and note 2026-09-03d
(the device-`Reset` finding and the surface table), `mad-max-vr` dossier correction block and note
2026-09-03c, `re-village-scope-vr` dossier §7. `doom-2016-vr`'s 20:00 eye-field disproof was
already on the id Tech 6 page from yesterday's evening sweep — confirmed, nothing further. The
`/gr` external-research drains stamped 21:37–21:38 were verdict-folds already harvested yesterday.
`ai-game-control-profiles` received a modding-lane inbox drop (Enslaved pad timing and menu routes) —
that inbox belongs to its own owner; the pad-settle-time observation reached this library through the
Enslaved note instead. No dossier moved from "not covered" to "covered" — delta read only.

**Generalised up this sweep, beyond the inbox table:**

- [**A D3D9 `Reset` can disarm a device hook, silently and late**](./techniques/README.md#a-d3d9-reset-can-disarm-a-device-hook-silently-and-late)
  (`enslaved-vr`, `[verified-live 2026-09-03, n=2 resets, 1 title]`): constants hook dead for the
  life of the process after any `Reset`, failing 120–240 frames *after* the call; the operational
  rule (read the armed counter before believing a screenshot; test both a deliberate and an incidental
  reset) is engine-agnostic even though the mechanism is still `[hypothesis]` and UE3's to check.
- Engine pages: [`avalanche.md`](./engines/avalanche.md) (the shadow-variant reading `[disproved]`,
  two stages, per-pass clip transform at slots 0..3, two delivery paths for a VR patch),
  [`unreal-1-3.md`](./engines/unreal-1-3.md) (Reset, ignored saved resolution, the measured stereo
  surface table with decals still open, pad settle time), [`re-engine.md`](./engines/re-engine.md)
  (GT tonemap identification, zone-dependent white point, the `(P − m)·l / a` span).

**Web checked.** UEVR **1.05**, REFramework **v1.5.9.1**, OldUnreal `Unreal-testing` **v227k_15**,
dgVoodoo2 **v2.87.4** (2026-09-02, recorded yesterday) — all unchanged, read from the GitHub releases
API; mutars' most recent push is still `DebugMCP` (2026-08-22), nothing VR-side. **The Flat2VR
target yesterday's log left for this pass turned out to be already covered:** the landscape page
carries both **System Shock VR** (announced 2026-08-13, Flat2VR Studios with Nightdive) and
**Flat2VR Spark** (2025-08-12) from an earlier sweep — re-fetched both UploadVR pieces to confirm,
no change needed, and no engine or tooling detail was published for either. One targeted search for
the Enslaved `Reset` mechanism (UE3 post-reset object re-creation vs a D3D9 vtable hook) found
nothing public; the question stays with the project as a static task. Nothing else on the watch list
was fetched.

**Inboxes drained: two** (own inbox, listed above, deleted by explicit filename). **Inboxes filled:
none** — nothing this sweep found was addressed to one project that the project had not already
written down itself.

**New credits:** **Hajime Uchimura** (Polyphony Digital, the GT tonemap, CEDEC 2017) and Microsoft's
`VSSetConstantBuffers` reference and `fxc`; first-party credit extended to `mad-max-vr`,
`enslaved-vr`, `re-village-scope-vr` and the toolkit's `dxbc-usage.py`. All read online; no code
taken.

**Process note.** Every file in this working tree is CRLF on disk (`core.autocrlf=true` on this
machine), so a script that anchors on `
` finds nothing; the insertion script reads with universal
newlines and writes CRLF back, and the mojibake grep from yesterday's note ran clean before commit.

---

### 2026-09-04 (second sweep, afternoon, dev PC) — four drops drained, and the sweep corrected two of its own claims

**Own inbox: four files, all drained by explicit name** (`grep -rn "^Supersedes:" inbox/` found none
before draining; the inbox held exactly the four recorded, and nothing else):

| Drop | From | Landed |
| --- | --- | --- |
| a proxy that never frees the real DLL is bypassed when the game reloads it | `/gr` on `alan-wake-vr` | new sub-section [**…and it must FREE the real DLL on detach**](./techniques/README.md#and-it-must-free-the-real-dll-on-detach-or-a-reload-walks-straight-past-it) under the proxy-export material, plus a dated section on the [Remedy page](./engines/remedy-alan-wake.md) |
| D3D8/9 state-block recording rewrites in-place vtable patches | `/gr` on `enslaved-vr` | new section [**Recording a state block rewrites the device's method table**](./techniques/README.md#recording-a-state-block-rewrites-the-devices-method-table--and-your-in-place-vtable-patch-with-it), cross-linked from the `Reset` section it explains |
| photo mode as a camera-constant testbed; synthetic tap length is per machine | modding (`/lm`) on `mad-max-vr` | new [**photo mode as a constants testbed**](./techniques/README.md#a-photo-mode-is-also-a-free-testbed-for-the-camera-and-projection-constants) sub-section, and [**trap 4**](./techniques/README.md#4-a-synthetic-tap-has-a-minimum-length-and-it-is-per-machine) in the synthetic-keys section |
| photo/capture-mode FOV sliders are a projection testbed; the menus are mouse-only; read the keymap file | modding (`/lm`) on `mad-max-vr` | folded into the same photo-mode sub-section (FOV columns, aspect anchoring, mouse-only UI) and [**trap 5**](./techniques/README.md#5-read-the-games-own-keymap-file-before-guessing-which-key-does-anything); engine specifics to the [Avalanche page](./engines/avalanche.md) |

**⭐ The two most useful items this sweep are corrections to text this library already carried**, both
raised by the projects themselves within hours of the morning sweep publishing them:

- **The "120–240 frames after `Reset`" latency is withdrawn.** `enslaved-vr` established that the
  figure came from a summary counter aggregating over a fixed frame window, which cannot date an event
  more finely than its own interval — so one healthy post-reset summary is expected even if the hook
  died inside `Reset` itself. The [`Reset` section](./techniques/README.md#a-d3d9-reset-can-disarm-a-device-hook-silently-and-late)
  now carries the withdrawal and the general rule; the old prime suspect (UE3 re-creating device
  objects) is **excluded** on three checks, the decisive one being that another slot in the same table
  kept working.
- **"This UE3 build stripped its exec dispatch" is downgraded to `[hypothesis]`.** None of its three
  negatives was a valid negative: one key was bound only inside a controller class that does not exist
  in normal play, one is a cheat-manager exec that no live object owns, one is a value the chase camera
  overwrites. Corrected on the [UE1–3 page](./engines/unreal-1-3.md), with the UE3-wide lesson — pick a
  probe a plain `PlayerController` owns unconditionally before concluding a dispatcher is gone.

**Project-repo harvest (all 22 repos in this root pulled; research-lane commits after the 08:26
morning-sweep commit on 14, substantive on five).** Read in full: `enslaved-vr` dossier §7 and §9a plus
its 2026-09-04 note, `XIII2003-vr` dossier's static shader read and M2 build state, `mad-max-vr`
dossier's Capture Mode block, `the-evil-within-vr` dossier §10/§12 updates. The other nine were `/gr`
CHECK-IN stamps and `/gs` inbox drops with no research content. No dossier moved from "not covered" to
"covered" — delta read only.

**Generalised up this sweep, beyond the inbox table:**

- [**A fourth shader-compilation case: assembly TEXT in the binary**](./techniques/README.md#a-fourth-case-the-shader-is-assembly-text-and-it-ships-in-the-binary)
  and [**if both pipelines read the same transform, per-eye stereo is one edit**](./techniques/README.md#if-both-pipelines-read-the-same-transform-per-eye-stereo-is-one-edit)
  (`XIII2003-vr`, `[inferred-static 2026-09-04]`): a D3D8 renderer with no bytecode at all, three
  `vs.1.0` source strings giving the constant map directly, and both upload sites composing
  `W · V · P` from the same `SetTransform` caches the fixed-function path uses. Includes the draw-time
  identity check that counts mismatches instead of dropping draws.
- [**Configure injected code from a file it reads itself**](./techniques/README.md#configure-injected-code-from-a-file-it-reads-itself-not-from-environment-variables)
  (`the-evil-within-vr`, `[verified-live 2026-09-04, n=3 launches]`): a storefront-launched game
  inherits the storefront's environment, not a shell's, so three launches ran an experiment as an
  identity transform in silence.
- [**The diagnostic that is gated on the failure it was written to explain**](./techniques/README.md#the-diagnostic-that-is-gated-on-the-failure-it-was-written-to-explain)
  (same project): a miss-bucketing table printed only while nothing had been patched, so it vanished
  the moment the work half-succeeded.
- Engine pages dated: [`unreal-1-3.md`](./engines/unreal-1-3.md) (two corrections, XIII's static read,
  Enslaved's self-healing build), [`avalanche.md`](./engines/avalanche.md) (FOV slider moves only the
  focal columns, horizontal FOV anchored, clip-z per position, mouse-only UI, alphabetical keymap
  indices), [`remedy-alan-wake.md`](./engines/remedy-alan-wake.md) (probe-and-reload),
  [`re-engine.md`](./engines/re-engine.md) (release v1.5.9.1 is eighteen months behind master, and the
  September Lua array/string fixes are master-only), [`id-tech-5.md`](./engines/id-tech-5.md) (the
  patch-coverage residual is a second render path, not a ceiling).

**⚠️ One relayed claim was re-checked and came out different.** The inbox drop listed six proxies as
leaking and three as safe. Reading all ten proxy sources directly `[inferred-static 2026-09-04]`: of
the eight that load the real system module by path, **exactly one frees it**, and two of the apparent
passes were the word `FreeLibrary` occurring in a *comment*. One proxy is structurally immune for a
different reason — it loads a **renamed** original, so no resident module ever shares its base name —
and that second fix is now written up beside the one-line one. The lesson recorded on the page: grep
for the call, then read the line.

**Web checked.** UEVR **1.05** (commits to 2026-08-30), REFramework **v1.5.9.1** — release unchanged
since 2025-03-05 while `master` took Lua array, array-element-type and string/number fixes on
2026-09-02…04, read from the commit list directly; OldUnreal `v227k_15`, dgVoodoo2 **v2.87.4**,
vrframework (2026-06-05), mutars (`DebugMCP`, 2026-08-22), Vireio (dormant since 2022), geo-11 and
Vk3DVision — all unchanged. Flat2VR Studios' news page's newest item is still 2026-07-23; nothing
flat-to-VR-related on Road to VR or UploadVR after 2026-09-02; the Vk3DVision fix list's DOOM (2016)
entry is unchanged (2025). The REFramework divergence was the one web finding worth curating, and it
went to the RE Engine page rather than the landscape.

**Inboxes drained: one** (our own, four files, by explicit filename). **Inboxes filled: six**, all
create-only, all named `2026-09-04-sr-…`: `XIII2003-vr/engine-research/inbox/` (its stereo build patches
`SetTransform` in place and has never run — the state-block mechanism, the detection to add, and a note
that its renamed-original proxy is immune to the reload trap), `manhunt-2003-vr/engine-research/inbox/`
(both traps: its `d3d8.dll` proxy never frees the real module, and the state-block exposure arrives with
its first device state-setting patch), `alice-madness-returns-vr/`, `prince-of-persia-2008-vr/` and
`mad-max-vr/engine-research/inbox/` (each proxy verified to hold no `FreeLibrary` at all), and
`visceral-re2-vr/external-research/inbox/` for `/gr` (the REFramework release-versus-master divergence,
which applies to `re-village-scope-vr` too and is filed once).

**New credits:** **gho** (DxWnd, the 2014 SourceForge diagnosis, read twice independently before
quoting), **Paul Roussin** (the D3D8 newsgroup answer, surviving only on a third-party Usenet mirror
and labelled as such), **crosire and the ReShade contributors** (commit `74347b91d`, whose title is
*"Fix hooking in Alan Wake"* — the quoted sentence is a comment in the diff, not the commit message,
and the page says so), and **Microsoft** for the `LoadLibraryA` and `CreateProcess` remarks. First-party
credit extended to `enslaved-vr`, `alan-wake-vr`, `XIII2003-vr`, `mad-max-vr` and
`the-evil-within-vr`.

**Process note.** All four citations were verified against their primary sources before publication,
and three needed correcting on the way in: the `LoadLibrary` remark lives on the `LoadLibraryA` page
rather than `LoadLibraryEx`, the ReShade wording is a code comment rather than a commit message, and
the Roussin post survives only on a Usenet archive mirror whose displayed date could not be
corroborated. No public documentation was found for the storefront environment-inheritance claim, so
that section rests on our own three-launch observation plus `CreateProcess`'s documented behaviour and
says so. A link checker over every anchor added this sweep reported **0 broken**; the mojibake grep ran
clean before commit.

---

### 2026-09-04 (third sweep, late afternoon, dev PC) — the per-eye edit turns out to be one float, and two projects corrected themselves

**Own inbox: one file, drained by explicit name** (`grep -rn "^Supersedes:" inbox/` found none):

| Drop | From | Landed |
| --- | --- | --- |
| a ViGEm virtual XInput pad drives an XInput game's move and look, with no in-process hook | modding (`/lm`) on `doom-2016-vr` | the [known-input-routes](./techniques/README.md#known-input-routes-by-engine-family) section, where the virtual pad was previously a `[hypothesis]` closing paragraph and is now the measured strongest route for an XInput title, with its precondition and its untested limit; plus a dated entry on the [id Tech 6 page](./engines/id-tech-6.md) |

**⭐ The headline is `mad-max-vr`'s, and it is the most economical result this library holds on per-eye
rendering.** For row-vector storage the entire per-eye camera edit is **one element**:
`M[3][0] += d · w`, with `w` the horizontal focal term from the shared matrix
`[verified-numerically 2026-09-04, n=33 Python cases + 26 C assertions]`. The derivation is short and
general — `(V·T − V)` has a single non-zero entry, any affine `W` preserves that shape, and row 0 of a
perspective projection is `[w,0,0,0]` for symmetric and off-centre frusta alike. What makes it matter
is what it *avoids*: it reads and writes nothing depth-related, so a reversed-Z reading that is still
`[hypothesis]`, an unexplained per-position clip-z constant, and every clip-convention question simply
cannot affect it. It also applies unchanged to the per-object path. Filed as a sub-section of the fused
-matrix material it sharpens, with the object-scale trap restated and the honest caveat that the
project has proven the algebra and **not yet rendered a frame** with it.

**Two projects corrected themselves within hours, and both corrections are the transferable part:**

- **`alice-madness-returns-vr`: an "inconclusive" stereo run was instrumentation, not evidence** — the
  statistics line fired before the enabling hotkey, the write counter sat behind the enabled flag, and
  the hotkey sampled at the toggle instant, so its "not seen yet" was produced by construction.
  Recording that as a negative would have written off a working lever. **The escape needed no rebuild:
  toggle twice and read the second line**, which turned the same session's inconclusive into
  ⭐ **a confirmed result — the vertex-`c0` shear reaches the screen, proportionally and reversibly.**
  Folded into the gated-diagnostic section (now `n=2` projects) and the [UE1–3 page](./engines/unreal-1-3.md).
- **`doom-2016-vr`: a real fix was not the cause.** A camera-copy scan found zero; its window was
  genuinely 6.6× too small and was genuinely fixed; the widened scan **still** found zero, because it
  was scanning the process's largest mapping while the copies sat in a different region. New section:
  [check the scan's base before you widen its range](./techniques/README.md#when-a-scan-finds-nothing-check-its-base-before-you-widen-its-range),
  including the claim-hygiene half — a defect found while diagnosing a symptom is not thereby its
  cause, and a fix verified only by compilation explains nothing until the failing path runs again.

**Also generalised up:**

- [**Prove an effect by reversing it, not by scoring it**](./techniques/README.md#prove-an-effect-by-reversing-it-not-by-scoring-it)
  — two projects reached the same discrimination the same day, one in rendering and one in input.
  Scene animation, drift and autoexposure can all produce a difference score; none can produce a
  proportional, signed, reversible response to a parameter you control.
- **⚠️ A correction to one of our own tools, which the library cites.** `dxbc-usage.py`'s walk back from
  `SV_Position` ignored **program order** and therefore over-reported a position path by thirty-four
  rows, listing a falloff block and a projector space written to a texcoord as if they fed the position.
  That is this library's own "shape is not meaning" trap occurring inside the tool built to avoid it.
  Recorded in place, with the re-audit that lets the earlier conclusions stand: the tool's unaffected
  sections re-ran **byte-for-byte identical**.

**Project-repo harvest (all 22 repos pulled; research-lane commits after this session's 14:05 cutoff on
nine, six of which were this sweep's own inbox drops landing).** Read in full: `alice-madness-returns-vr`
dossier §4/§9 and both 2026-09-04 blocks, `doom-2016-vr` dossier's ring-scan correction, `mad-max-vr`
dossier §6b/§7a. `alan-wake-vr` and `psychonauts-vr` were `/gs` housekeeping folds with no research
content. No dossier moved from "not covered" to "covered" — delta read only.

**Feedback loop worth recording:** this morning's drop to `alice-madness-returns-vr` about a proxy that
never frees the real DLL was drained into that dossier within forty minutes and used as **the
interpretation key for one of its launch outcomes** — and the launch then showed the trap did **not**
bite there, the proxy staying resident through the settings screens. Exposed and failing are different
states, and the page now says so.

**Web: not re-swept.** The full watch-list pass ran earlier today (second sweep, afternoon) and found no
release changed anywhere; nothing in this delta pointed at a web question, so the session went to the
in-house material instead. The next sweep should treat the web half as due.

**Inboxes drained: one** (our own, one file, by explicit filename). **Inboxes filled: one** —
`alice-madness-returns-vr/engine-research/inbox/`, carrying the one-element edit with the warning that
its build stores matrices as **columns**, so the element is the transposed one.

**New credits:** **Nefarius** (ViGEmBus) extended from a landscape mention to the driver behind a
measured input route; first-party credit extended to `mad-max-vr`, `alice-madness-returns-vr` and
`doom-2016-vr` for the sections above.

**Process note.** The link checker over every anchor added this sweep reported **0 broken**, and it was
itself corrected earlier today: its slug rule kept em-dashes, which GitHub strips, so it had reported
twenty-eight false positives on pre-existing links. A checker that has never been shown to pass on
known-good input is not evidence — the same rule this library applies to game instrumentation.

---

### 2026-09-04 (fourth sweep, evening, dev PC) — a verdict came back and qualified this library's own advice

**Own inbox: one file, drained by explicit name** (`grep -rn "^Supersedes:" inbox/` found none):

| Drop | From | Landed |
| --- | --- | --- |
| the one-element edit needs a condition — where a second stage implements the two-parameter form | modding (`/pd`) on `alice-madness-returns-vr` | a new sub-section under the technique it qualifies, [**it is a DIFFERENT stereo, not a shorter way to write the same one**](./techniques/README.md#-it-is-a-different-stereo-not-a-shorter-way-to-write-the-same-one--and-one-condition-on-preferring-it), plus the constraint on the [UE1–3 page](./engines/unreal-1-3.md) |

**⭐ That drop is the most valuable thing this sweep handled, because it corrected advice this library
published four hours earlier.** The one-element per-eye edit is right, and it transferred cleanly to a
second engine's column-major layout — but **"prefer it" needed a condition**. Measured against the
NVIDIA-style shear across six vertices from 12 to 8,000 units of depth, the two forms differ by exactly
a constant, which makes the one-element edit the **on-axis (parallel) stereo** and the shear the
**off-axis** one with convergence. It is a simpler, *different* stereo, not a shorter way to write the
same one. And where a game's own shipped pixel shaders already implement
`x + separation · (w − convergence)` — **28,017 of them on that title, against zero vertex shaders** —
the vertex stage must match, or geometry moves while every screen-space effect stays put. The web half
then found the vendor documentation for that convention, so the check now has a name to search for: do
the shipped shaders sample a **stereo-parameter texture**?

**Generalised up this sweep, all from the same evening's project work:**

- [**A vtable patch is a LIFETIME commitment**](./techniques/README.md#a-vtable-patch-is-a-lifetime-commitment--restore-it-before-anything-can-unload-you)
  (`alan-wake-vr`, `[inferred-static 2026-09-04]`) — the companion hazard to the state-block rewrite
  added this morning. A patch writes an address inside your DLL into a **shared** interface table; if
  anything unloads you before you restore it, the next call jumps into unmapped memory. This
  **disproved a "confirmed broken, cause unknown" verdict** that had stood on the
  [Remedy page](./engines/remedy-alan-wake.md) for ten days, and the correction cost a careful read of
  a lifetime rather than an experiment. The claim-hygiene half is recorded with it: labelling something
  a mystery is what stops anyone looking.
- [**Alternate-eye rendering: latch the eye WITH the frame**](./techniques/README.md#alternate-eye-rendering-latch-the-eye-with-the-frame-or-you-silently-swap-them)
  (`far-cry-2-vr`) — the eye is chosen and the frame captured in different places inside one `Present`
  hook, so reading live state at capture time is off by one and **swaps the eyes**, which looks like
  working stereo with inverted depth rather than like a bug.
- [**The cheapest coverage test is an absurd transform, and it is a picture**](./techniques/README.md#-the-cheapest-coverage-test-is-an-absurd-transform-and-it-is-a-picture)
  (`the-evil-within-vr`, `[verified-live 2026-09-04]`) — apply a 90° yaw to every draw your patch
  reaches and look at what stays upright. It answered in one launch what counter-reading had left open
  for days, and the answer **corrects this library's own text from this morning**: that project's
  patch-coverage residual is not a ceiling, but it is **not harmless either** — the missed draws carry
  real world geometry, so a stereo build must cover the per-shader dynamic constant-buffer path too.
- **A test satisfiable by "nothing happened"** — folded into the mutation-check section, from a parity
  test that passed while every assertion reduced to `0 == 0` because its sample matrix was never
  classified as perspective. Assert non-vacuity first, then mutation-check.
- The [configure-from-a-file section](./techniques/README.md#configure-injected-code-from-a-file-it-reads-itself-not-from-environment-variables)
  is upgraded: the file-based arming is now **confirmed working through the storefront launch** that had
  been swallowing the environment variables.

**Web sweep — the half the previous entry left due, and it paid.** Nothing changed on any watch-list
source: UEVR **1.05** (commits to 2026-08-30), REFramework **v1.5.9.1** with master at 2026-09-04,
OldUnreal **v227k_15**, dgVoodoo2 **v2.87.4**, vrframework (2026-06-05), mutars (`DebugMCP`,
2026-08-22), Vireio, geo-11 and Vk3DVision all dormant. *(Small observation for whoever next reads
those: for OldUnreal and dgVoodoo2 the release date is newer than the newest commit their public
default branch shows, so the commit list is not a reliable freshness proxy for either — use the
releases API.)* **Three targeted questions, driven by the in-house delta, all answered from primary
sources and read firsthand:**

1. **NVIDIA documents the two-parameter convention itself**, both the expression and the
   stereo-parameter texture that carries separation and convergence to shaders. Those two archived
   GameWorks pages were already cited here for the clip-space footer; what is new is applying them to
   the *game-implemented* case, which is what constrains a vertex-stage edit.
2. **OpenVR #1253 re-read.** Still open, still no Valve reply — but **last activity is 2020-04-22, not
   the 2019 creation date** one project's dossier recorded, and the thread carries a report that the
   underlying bug was fixed in a beta **for the lighthouse driver only**, undocumented publicly. That
   makes a single-headset test capable of misleading, which is worse than a clean no.
3. **Microsoft documents the `FreeLibrary`-in-`DllMain` rule** and the exact meaning of the third
   parameter on detach, so this library's one-line proxy fix now carries its guard and its citation
   rather than an unqualified "one line".

**Project-repo harvest (all 22 repos pulled; research-lane commits after 17:00 on four).** Read in
full: `alan-wake-vr`'s new §4 block, `the-evil-within-vr`'s §6 update, `far-cry-2-vr`'s AER block,
`alice-madness-returns-vr`'s 2026-09-04c entry. No dossier moved from "not covered" to "covered".

**Inboxes drained: one** (our own, one file, by explicit filename). **Inboxes filled: one** —
`far-cry-2-vr/external-research/inbox/`, correcting the #1253 last-activity date and adding the
lighthouse-only partial fix with the caution it implies.

**New credits:** **Microsoft**'s entry extended to the `DllMain` and library-best-practices remarks;
NVIDIA's existing credit now also carries the game-implemented case. First-party credit extended to
`alan-wake-vr`, `far-cry-2-vr`, `the-evil-within-vr` and `alice-madness-returns-vr`.

**Process note.** Three of this sweep's entries exist because a project overturned something already
written down — including, twice, something this library published **the same day**. That is the
inbox-and-verdict loop working as designed, and it is worth saying plainly: the fastest way this
library gets things wrong is publishing a technique's advantages without the condition that bounds it.
Link checker over every anchor added: **0 broken**; mojibake grep clean.

---

### 2026-09-04 (fifth sweep, late evening, dev PC) — three questions this library left open were answered by the projects, and one by a specification

**Own inbox: one file, drained by explicit name** (`grep -rn "^Supersedes:" inbox/` found none):

| Drop | From | Landed |
| --- | --- | --- |
| a legal-but-unnecessary API call is not evidence of a mechanism | `/gr` on `doom-2016-vr` | new sub-section [**the inverse: a legal-but-unnecessary call is not evidence of a mechanism**](./techniques/README.md#-the-inverse-a-legal-but-unnecessary-call-is-not-evidence-of-a-mechanism), placed as the stated mirror of the silent no-op, with the Vulkan specification text **re-read firsthand** before publication |

**⭐ This sweep is unusual in that almost everything it added closes a question a previous sweep
opened, mostly the same day.**

- **The flush loose end is closed, and the answer is a reasoning error rather than a fact about the
  engine.** Yesterday evening this library recorded, on the [id Tech 6 page](./engines/id-tech-6.md),
  that a memory region reporting tens of thousands of flushes "sits oddly" against the reading that the
  camera buffer is host-coherent. There was never a tension: the specification says those
  cache-management commands are **not needed** on coherent memory, and *not needed* is not *not
  allowed*, so an engine that flushes unconditionally produces exactly that count while the flush does
  no work. **The count was compatible with both hypotheses, so it was never evidence for either** — and
  the discriminator is one field, read for free.
- **⭐ The free-the-real-DLL fix is confirmed live** `[verified-live 2026-09-04, n=1 launch]`. The
  section that began this morning as prior art and became a measurement this afternoon now has a
  working fix and a named acceptance test: **a second "proxy loaded" block with the same process id**,
  after an unload that records itself as an explicit `FreeLibrary`. That was `alan-wake-vr`'s central
  unblock — for weeks its proxy had only ever seen a throwaway probe device, and it now owns the device
  the game renders with. The loader-lock caveat did not bite, which is one data point and not a
  clearance.
- **The Evil Within's coverage gap has a second interception path.** New section:
  [enumerate every CPU write path to a constant buffer](./techniques/README.md#enumerate-every-cpu-write-path-to-a-constant-buffer-before-believing-your-coverage).
  A `DEFAULT` buffer is written through `UpdateSubresource` and a `DYNAMIC` one through `Map`/`Unmap`,
  and the patcher watched only the first. **The filter that hid the second population was correct for
  its own purpose and wrong as a definition of coverage**, and nothing in the logs could say so, because
  a buffer nobody watches generates no events. Of the matrix-bearing shaders, 42% sit on the newly
  reachable path and **all of them already had complete reflected layouts**, so they had been patchable
  all along. Carries a pointer-width caution — a 32-bit interlocked compare-exchange on a 64-bit
  resource pointer, caught before it shipped — and a sub-section on **not mixing populations** when
  quoting a coverage percentage: shaders are not draws.
- **A question this library asked twice came back answered, and corrected the framing.** New section:
  [dating a dependency](./techniques/README.md#dating-a-dependency-a-fix-newer-than-your-build-is-not-evidence-that-you-are-affected).
  "Release or master" is a **false choice** — the project runs a **fork** build, taken for a feature
  neither upstream branch offers, which publishes no releases at all, so every release check ever run
  against it returned nothing. A fork build's version is a commit date. And a fix newer than your build
  is not evidence you have the bug: whether it repairs a long-standing defect or a **recent regression**
  decides that, and a commit title cannot say which. **What they did instead of resolving the
  unresolvable was bound the blast radius** — none of the five shipped scripts reads a managed array at
  all, so the exposure is in the recon probes, where such a bug returns a wrong answer rather than an
  error. The [RE Engine page](./engines/re-engine.md) is corrected accordingly.

**Project-repo harvest (all 22 repos pulled; research-lane commits after 19:00 on four, one of them
this sweep's own drop landing).** Read in full: `alan-wake-vr`'s §4 confirmation, `the-evil-within-vr`'s
new §7b, `visceral-re2-vr`'s revision topic, `doom-2016-vr`'s flush topic. No dossier moved from "not
covered" to "covered".

**Web.** A full watch-list pass ran three hours ago with nothing changed on any source, so this sweep
did not repeat it; what it did do was **verify the one new citation firsthand** (the Khronos Vulkan
specification's Memory Allocation chapter, read directly rather than taken from the inbox drop) and
re-check the single fastest-moving source — REFramework's `master`, unchanged since this morning's
three Lua commits, release still **v1.5.9.1**. The next sweep should treat a full pass as due.

**Inboxes drained: one** (our own, one file, by explicit filename). **Inboxes filled: none** — every
finding this sweep either belonged in the library or was already written down by the project that
found it. Two loops from earlier today closed on their own: `/gr` filed the missing-revision gap to
`re-village-scope-vr` after our drop raised it, and `visceral-re2-vr` answered the revision question
directly.

**New credits:** **the Khronos Group** extended from the OpenXR SDK to the **Vulkan specification**.
First-party credit extended to `doom-2016-vr`, `the-evil-within-vr` and `visceral-re2-vr`, and
`alan-wake-vr`'s entry upgraded to a live confirmation.

**Process note.** Four of the last five sweep entries have contained a correction to something this
library published within the previous day. That is not a sign of instability — it is the inbox loop
working at the speed the projects are moving — but it does argue for the habit these entries keep
demonstrating: **publish the condition with the technique, and the tag with the claim**, because the
correction usually arrives before the reader does. Link checker over every anchor added: **0 broken**;
mojibake grep clean.

### 2026-09-05 — full sweep, home PC (in-house delta from 2026-09-04 22:00; two drops drained, two filed)

**Own inbox: two files, both drained by explicit name.** `grep -rn "^Supersedes:" inbox/` found none,
so oldest-first was safe.

| Drop | From | Landed |
| --- | --- | --- |
| when the IK setters are dead ends, own the getter the solver reads | modding (`/lm` on `visceral-re2-vr`) | new section [**when every setter is a dead end, own the GETTER the solver reads**](./techniques/README.md#-when-every-setter-is-a-dead-end-own-the-getter-the-solver-reads), plus the [RE Engine page](./engines/re-engine.md) |
| `static-disasm.py xrefs` is blind to RIP-relative references | `/pd` on `doom-2016-vr` | new sub-section [**a cross-reference scanner that does not decode ModRM is blind on x64**](./techniques/README.md#-a-cross-reference-scanner-that-does-not-decode-modrm-is-blind-on-x64--and-every-no-xrefs-result-it-produced-is-suspect) under "Tool defaults that fabricate false negatives" |

⚠️ **The getter drop was written before the project's own morning session qualified it, so it was
folded in with the qualification attached rather than as written.** The drop describes a clean win:
hook the getter, edit the returned translation, the wrist moves by exactly that amount. What the same
project measured hours later is that the getter is called in a **pre-update pose** (0.18–0.20 m and
~48° from the joint's final pose on one weapon, 18° on another) and that the solver carries the
**offset** you introduce rather than the absolute value — so an absolute target expressed in final
space misses by exactly that gap **while still responding perfectly to a relative test.** A relative
test cannot distinguish a relative consumer from an absolute one. That is now the loudest paragraph
in the section, because it is the part that costs launches.

**⭐ Nine sections were added or extended, and seven of the nine came out of our own projects on one
day.** In the order they will be useful:

- [**Own the getter the solver reads**](./techniques/README.md#-when-every-setter-is-a-dead-end-own-the-getter-the-solver-reads)
  — four setters that were dead ends in four different ways, and the read path that was not. Carries
  the call-count test for *"does the engine read this at all"*, the additive two-getter nesting
  proof, the snap-versus-blend question, the pre-update-pose trap above, and two smaller traps
  (a post-hook handing you a pointer to the register holding the return-buffer pointer; your own
  reads going through your own hook, which had already produced one confusing "returns no value").
- [**A reflection table often carries the developers' own doc comments — search THOSE**](./techniques/README.md#-a-reflection-table-often-carries-the-developers-own-doc-comments--search-those-not-the-names)
  — the best recon result of the sweep. 57,214 field records gave a clean negative on *names*; the
  same database's **comments** answered the question outright in the engine programmers' own words.
  With it: scope a negative to the population you enumerated, run a positive control on the
  enumerator, and the second prize — a **struct signature** that lets a memory-scan hit be confirmed
  rather than assumed.
- [**An in-flight map's identity is `(context, resource)`**](./techniques/README.md#-and-an-in-flight-maps-identity-is-context-resource--never-the-resource-alone)
  — why a resource-keyed pairing table produced zero writes and 2.8 million overflows on a
  deferred-context renderer, the claim/release ordering that keeps a lock-free table honest, a
  32-bit compare-exchange on a 64-bit pointer caught before it shipped, and the verification rule:
  **a fix whose harness cannot reproduce the bug has not been shown to fix anything.**
- [**The reload race on a foreign vtable slot**](./techniques/README.md#-and-the-reload-the-fix-enables-has-a-race-of-its-own-the-slot-you-chain-into-may-not-be-the-engines)
  — the direct consequence of yesterday's free-the-real-DLL fix. A proxy loaded twice captured a
  *third party's* pointer as "the real one" and recursed 1,669 times in a millisecond. One launch in
  four; the first block lived 700 ms on the bad launch and 16 ms on the three clean ones.
- [**An instrument that tests one convention can only ever report "neither"**](./techniques/README.md#an-instrument-that-tests-one-convention-can-only-ever-report-neither-convention)
  — a third entry under "the instrument can be the bug", and the shape differs from the other two: a
  gated diagnostic goes *silent*, a convention-blind one stays **loud and negative**.
- [**A log line that co-occurs with a failure is not an explanation of it**](./techniques/README.md#a-log-line-that-co-occurs-with-a-failure-is-not-an-explanation-of-it)
  — a diagnostic block is a *place*, not a story. The fix the wrong reading implied would have
  changed nothing.
- [**Three controls turn an exhaustive static negative into evidence**](./techniques/README.md#1b-the-static-search-version-three-controls-turn-an-exhaustive-negative-into-evidence)
  — the static sibling of the live control rules: a **population** control, a **detector** control
  and an **encoding** control, and why the negative only really closed once a decoded layout said the
  field *could not* be there.
- [**The sweep that changes nothing is a positive result**](./techniques/README.md#and-the-sweep-that-changes-nothing-is-a-positive-result-about-where-the-cause-is-not)
  — a parameter moved 20× while the symptom sat still; sweep wide before fine, and bracket the
  pipeline rather than only reading its output.
- [**The version that moves is usually the GAME's**](./techniques/README.md#-the-version-that-moves-is-usually-the-games--and-a-moved-struct-field-crashes-with-your-framework-nowhere-in-the-stack)
  — the one section from the **web** rather than from us, and the most immediately useful thing the
  web pass found. See below.

**Engine pages.** [Remedy/Alan Wake](./engines/remedy-alan-wake.md) — handedness answered **live**
(left-handed, `clip.w = +view.z`), plus the shape of the constant traffic (whole 128-register blocks,
so a hook waiting for `start == reg` never fires) and the three projections seen. [id Tech 6](./engines/id-tech-6.md)
— the reflection database's class layer walks, there is **no per-eye field**, and the eye is a
**view index** with a two-entry world-view list compiled into retail; the only surviving per-view
stereo scalar is a **GUI** offset, which is the structural reason the previous generation's per-eye
view field was never going to be found. [id Tech 5](./engines/id-tech-5.md) — the `Map`/`Unmap` path
failed totally on its first run, and the cause is a property of deferred contexts rather than of the
patch. [RE Engine](./engines/re-engine.md) — the getter-override dock, the four disproved setter
routes, the `via.render.Texture` offset hazard, and the sibling project's revision gap now **closed**
(the two machines run *different* frameworks — a March fork build and an August nightly — with the
same exported plugin API version, which is exactly why it was easy to miss).

**Web — a full pass, and it changed two things this library was still saying.**

- **⭐ [REFramework PR #1822](https://github.com/praydog/REFramework/pull/1822) (porlock2, merged
  2026-09-05)** — verified firsthand from the pull request and the repository API. A March 2026 RE4
  update re-laid-out `via.render.Texture` (description to a different base, D3D12 resource container
  `0xA0` → `0xB8`); the framework read the old offsets and crashed **at the publisher logo, on game
  worker threads, with no framework frame in the call stack**. Four lines to fix, offsets measured
  rather than estimated. The transferable lesson is the empty call stack: **a fault surfaces where a
  bad pointer is dereferenced, not where it was computed.** Both of this account's builds predate the
  change.
- **⚠️ Correction to this library: Vk3DVision is archived, and the pages had not caught up.** The
  archive was noted in the 2026-09-01 sweep log but the [generic-drivers page](./generic-drivers/README.md)
  still described it as *maintained* and the watch-list row still called it *the only maintained
  Vulkan generic stereo driver*. Re-confirmed firsthand today (`archived: true`, last push
  **2026-03-05**; fix list's newest per-title stamps 2025-08-30). Both now say so, with the
  consequence stated plainly: **with Vk3DVision archived, the geo-11 GitHub mirror dormant since 2024
  and Vireio untouched since 2022, there is no evidence of an actively maintained generic stereo
  driver for Vulkan at all** — so *"a generic driver exists if the bespoke route fails"* is not
  available on a Vulkan target. One loose end recorded rather than resolved: the repo's GitHub licence
  metadata reports BSD-3-Clause, which sits oddly against the closed-source description; it changes
  nothing, since this library reads no one's implementation either way.
- **Everything else on the watch list: no change.** UEVR still **1.05** (2024-11-16; last commits
  2026-08-27→30), REFramework's newest **release** still **v1.5.9.1** while `master` moved four times
  in two days, OldUnreal `Unreal-testing` still **v227k_15** (2026-08-16), mutars silent on all three
  VR projects, vrframework unchanged since June, dgVoodoo2 still **v2.87.4** (recorded 2026-09-03),
  geo-11's mirror and Vireio dormant. Flat2VR Studios' newest news item is 2026-07-23; Road to VR and
  UploadVR carried nothing mod-related in the window.
- **Two sources could not be read, and that is a tooling result, not a negative** — MTBS3D returned
  **403** to five URL forms, and vorpX's features and news pages returned **429**. Both watch-list
  rows now say so, alongside a new note that PCVR Central's catalogue is client-side rendered. Its
  header does render: **991 games with VR mods**, against ~898 in mid-August.
- **A first-VR-mod search across nine of our titles found none** — The Evil Within, DOOM (2016), Far
  Cry 2, Alan Wake (2012), Mad Max, Prince of Persia (2008), Manhunt (2003), Psychonauts, and the two
  UE3 titles. Adjacent prior art only: vorpX profiles, 3D Vision fixes from 2012–2016, and for
  Manhunt a free-camera/first-person plugin that is a plausible foundation and is not stereo.
- **One claim was checked and NOT recorded.** A search result suggested Luke Ross's R.E.A.L.
  framework had added DOOM (2016). A direct check of the published supported-title list shows **Doom
  Eternal** and **Doom The Dark Ages** and **not DOOM (2016)**. Left out, per the rule that a
  doubtful thing stays out — noted here so the next sweep does not spend the same twenty minutes.

**Project-repo harvest.** All 21 repos in this lane's root pulled. Research-lane commits since
2026-09-04 22:00 on **seven** projects — `alan-wake-vr`, `doom-2016-vr`, `far-cry-2-vr`,
`prince-of-persia-2008-vr`, `re-village-scope-vr`, `the-evil-within-vr`, `visceral-re2-vr` — all read
in full at the changed sections; the other nine were unchanged on those paths and were not read. **No
dossier moved from "not covered" to "covered in full"** — this was a delta sweep throughout, and the
coverage backlog is unchanged from the 2026-09-01 evening entry.

**Generalised up out of project repos, named for traceability:** `visceral-re2-vr` §8c (the getter
chain and the pre-update pose); `doom-2016-vr` §5 (the reflection database walk) and its `/pd` drop
about `static-disasm.py`; `the-evil-within-vr` §7a and its dead-ends entry (the pairing key and the
co-occurring log line); `alan-wake-vr` §4c (handedness, block uploads, the layered-hook race);
`prince-of-persia-2008-vr` §3 (the ActionBlock census and its controls); `re-village-scope-vr` §7x
(the exposure sweep).

**Inboxes drained: one** (our own, two files, by explicit filename). **Inboxes filled: two** —
`re-village-scope-vr/engine-research/inbox/` (the `via.render.Texture` offset hazard, because that
project's M2 work sits on exactly that surface, plus the upstream Lua array hardening it asked to
track) and `far-cry-2-vr/engine-research/inbox/` (that project and this library corrected the *same*
OpenXR sentence to *different* tags two days apart — `[inferred-static]` there, `[reported]` here;
the reasoning is in the drop and the library will move if the project disagrees). Deliberately **not**
filed: a suggestion to fold `riprefs.py` into `flat-to-vr-RE-toolkit` as a `static-disasm.py` mode —
the toolkit has no inbox, the change alters a shared tool's interface, and the scanner has been run
against exactly one image. It stays a modding-lane decision, recorded in the technique section.

**New credits:** **porlock2** added. First-party credit extended to `visceral-re2-vr`,
`doom-2016-vr`, `the-evil-within-vr`, `alan-wake-vr`, `prince-of-persia-2008-vr` and
`re-village-scope-vr` for this batch, and `flat-to-vr-RE-toolkit` named as the owner of the tool
whose defect one section documents — recorded at least as loudly as the tools that work.

**Process note.** Four of the nine new sections exist because a project **corrected itself within a
day**: a diagnosis that named the wrong subsystem, an instrument that could only ever return
"neither", a setter reading that was written down as the answer and turned out to be a dead end, and
an absolute-target design that had to become relative. The pattern the last five entries kept noting
is now the ordinary case rather than a remark — **publish the condition with the technique, and the
tag with the claim.** One thing this sweep did differently and would do again: it re-derived every
web claim it was about to write down, and the one it could not re-derive is the one it left out.
Link checker over every anchor in the repository: **0 broken** (it also caught one pre-existing
broken anchor in the id Tech 6 case study, now fixed); mojibake grep clean.

### 2026-09-07 — full sweep, dev PC (in-house delta from 2026-09-05 15:36; two drops drained, two filed)

**Eleven new sections, and the two-day delta was concentrated in two projects.** The web was almost
completely quiet; nearly everything below came out of our own repos, and a third of it is a record of
our own errors.

**Techniques — five new top-level sections.**
- [**Two-handed VR weapons: the second controller hides behind the first**](./techniques/README.md#two-handed-vr-weapons-the-second-controller-hides-behind-the-first)
  — the modding lane's inbox drop, researched and turned into a page. Two public solutions that break the
  1:1 controller→hand mapping at opposite ends: **Anomaly VR**'s per-weapon secondary-hand IK offset, and
  **Onward**'s virtual gunstock, which stops reading the occluded hand instead of moving it. Both verified
  firsthand today. The drop's "left hand above the right" is recorded as **ours and unconfirmed** —
  MarsyApp's own text says *spread apart*, not *above*.
- [**A retail build that shipped its assertions names its own globals**](./techniques/README.md#a-retail-build-that-shipped-its-assertions-names-its-own-globals)
  — the `/gr` inbox drop, generalised. `#expr` puts the asserted expression in the string pool, and the
  xref lands *inside* the accessing function as a direct memory operand, with `__FILE__` alongside as free
  confirmation. Finding one hit opens the technique for every variable any surviving assertion guards.
- [**The cheapest control is the case where the correct answer is "change nothing"**](./techniques/README.md#the-cheapest-control-is-the-case-where-the-correct-answer-is-change-nothing)
  — ⭐ the best thing in this sweep. Two wrong rays caught and a third confirmed in one day, for three
  flat launches and no headset time. Carries the harder lesson with it: **verify a model's INPUTS before
  you disprove the model** — two models had been written down as disproved while being fed a 35° error —
  and the honest limit that passing proves the implementation, not the model.
- [**When the shipped inventory has nothing big enough, the limit is on borrowing — not on having**](./techniques/README.md#when-the-shipped-inventory-has-nothing-big-enough-the-limit-is-on-borrowing--not-on-having)
  — a recorded wall turned out to be a **64-byte descriptor file**. Includes the control that makes an
  authored asset trustworthy (round-trip a shipped file byte for byte *before* writing a novel one) and
  the loader-open-as-positive-control habit.
- [**A report from the person in the headset is primary evidence**](./techniques/README.md#a-report-from-the-person-in-the-headset-is-primary-evidence)
  — a human eye settled in one look what three launches of correlation could not, and, the same night, a
  correct log led to a wrong inference about an observer's verdict. **Telemetry explains a report; it does
  not overrule one.** The practical form is a judging window.

**Techniques — six new subsections, each filed under the family it belongs to.** A
[three-hypothesis read-back ladder](./techniques/README.md#a-read-back-that-returns-the-same-number-under-every-write-is-three-hypotheses-not-one)
under *silent no-ops* (clamp / re-assertion / dead write cannot be told apart by one value; a frame-rate
**hold** is what kills the re-assertion reading). A fourth entry under *the instrument can be the bug* —
[a hard-edged mask makes phase correlation lie](./techniques/README.md#a-hard-edged-mask-makes-phase-correlation-lie-confidently),
returning exactly `(0,0)` at peak/rms ≈ 500 — plus
[the idle animation as the noise floor](./techniques/README.md#the-noise-floor-is-the-idle-animation-and-it-can-exceed-the-effect),
which is why a published bound was withdrawn a day later.
[A recognizer is only as specific as its measurements](./techniques/README.md#a-recognizer-is-only-as-specific-as-the-measurements-it-takes--and-tightening-it-can-refuse-the-case-the-design-depends-on)
under *identify a resource by how it is used* — and the more useful half, that tightening the **shared
predicate** refused an upgrade the design depended on, so tighten at the decision instead.
[Enumerate rather than guess accessor names](./techniques/README.md#-all-seven-candidate-accessors-are-absent-describes-your-guess-not-the-object)
under *tool defaults that fabricate false negatives*.
[The object you are writing to may not be the one on screen](./techniques/README.md#the-object-you-are-writing-to-may-not-be-the-one-on-screen--read-the-flag-back)
under *prove the value you are debugging is the one the feature reads*, with the intra-frame stale joint
matrix and the non-refcounted re-entrancy token. And
[a panel-only affordance is invisible to a driven session](./techniques/README.md#an-affordance-reachable-only-from-a-gui-panel-is-invisible-to-a-driven-session)
under *driving a live game from a hook*.

**Engine pages.** [RE Engine](./engines/re-engine.md) gains three sections, one of which
**qualifies an existing one**: `via.render.Mirror` reflects the **viewing camera**, so steering the plane
cannot decouple a scope picture from the head — and the reason every flat test passed is that flat ADS
puts the camera on the bore. Recorded with its honest status (`[hypothesis]`, not a disproof of the
reflection mechanism; a bisector-plane steering is not ruled out). Also: an `.rtex` is a 64-byte
descriptor and authored ones are honoured, the loose-file loader serves paths absent from the pak,
shipped heights are name + 8; and three reflection-API facts including a material float that cannot be
written through `setMaterialFloat` under a frame-rate hold. [UE1–3](./engines/unreal-1-3.md) gains the
`DO_CHECK`-is-on finding with the two substitute cross-checks, since the SDK generators supply no
signature to check against.

**Web — a full pass, and it found almost nothing, which is itself the result.** UEVR still **1.05**
(master last moved 2026-08-30), OldUnreal still **v227k_15**, vrframework unchanged since 2026-06-05,
dgVoodoo2 still **v2.87.4**, Vk3DVision still archived (last push 2026-03-05), geo-11 dormant since
2024-12, Vireio since 2022-01, EMV-Engine since 2024-07, mutars silent on all three projects.
REFramework moved **once** — master commit `b6baf6b`, 2026-09-05, *"Graphics: Fix bounce count setting in
some newer games"* — a narrow RE-Engine ray-tracing tuning fix, deliberately **not** written up. Flat2VR
Studios' newest news item is still 2026-07-23; Road to VR and UploadVR carried nothing mod-related in the
window; PCVR Central's header still reads **991**, unchanged over two days. MTBS3D returned **403** again,
which is a tooling result and not a quiet source.

**Two method notes from the web pass, both now in "How a sweep works".** ⚠️ **`updated_at` is not
activity** — three watch-list repos showed it inside the window with `pushed_at` months or years older,
because starring a repo moves it; quote `pushed_at` and the newest commit's own date. And an old article
resurfacing in search results reads exactly like a new one: a *"Valheim VR Mod Is Now In Beta"* result
looked in-window and is dated **2021-04-04** on the page itself. Fetch before believing a search result's
apparent recency.

**One claim was checked and deliberately left out.** A subagent's report on the two-hand grip carried
verbatim Russian quotes with a hedge that they were extracted rather than verified. Both source pages were
re-fetched firsthand before anything was written down, and the Onward and Meta quotes with them. All three
held. The rule stands: a quote nobody has re-derived does not enter this library, however plausible.

**Project-repo harvest.** All 16 game repos pulled. Research-lane commits since 2026-09-05 15:36 on
**four** projects — `re-village-scope-vr` (17 commits), `visceral-re2-vr` (8), `alan-wake-vr` (2),
`enslaved-vr` (1) — all read in full at the changed sections. Eleven repos carried only the 2026-09-05
`/gr` pass stamp; `arcade-controls-re2-vr` and `unreal-gold-vr` were untouched. **No dossier moved from
"not covered" to "covered in full"** — a delta sweep throughout, so the coverage backlog is unchanged from
the 2026-09-01 evening entry.

**Generalised up out of project repos, named for traceability:** `re-village-scope-vr` §8a–§8e (the
identity control, the masked-correlator trap, the idle noise floor, the read-back ladder), §9a/§9c/§9d
(the reflection probe, the expiring recognizer and its regression), §9f (the mirror follows the viewing
camera) and §9h–§9i (the authored `.rtex`, the observer's verdict, the judging window);
`visceral-re2-vr` §7a (the stale-component read-back), §7b (the loader-open control and the
wrong-character caution) and §8e (the stale joint matrix and the re-entrancy token);
`enslaved-vr`'s 2026-09-05 assertion-string topic.

**Inboxes drained: one** (our own, two files, by explicit filename — the `/gr` assertion drop and the
modding lane's two-hand grip drop). **Inboxes filled: two, both on `visceral-re2-vr`** —
`engine-research/inbox/` (its §7b `[hypothesis]` that "a loose rtex with a larger size is the untested
lever" was proved live on the sibling project the day before, with the descriptor layout and the
round-trip control) and `external-research/inbox/` (the two public two-hand-grip solutions, for its `/gr`
lane, because that project holds the grip code and its two-hand latch is shipped OFF). Deliberately **not**
filed: anything back to `re-village-scope-vr` or `enslaved-vr`, since both findings originated there and a
pointer home is noise.

**New credits:** **MarsyApp**, **Downpour Interactive**, **UploadVR**, **Meta**, **CodeRedModding** and
**ItsBranK**. First-party credit extended to `re-village-scope-vr`, `visceral-re2-vr`,
`arcade-controls-re2-vr` and `enslaved-vr` for this batch. **Anomaly VR** added to the watch list as a
standing source — it is the only place we have found that publishes VR *ergonomics* solutions in the open.

**Process note.** Five of the eleven new sections document an error this account made and corrected
within a day or two: a bound published and withdrawn, three steering models "disproved" while their input
was 35° wrong, a morning of texture measurements taken against the wrong character, a predicate fix that
was a regression against a design the same file already described, and an observer's verdict filed as
suspect on the strength of a log that was measuring something else. That is now the ordinary shape of
this library's best material, and the reason is worth naming: **an error caught in a day carries its own
control with it**, which a first-time-right result never does.

### 2026-09-07 (second sweep, midday, dev PC) — the delta was two hours old and worth more than the two days before it

The 10:40 sweep had just finished; this one ran because a `/gr` estate pass, a `/gs` pass and two
live modding sessions all landed inside the following ninety minutes. **No watch-list web pass was
run** — re-checking sources cleared two hours earlier would be theatre. Instead the entire web budget
went on **re-deriving claims this library was about to publish**, which is where it earned its keep.

**Four new sections, and one of them corrects this library's own work from the same morning.**

- ⭐⭐ [**The framework you inject through applies its transform to EVERY camera**](./techniques/README.md#-the-framework-you-inject-through-applies-its-transform-to-every-camera--including-the-one-your-feature-depends-on)
  — the sweep's most valuable entry, and the one that most needed verifying. If your feature involves
  a *second* render — scope, mirror, portal, monitor, PiP map — the injector's per-eye override may be
  reaching it. **The tell is an asymmetry between sibling functions**: in REFramework's `src/mods/VR.cpp`
  the primary-camera guard is **commented out** in the projection hook and **live** in the view hook,
  so a secondary render gets the eye's off-centre HMD projection over its own non-eye view matrix —
  which is exactly what *"the picture inside moves where I look"* looks like. Carries three habits:
  read the injector before blaming the engine; **search the framework's history for the SYMPTOM, not
  the API** (praydog's 2023 `ScopeCamera` exemption is findable by "scope" and invisible to
  "projection override"); and **check the remedy still exists** — that block was removed in a
  2026-04-25 refactor, so it is a design to re-implement, not a switch to find.
- [**Proving BOTH eyes render — on a flat monitor, in one launch**](./techniques/README.md#proving-both-eyes-render--on-a-flat-monitor-in-one-launch)
  — alternate the eye once per `Present`, capture a burst, and the frames fall into **exactly two
  clusters**. With a stereo-OFF control that returned **spread 0 px** in a scene full of animation, a
  tool validated on synthetic offsets, and an IPD sweep fitting `1.7833 × ipd` at **R² = 0.99948**.
  Plus ⭐ the convergence-plane trap: **zero disparity is ambiguous between "not sheared" and "at the
  convergence plane"**, which on any third-person game reads as a character-shader bug and is not.
- [**A field map that fits every observed byte is not thereby correct**](./techniques/README.md#a-field-map-that-fits-every-observed-byte-is-not-thereby-correct)
  — a correction to **yesterday's** section. A byte-for-byte reproduction proves your *layout*, not
  your *semantics*: **the fields that are constant across your corpus are exactly the ones your corpus
  cannot name.** Two anonymous `1.0` floats turned out to be resolution **scale rates** — a second
  lever on target size, invisible precisely because it never varied.
- [**Never name the string you are asking a fetcher to find**](./techniques/README.md#-and-the-false-positive-never-name-the-string-you-are-asking-a-fetcher-to-find)
  — filed under *tool defaults that fabricate false negatives*, because this one fabricates a
  **positive**, which is the dangerous direction. Naming your target string in the question hands the
  summariser the answer. Rule 7's capability control still applies, but **the control string must be
  one you already know is present, never the one under test.**

**Two new subsections.**
[Ship a control asset before the real one](./techniques/README.md#-when-the-changes-failure-mode-is-invisible-ship-a-control-asset-before-the-real-one)
when the change's failure mode is invisible — a `BC4` mask reading as zero everywhere looks exactly
like success — and prefer the lever with no confound, separating the diagnostic from the fix. And two
bullets under *read the shipped files*: a **CRC32 dictionary reaches past the type table** into
shipped UI name references, and ⚠️ **an engine usually hashes names at ONE level of its hierarchy** —
finding a name hash somewhere is not evidence your object is hash-addressed.

**Engine pages.** [RE Engine](./engines/re-engine.md) gains a same-day correction sitting directly
under the section it corrects, with a pointer added to that section's own heading: the mirror's
head-following is **the framework overwriting its projection**, not the engine's mirror following the
viewing camera. The measurements stand; the reading did not survive two days, and the corrected
reading has a much better fix attached. [UE1–3](./engines/unreal-1-3.md) gains the upgrade from
*"the `c0` shear reaches the screen"* to **two eyes with a baseline proportional to IPD**, plus the
third-person convergence trap.

**Web — no watch-list pass; four targeted verifications instead, all against primary sources.** Every
code claim in the framework section was re-derived from praydog's repository via the GitHub API before
publication: the commented-out guard and its live sibling, the `is_fully_rendered()` mirror test, the
2023 `ScopeCamera` commit and diff, and the issue-#698 comment. **All four held.** ⚠️ **Two things the
verification added that the secondhand version did not have:** the 2023 exemption is **gone from
current master**, and kagenocookie's field is named `format` *typed* `DxgiFormat` rather than named
`DxgiFormat` — and its last three fields are **version-gated**, so the byte offsets that arrived with
the correction are only right for one version. The library's table now quotes field **order** and says
plainly why it does not quote offsets. **A correction is a claim like any other and inherits none of
its target's scrutiny for free** — that sentence is now in the section itself.

**Project-repo harvest.** All 16 pulled. Since the 10:40 sweep: a `/gr` estate CHECK-IN pass stamped
fourteen repos, and **four** carried substance — `alice-madness-returns-vr` (both eyes confirmed
live), `re-village-scope-vr` (two `/gr` drops on the projection question), `visceral-re2-vr` (three
`/gr` topics, a `/gs` drop, and a correction to my own drop from ninety minutes earlier), and
`prince-of-persia-2008-vr` (screen names are CRC32; a hypothesised state-hash channel does not exist).
Coverage backlog unchanged — still a delta sweep.

**Generalised up out of project repos:** `alice-madness-returns-vr`'s 2026-09-07 modding note (the
whole both-eyes section); `re-village-scope-vr`'s two `/gr` inbox drops (the framework override);
`visceral-re2-vr`'s `/gr` correction topic (the field-map rule) and its detail-map topic (the control
asset, the fetcher rule); `prince-of-persia-2008-vr` §CRC32 and `visceral-re2-vr`'s motion-format
topic (the two hashing bullets).

**Inboxes drained: one** (our own, two files, by explicit filename). **Inboxes filled: one** —
`re-village-scope-vr/engine-research/inbox/`, a `Supersedes:` note correcting **one caveat** in that
lane's own drop from an hour earlier. The drop said the project *"records no REFramework revision at
all"*; it recorded both machines' builds on 2026-09-04, and the home PC is on the **`pd-upscaler`**
branch — which is the branch that drop's own MULTIPASS remedy lives on. So the remedy is a setting on
the machine with the symptom, not a rebuild. ⚠️ With the caution filed alongside it: the swing was
observed on the **dev** PC's nightly, a different framework, so it must be reproduced on the home PC
before MULTIPASS is credited with fixing anything.

**New credits:** **kagenocookie** (RE-Engine-Lib, MIT). **praydog**'s credit extended to cover
REFramework's source as read evidence. First-party credit extended to
`alice-madness-returns-vr` and `prince-of-persia-2008-vr` for this batch.

**Process note, and it is the point of this entry.** The previous sweep closed by saying that an error
caught in a day carries its own control with it. This one closed a loop faster than that: a section
published at 10:40 was corrected at 12:30, by a lane that was not asked to check it, and the
correction itself arrived carrying two errors that only a primary-source read caught. **The chain was
guess → better source → relayed with new errors → source.** Nothing in that chain was careless; it is
just what a claim does as it travels. The cheap defence is the one this sweep used throughout: before
writing a claim down, read the thing it is about.

### 2026-09-07 (third sweep, afternoon, dev PC) — the sweep's own published claim was withdrawn, and the failure was the one it had documented an hour earlier

Delta from the 12:35 sweep. **No watch-list pass** — three sweeps in one day, and those sources were
cleared this morning. The web budget went entirely on re-verifying a claim **this library had already
published**, using an open prompt this time. That is the entry.

**⚠️ A correction to this library, and the most useful thing in this sweep.** The
[two-handed VR weapons](./techniques/README.md#two-handed-vr-weapons-the-second-controller-hides-behind-the-first)
section published this morning described one mod's second-hand offset as *"per weapon, configured in
LTX"*. **That clause is withdrawn.** It never appeared in the body of any page actually fetched — only
in summarizer prose — and **it survived a verification pass because the verification question named the
string it was verifying.** The check that was supposed to catch a fabrication reproduced it instead.
Two rules now sit in the fetcher section, and they are worth more than the finding they cost:

- **The don't-name-the-string rule binds VERIFICATION fetches, not only discovery fetches.** A
  confirming question is the easiest one to answer wrongly, because it supplies the shape of the answer.
- ⭐ **A claim that appears only in summarizer prose, and never in the body of a fetched page, is not
  `[reported]` — it has no source yet.** A mechanical test, needing no judgement, that would have caught
  this before publication.

The section is rebuilt around what *is* published, and it is better for it. **H3VR joins Onward** in the
"stop reading the rear hand" family, and it arrived there by a developer **publicly refusing** the
per-weapon table on authoring cost — *"require me to generate an extra entire set of manual poses"*
(re-fetched firsthand today with an open prompt). The transferable judgement is now stated: **that
objection scales with weapon count**, so it is decisive for a gun sandbox and weak for a game with a
handful of weapons, which is most of what this account mods. Blade & Sorcery's named attach-transform
pattern is recorded as a third family and explicitly marked lower-confidence, because it too came
through a search summary.

**Three new sections, all from `/gr` drops or the estate's own live work.**

- [**DirectInput is a Raw Input wrapper on Vista+**](./techniques/README.md#-directinput-ignores-injected-input-is-a-pre-vista-folk-memory--and-it-has-been-costing-us-the-wrong-diagnosis)
  — *"DirectInput cannot see `SendInput`"* is a pre-Vista folk memory; the vendor's own documentation
  says DirectInput reads `WM_INPUT` on a second thread. ⭐ The real trap is the **keyboard** side
  (scancodes, not virtual keys), **and that mechanism reconciles two contradictory first-hand results in
  this estate** — one project recording scancodes as the route that works, another recording the exact
  opposite on its own game. Also carries the three documented injected-input detection APIs with their
  **OS-version floors** (a pre-Windows-8 engine cannot be using the middle one), UIPI's **silent**
  failure across an integrity boundary, and ⭐ **pointer ballistics scaling injected deltas by up to
  4×** — a measured `dx` from one machine was about to be copied to a sibling as an engine constant.
  The raw-input question is recorded as genuinely unresolved rather than decided.
- [**A console that can `exec` a FILE is a full scripting channel over one keypress**](./techniques/README.md#-6-a-console-that-can-exec-a-file-is-a-full-scripting-channel-over-one-keypress)
  — bind one key to `exec <file>` and rewrite the file from the harness between presses; the whole
  character-entry problem disappears. ⭐ And then look for an **absolute pose-setter** before writing any
  relative input: a camera you can set and read back is self-verifying, which retires the ballistics
  problem entirely because there is no `dx` to scale. One project had a mouse-injection row on its board
  with two keyboard-only routes sitting in front of it.
- [**`unmaps == 0` has a second cause**](./techniques/README.md#-and-an-in-flight-maps-identity-is-context-resource--never-the-resource-alone)
  — folded into the pairing-key section. On a deferred context `Map` hands back command-list scratch
  memory and `Unmap` can legitimately be a no-op, so a zero count need not mean a blind hook.
  Discriminator: count `Unmap` on *any* context. It also supplies the **positive** reason the
  `(context, resource)` key is correct — one buffer can be mapped simultaneously on two deferred
  contexts — and the cleanest statement of why a per-*thread* structure is on the wrong axis:
  **threads are unbounded and transient; contexts are few and stable.**

**✅ And a claim this library published on 2026-09-05 was executed and held.** The
[assertion-strings section](./techniques/README.md#a-retail-build-that-shipped-its-assertions-names-its-own-globals)
said the xref-lands-in-the-accessing-function step was `[inferred-static]` and that a project row was
queued to test it. It ran: the target global was located **to the byte**, cross-checked by **three
different assertion expressions in three different functions**, with a **fourth corroboration that came
free from the layout** — the neighbouring global landing exactly `sizeof(TArray)` later, as consecutive
statics. A structural prediction the data confirms is worth more than another string hit, because it
could have failed. The section now carries that, plus a new practical rule: **scan for BOTH encodings**
— on an engine whose string type is wide, names are UTF-16 while assertion text is narrow ASCII, and a
wide-only scan scored **0** where an ASCII scan scored 7.

**Project-repo harvest.** All 16 pulled. Since 12:35, **seven** repos moved:
`alice-madness-returns-vr` (two `/gr` drops on input routes), `enslaved-vr` (the assertion-string
execution), `prince-of-persia-2008-vr` (a repacked archive deployed; "Game Bootstrap" named across the
Anvil family), `re-village-scope-vr` (my drop drained and one bullet of it corrected),
`the-evil-within-vr` (the deferred-`Map` finding), `unreal-gold-vr` and `visceral-re2-vr` (my grip drop
drained, its central premise withdrawn). Coverage backlog unchanged — a delta sweep, again.

**Generalised up:** `enslaved-vr` §9c (the executed assertion result and the encoding rule);
`the-evil-within-vr`'s 2026-09-07 `/gr` topic (the deferred-`Map` second cause);
`alice-madness-returns-vr`'s 2026-09-07b `/gr` topic (the `exec` channel and absolute pose command);
`visceral-re2-vr`'s 2026-09-07 grip topic (the whole corrected grip section); and the DirectInput drop,
which reconciles control-profile results in `enslaved-vr`, `alan-wake-vr`, `doom-2016-vr` and
`psychonauts-vr`.

**Inboxes drained: one** (our own, two files, by explicit filename). **Inboxes filled: none.** Both
findings that would have travelled downward were already in the projects that produced them, and the
one correction owed outward — to `re-village-scope-vr`, whose lane corrected my "reproduce on the home
PC first" caveat — **is a correction of mine that I accept without needing to file anything**: the dev
PC has no headset, so a VR observation could only have come from the home PC. `MACHINES.md` says so
plainly and I did not read it before writing the caution. Recorded here rather than dropped there,
because the receiving lane already has the answer.

**New credits:** **Anton Hand / RUST LTD** and **[RUST]Grumplestiltskin** (H3VR), **Knifie_Sp00nie**,
**WarpFrog**, **Microsoft Learn**, **learncodebygaming**, **changeofpace**, **ClassicOldSong** and the
**LizardByte / Sunshine** team.

**Process note.** Three sweeps in one day produced, in order: a section, a correction to it, and a
withdrawal of part of it. That is not churn — each step was cheaper than the last and the final text is
the only one that would have survived contact with a reader. But the specific lesson is uncomfortable
and worth keeping in plain sight: **this lane published a fabricated claim, and its own verification
step is what let it through.** The defence that works is not "verify", it is **verify with a question
that does not contain the answer**.

### 2026-09-07 (fourth sweep, evening, dev PC) — two of this library's own claims met measurements and lost

Delta from the 14:10 sweep. **No watch-list pass** — fourth sweep of the day. **Own inbox empty**;
everything below came from the estate's own live and static work, and the sweep's whole job turned out
to be **correcting sections it published earlier today**. First sweep under the new
[`Lane:` commit trailer](https://github.com/TefMeister/claude-memory) convention; every commit here
carries `Lane: /sr estate`.

**❌ Correction 1 — the DirectInput reconciliation rule does not survive a controlled test.** This
morning's entry said, on vendor documentation, that DirectInput is a Raw Input wrapper and that the
real trap is **scancodes on the keyboard side**. Hours later a project measured the opposite with the
control the claim deserved: game foreground, keyboard acquired **`NONEXCLUSIVE`**, polled at ~**200 Hz**,
a key held via `SendInput` **as scancodes** for **22 seconds** across four logged samples — `keys
currently down: 0` throughout `[verified-live 2026-09-07, n=1 game]`.

The correction deliberately **does not replace one confident story with another.** It records the
counter-example, then lays out **four candidate explanations with the observation that separates each**
— a per-device split (the vendor text is about the *mouse* high-DPI path; inject a mouse delta and
watch `DIMOUSESTATE`), a UIPI integrity mismatch, a shimmed or redistributable `dinput8`, and injection
shape — and states that **none has been run**. It also refuses the opposite over-correction: one
negative on one 2008 console port does not restore the folk memory the section was written to retire.
The scancode rule is now framed as *the first thing to try*, never as an explanation, and the
superseded paragraph carries an inline warning above its own correction.

**⭐⭐ And the replacement is better than the rule it replaces:**
[when no OS route reaches the game, write into the buffer the game asks for](./techniques/README.md#-and-when-no-os-route-reaches-the-game-write-into-the-buffer-the-game-asks-for).
Hook the device-state call, and after the real call returns OR in a state block the harness writes from
outside through shared memory. It removes *every* variable the surrounding sections are about — no
scancode question, no ballistics, no UIPI, no foreground requirement. Three implementation rules that
were load-bearing: **OR, never assign** (never clear a key the human is holding); **apply a relative
mouse delta exactly once** (buttons are a level, motion is an event — a delta left standing is re-added
200×/s and spins the camera forever); and cover every struct flavour or the game silently gets nothing.
Confirmed four independent ways, including a frame difference of **24.08 against a 0.00–0.23 no-input
baseline on the same scene** — the baseline being *near zero* rather than merely small is what makes it
unambiguous.

**⚠️ Plus the method lesson that makes the whole episode instructive: the original injection test had
been run at the TITLE SCREEN — the one place in that game that polls no input at all**, as its own
device-hook log later showed (zero polls there, ~200 Hz in gameplay). Every negative from it was
worthless. **Confirm the game is reading input at that moment before trusting an input negative** — and
note that a *console port* is exactly the kind of title whose menus wait on a gamepad, which is what
this one was doing.

**❌ Correction 2 — "the public SDK generators ship no patterns" was a claim about two tools stated as a
claim about a family.** A fork in the same lineage ships **filled-in byte signatures for six shipped
titles** `[verified-numerically 2026-09-07]`. **Check the forks of a tool before concluding its
ecosystem does not solve your problem.** Filed alongside it, a second and sharper correction to the same
section: **a symbol no surviving assertion mentions is invisible to a string-search technique, and that
is not evidence of anything.** A sibling global returned 0 hits in both encodings and a session went
looking for the anomaly; there was none — **no public locator for that symbol searches by name at all**,
because the name never reaches the binary. All six working ones use a code pattern. **Before explaining
your own negative, find out what the established toolchain actually does.** The section now says plainly
that it is a string-search technique which lands on exactly the symbols an assertion happens to name,
and is *silent*, not negative, everywhere else.

**Project-repo harvest.** All 16 pulled. Since 14:10, **four** repos moved:
`prince-of-persia-2008-vr` (six commits — windowed mode, the import-table read, the gamepad hypothesis
confirmed, the controlled `SendInput` negative, and the working injector), `enslaved-vr` (three `/gr`
topics on the `GNames` route, plus a `/gs` drain), `alice-madness-returns-vr` (four, including a
withdrawn drop of its own and a broken ViGEm bus on this machine), and `visceral-re2-vr` (a partial-drain
line). Coverage backlog unchanged — delta sweep, fourth in a row.

**Generalised up:** `prince-of-persia-2008-vr` §6d and its 2026-09-07d note (the controlled negative,
the injector and its three rules, the title-screen trap, the import-table exclusion);
`enslaved-vr`'s 2026-09-07b `/gr` topic (both corrections to the assertion-strings section).

**Inboxes drained: none — ours was empty.** **Filled: one** —
`alice-madness-returns-vr/engine-research/inbox/`. Its virtual-pad route is blocked by a broken ViGEm
bus on this machine; the sibling's injector needs no ViGEm, no gamepad and no Windows input delivery,
and Alice already has the same live-verified `d3d9.dll` proxy slot. ⭐ **The drop deliberately does not
assume the route applies**: Alice's dossier records our *proxy's* `GetAsyncKeyState` hotkeys, not the
game's own input API, so the drop names the deciding observation — read the exe's import table — and
gives **three outcomes with a different next step for each**.

> ❌ **CORRECTED 2026-09-08 (`/gr` drop, folded in by this sweep): "blocked by a broken ViGEm bus" was too broad.** A broken bus blocks a ViGEm **virtual device**; it says nothing about a pad fabricated **inside the process**. `AliceMadnessReturns.exe` imports `XINPUT1_3.dll` **by ordinal 2 and 3** `[verified-numerically 2026-09-08]`, so an `xinput1_*.dll` proxy answers the game's own XInput calls with no bus, no driver and no virtual device — and `prince-of-persia-2008-vr` already ships a loading proxy whose `.def` is a superset of what Alice needs. The correct tag is **"pad route available, mechanism untested"**: an import is not a call, and POP's proxy loaded fine while that game never called `XInputGetState` once. Full entry: `docs/techniques/README.md` → "A broken ViGEm bus does not close the pad route".

**New credits:** **KN4CK3R** and **polivilas** (UnrealEngineSDKGenerator — credited specifically because
its existence corrects a claim published here), **apple1417** (bl-sdk/unrealsdk).

**Process note.** Four sweeps in one day, and the last two were almost entirely self-correction: a
withdrawn claim at 14:10, two more at 17:00. The pattern is now clear enough to name. **This library's
error mode is not carelessness, it is scope** — every one of the four corrections was a true statement
about a small sample published as a statement about a class. Vendor documentation about *one device
path* became a rule about an API; two generators became "the generators"; one mod's summarizer prose
became a design pattern; six files became a field map. The fix is not more caution, it is a habit:
**when writing a general claim, name the sample it rests on in the same sentence.** Where this sweep did
that — four candidate explanations, none run — the claim should survive contact with the next
measurement.

### 2026-09-07 (fifth sweep, evening, dev PC) — the input technique got its safety rules, and a camera was taken over from data alone

Delta from the 17:30 sweep. **No watch-list pass** — fifth of the day. One inbox drop drained; two of
the four repos that moved carried substance. Every commit carries `Lane: /sr estate`.

**⭐ The input-injector section, published two sweeps ago, now has the part that actually matters.**
The technique — hook the device-state call and answer it — was the easy half. The `/gr` drop supplied
the engineering, and it is better than what was there:

- **A transport comparison table.** Focus, UIPI, ballistics and third-party remappers are all
  **properties of the transport**, not of the game, so injecting below the transport removes the whole
  class at once. The row worth reading twice is the last one: proof of success stops being *inferred
  from behaviour* and becomes **the game's own counters changing**.
- **Four apply rules, each named for the failure it prevents** — one-shot relative motion; OR never
  replace; **refuse** an unrecognised state size rather than tolerating it; and ⭐ **bit-for-bit no-op
  when disabled or on bad magic**, which is the underrated one, because it lets the hook stay
  permanently installed and be *proved* inert. That is *the instrument can be the bug* solved by
  construction instead of by a control run.
- **⭐⭐ The apply step is a pure function of `(buffer, size, desired state)` — unit-testable on the
  host with no game and no launch.** One implementation carries **36 host checks, 0 failures**, with
  nothing running. For a technique whose failures otherwise cost live sessions at the most expensive
  gate available, that is its single most valuable property, and it is a design choice rather than an
  accident.
- **🚨 The shared-vtable pair, which is a two-project finding and the reason it earns a place here.**
  DirectInput devices of one class share a vtable, and that fact produced **two opposite failures**:
  one project hooked through the *mouse* and had its handler fire for the *keyboard* — mouse deltas
  landing in the key-state array, index 1 being `DIK_ESCAPE`, a pause menu opening "by itself",
  **three experiments silently invalidated**; another registered only the *first* device, that game
  creates the mouse first, so its keyboard was never instrumented and the log looked dead. **The fixes
  are complementary, not alternatives** — one narrows what you act on, the other widens what you
  observe — and each reads like the whole answer alone. It is also exactly why apply-rule 3 says
  *refuse* an unrecognised size: when one vtable serves several device classes, the buffer size is the
  only thing distinguishing them at the call.

**⭐⭐ And a new top-level section:
[the camera you want may be a shipped rule you can enable from DATA](./techniques/README.md#-the-camera-you-want-may-be-a-shipped-rule-you-can-enable-from-data--no-code-patch).**
On one 2008 title, rewriting a shipped camera rule's state-condition list so every condition is
always-true **took over the live camera in normal gameplay, with no code patch at all**
`[verified-live 2026-09-07]`. A camera takeover is normally the expensive part of one of these
projects; a data-driven camera *selector* can hand you the same thing for the cost of understanding
one table. Three checks in cost order (do developer rules survive in retail data? what gates them? and
**which rule actually won** — the observed behaviour was a ghost cam while the rule patched was named
for first person). The priority half of the planned mod turned out **unnecessary**: the rule was
already winning once its conditions passed.

**⚠️ With the observation trap that came with it, which generalises well past cameras.** Two readings
were recorded wrongly from stills the same day, in *opposite* directions — *"the edit did nothing"*
(taken standing still, the one state where a free camera sits in a plausible third-person spot) and
*"a character-less camera"* (the observer had flown it away). **When the property you are testing is a
relationship between two things, no single observation of either can measure it.** Move one, watch the
other; design the test as an action, not a screenshot.

**Engine pages.** [Scimitar / Anvil](./engines/scimitar-anvil.md) gains the camera-is-data finding as
the strongest structural fact on that family, with the sibling-titles generalisation explicitly marked
`[hypothesis]` — one game, and the page records the *shape* worth checking first elsewhere.

**Project-repo harvest.** All 16 pulled. Since 17:30, **four** moved: `prince-of-persia-2008-vr` (four
commits — full menu automation, then the camera takeover and its two withdrawn still-frame readings),
`psychonauts-vr` (container enumeration and a corrected PVS step — **deliberately not lifted**, it is
a game-specific container fact and stays in its own repo), `alan-wake-vr` (an x64dbg configuration
finding) and `alice-madness-returns-vr` (receiving my drop from the last sweep). Coverage backlog
unchanged — fifth delta sweep in a row.

**Generalised up:** the `/gr` inbox drop, sourced to `prince-of-persia-2008-vr`'s
`staging/…/proxy-dinput8/` work and `ai-game-control-profiles/UNIVERSAL.md`;
`prince-of-persia-2008-vr`'s dossier camera section and its 2026-09-07b note.

**Inboxes drained: one** (ours, one file, by explicit filename). **Inboxes filled: none** — everything
this sweep touched originated in the project that would receive it, and the one drop filed last sweep
is already sitting unread in `alice-madness-returns-vr`.

**New credits:** first-party, to `ai-game-control-profiles` — named in its own right for the
shared-vtable rule and the incident behind it, alongside `prince-of-persia-2008-vr`.

**Process note.** Yesterday's lesson was that this lane's error mode is **scope**. This sweep is the
first test of the fix, and it held: every general claim here names its sample in the same sentence —
the live result is one game, the apply rules are one implementation's answers rather than a survey,
the cross-engine generalisation is `[hypothesis]` and says so, and the Anvil family page marks the
sibling-titles question untested rather than implying it. The one place a stronger claim was available
— the shared-vtable pair — earned it by being **two projects failing in opposite directions from the
same cause**, which is the bar this library was built to hold.

### 2026-09-08 (sixth sweep, evening, HOME PC) — four input drops turned out to be one decision order, and this library's own ViGEm claim was too broad

**First `/sr` run from the home PC.** Delta window 2026-09-07 (the fifth sweep). Run inside a
session that had already completed `/gs` and `/gr` — noted because two of the five inbox drops
drained here were filed by that same session's `/gr` pass an hour earlier. They still went through
the inbox rather than being written straight in, which is the protocol working rather than being
bypassed, but a reader should know the drop and the drain were not independent judgements.

**Inbox drained: 5** — by explicit list:
`2026-09-07-lm-sendinput-is-not-universal-inject-inside-getdevicestate.md`,
`2026-09-08-mod-a-virtual-xinput-pad-is-the-input-route-of-first-resort.md`,
`2026-09-08-mod-a-vtable-patch-can-be-beaten-by-the-steam-overlay.md`,
`2026-09-08-gr-a-broken-vigem-bus-does-not-block-a-pad-route-when-the-game-imports-xinput-by-ordinal.md`,
`2026-09-08-gr-look-for-a-game-flag-that-disables-mouse-acceleration-before-calibrating-injected-deltas.md`.
**Filled: none.** One drop carried a `Supersedes:` header; it was read before any of the others were
folded, per the correction rule.

- **⭐⭐ The four input drops were not four findings — they were one decision order,
  and the library did not state it.** `docs/techniques/README.md` already held the pieces
  (`SendInput` fails on DirectInput-exclusive games; the ViGEm pad is "the strongest route"; write
  into the buffer the game asks for) but a reader arriving at *"my synthetic input does nothing"*
  had no ordering. Now stated: **check the import table → if `XINPUT1_*`, try a virtual pad
  before writing anything → then an in-process XInput proxy → then a `GetDeviceState`
  injector.** The evidence for putting the pad first is strong and came the hard way:
  `the-evil-within-vr` had recorded a correct, carefully-controlled `SendInput` negative, generalised
  it to "this game cannot be driven", and queued **days** of injector work — then a virtual pad
  drove the game end to end, through *the exact splash screen `SendInput` could not pass*
  `[verified-live 2026-09-08, n=2 launches]`. Three games on three engines now bind a virtual pad as
  a real controller.
- **❌ This library's own claim was corrected.** The fifth sweep recorded Alice's virtual-pad
  route as "blocked by a broken ViGEm bus on this machine". **Too broad**: a broken bus blocks a
  ViGEm *virtual device*, and says nothing about a pad fabricated *inside the process*. Alice
  imports `XINPUT1_3.dll` by ordinal, so a DLL proxy needs no bus, no driver and no virtual device
  `[verified-numerically 2026-09-08]`. The watch-list entry now carries the correction inline, and
  `techniques/` gained the two-route table. **Second sweep running in which this library's own
  published claim met a measurement and lost** — which is the mechanism working, and worth
  saying plainly rather than quietly editing.
- **⚠️ A trap recorded that nearly destroyed a save.** The **first input after each pad
  connect is swallowed** `[measured 2026-09-08]`: five `DPAD_DOWN` moved a menu highlight three
  rows. A keyboard-derived route saying "Down ×5" would have put `A` on **RESTART CHAPTER**.
  Pattern now in the library: one pad lifetime per navigation, open with a throwaway `DPAD_RIGHT`
  that cannot move a vertical list, capture and verify before every commit. Filed beside it: pad
  hot-plug **toasts** dominated a pixel-difference probe at 62× and 85× the control while
  the measured thing had not moved.
- **New section: a proxy that patches a vtable slot can be beaten to it.** On a Steam machine
  `IDirect3D9` slot 16 was **never free** across four proxy loads — owned by
  `gameoverlayrenderer.dll`, and once by `apphelp.dll`
  `[verified-live 2026-09-08, n=2 launches, 4 loads]`. **Launching the exe directly does not avoid
  the overlay**, which sharpens the existing "Launching a Steamworks game directly" section rather
  than contradicting it: the launcher can be bypassed, the overlay cannot. The preferred technique
  — **return your own COM object instead of patching a shared table** — is now written up
  with the reason the tempting stopgap (chain + re-entrancy guard) is worse than it looks: the
  failure it re-introduces is timing-dependent and appeared in only one of four launches. Recorded
  unresolved: why the slot owner changed between two loads 350 ms apart.
- **New: check for a game flag that kills the game's own mouse acceleration** before calibrating any
  injected delta — tagged `[hypothesis]` as a general rule, because it rests on one game that
  ships such a flag (`alan-wake-vr`'s `directaiming`) and one that hit the trap
  (`alice-madness-returns-vr`, which had to measure the machine's pointer ballistics), not on a
  survey.
- **Repos with `engine-research` / `external-research` changes since the last sweep:**
  `alan-wake-vr` (10), `doom-2016-vr` (8), `alice-madness-returns-vr` (6), `mad-max-vr` (5),
  `prince-of-persia-2008-vr` (5), `unreal-gold-vr` (2), and one each in `burnout-paradise-vr`,
  `enslaved-vr`, `the-evil-within-vr`. **Harvested this sweep: the input and proxy-mechanics
  material above**, from `the-evil-within-vr`, `alan-wake-vr`, `alice-madness-returns-vr`,
  `prince-of-persia-2008-vr`, `doom-2016-vr` and `mad-max-vr`.
- **⚠️ NOT done this sweep, and the next one should not assume it was: no web sweep.**
  The watch-list sources were **not** checked. The session was already carrying `/gs` and `/gr` and
  the five inbox drops were worth more than a thin pass at both; the delta harvest above is
  therefore in-house only. **Dossiers newly covered in full: none.** The next sweep starts with the
  web sources and inherits an unchanged in-house bookmark.
- **⭐ Open task recorded rather than run:** the 2026-09-04 sweep read all ten of the account's
  proxies for the `FreeLibrary` defect. **The same ten need re-reading for the vtable defect** —
  which patch a shared slot and which return a wrapper. Any that patch are exposed on any Steam
  title. Not run here; it is a read of ten repos and deserves its own pass.

### 2026-09-09 (seventh sweep, morning, dev PC) — the in-house delta was this session's own `/gr` output, and the pad trap gained a documented half-explanation

**Delta window 2026-09-08 22:31 (the sixth sweep's own commit).** Ran inside a session that had
already completed `/gs` and `/gr`.

**⚠️ Independence caveat, stated plainly because it is the whole shape of this run.** Every game
repo was checked by commit timestamp against the sixth sweep's commit, and **the only in-house
changes since it are this same session's two `/gr` commits, made minutes earlier**
`[verified-numerically 2026-09-09]`. So the two in-house items generalised below were filed and
harvested by one session — the drop and the drain are not independent judgements, the same caveat
the sixth sweep recorded for a different reason. The eight repos that changed on 2026-09-08
(`alan-wake-vr`, `alice-madness-returns-vr`, `burnout-paradise-vr`, `doom-2016-vr`, `enslaved-vr`,
`mad-max-vr`, `prince-of-persia-2008-vr`, `the-evil-within-vr`, `unreal-gold-vr`) all changed
**before** that cutoff and were harvested by the sixth sweep; re-reading them here would have been
re-reading, not delta.

**Inbox drained: none — it was empty** (`README.md` only). **Filled: none, deliberately** — see the
last bullet.

**In-house, generalised up (2 items, both into `techniques/README.md`, both also folded into their
engine-family page):**

- **⭐ Read a public mod for how MANY levers it writes, not just which one.** From
  `visceral-re2-vr`. That project planned its movement-speed feature on a recorded conclusion that
  RE Engine locomotion is root-motion driven, so a motion-layer playback-rate clamp scales travel,
  leg cycle and footsteps together *"by construction"*. Two independent public implementations
  decline that assumption: both pair the layer write with a **return-value hook on the movement
  driver's own speed getter**, at the same factor
  `[reported 2026-09-09, from source, n=2 independent implementations]`. If one lever implied the
  other, neither author would have written both. The transferable rule is the **count of write
  sites**, which is cheaper to read than the API name and says something the API name cannot.
  Also into `engines/re-engine.md`, where "the animation rate drags travel with it" is now tagged
  `[hypothesis]` for this family. ⚠️ Evidence about the implementers, not a measurement of the
  engine.
- **A frame-breakdown "graphics study" documents PASSES, not CONVENTIONS.** From `doom-2016-vr`,
  whose critical path guesses a projection convention at one launch per guess. Three named sources
  were read against exactly that question — Courrèges' *DOOM (2016)*, Coenen's *DOOM Eternal*
  (id Tech 7) and the *idTech 666* SIGGRAPH talk — and **none documents reversed-Z, depth format,
  near/far handling or matrix layout** `[reported 2026-09-09, n=3 named sources]`. The boundary is
  the useful part: capture-based studies give the pass inventory and compositing order and cannot
  give the maths conventions, so the two question classes want different shelves. Also into
  `engines/id-tech-6.md`, pointing that project at its own `cramZNear` / `flipProjection` field
  names instead. ⚠️ A searched negative on named sources, not proof of absence.

**Web, checked (1 targeted source, chosen by the in-house delta rather than alphabetically):**

- **The virtual-pad trap gained a documented half-explanation — and the half it does not explain is
  the important one.** ViGEm's client API documents a readiness step between plugging a virtual
  target in and updating it (*"It may take some time before the target is ready to accept updates"*;
  early updates *"may return `TargetNotReady`"*) `[reported 2026-09-09]`. Every pad route should do
  that wait. **But the documented failure is an error return and the measured trap was a silent
  drop**, so the two are different symptoms: driver-not-ready predicts a failing update call,
  game-has-not-enumerated-yet predicts a succeeding one with the input still lost — and the measured
  case behaved like the second. The section now carries both candidates with the test that separates
  them, and **keeps the throwaway-press habit**: the wait removes a documented failure, the
  throwaway press covers the game-side half that no API reports. Retiring the habit on the strength
  of the wait would trade a measured protection for a documented one guarding something else.
  `[hypothesis]` that readiness timing explains any of the observed drop.

**Dossier coverage:** unchanged — no project's dossier needed a full read this run, because no
project changed inside the window.

**No drops filed, and the reason is a measurement rather than a preference.** This session's `/gs`
pass measured the estate's inbox backlog at **25 standing drops, 18 of them STALLED** — the owning
lane has committed in that repo since the drop landed — a stalled fraction that has gone 42% → 44%
→ **72%** across three sweeps `[measured 2026-09-09]`. The pad-readiness finding is engine-agnostic
and every project reads it from `techniques/README.md`, which is where it now lives; adding
per-project pointers would have enlarged a backlog that is currently the estate's sharpest problem
without telling anyone anything the library does not already say. **The bottleneck is draining, not
detection.**

### 2026-09-10 (eighth sweep, dev PC) — five drops drained, and the estate's most useful finding of the week was a file nobody had opened

In-house delta from 2026-09-09 (the seventh sweep's date). Ran in the same session as a `/gs` pass and
a `/gr` estate sweep, so one of the five drops drained here is that `/gr`'s own output.

**Inbox drained — five files, by explicit list, nothing globbed:**

| file | folded into |
| --- | --- |
| `2026-09-09-mod-a-shared-constant-register-can-carry-two-matrices.md` | `techniques` → *Stability is not identity* (new) |
| `2026-09-09-mod-an-inverse-pair-check-identifies-fields-but-not-major-order.md` | `techniques` → *An identity that the WRONG answer also satisfies* (new) |
| `2026-09-09-mod-a-shipped-game-can-hide-a-first-person-camera-in-a-second-input-ini.md` | `techniques` → *Enumerate EVERY input config…* (new) + `engines/unreal-1-3.md` (new §) |
| `2026-09-09b-mod-correction-read-those-inis-do-not-write-them.md` | folded **with** its target, as one section; the correction is inside it, not after it |
| `2026-09-10-gr-a-published-byte-signature-encodes-a-compiler-not-a-function.md` | `techniques` → the `DO_CHECK` section, new subsection + `engines/unreal-1-3.md` (new §) |

**The correction was read before anything was drained**, as the protocol requires — see the
`inbox/README.md` change below, which is why that mattered more than usual this time.

**What was generalised up, and from where:**

- **`alice-madness-returns-vr` → *Stability is not identity*.** A D3D9 proxy read `p00` from
  `SetVertexShaderConstantF(StartRegister=0)`, cached it, and found it stable to four decimals across
  33,300 frames. Two matrices shared that register; the periodic report sampled the wrong one, whose
  `p00` was **506× smaller** than the camera's, and a whole disparity derivation was built on it
  before the phantom "505.8× scale factor" was withdrawn `[disproved 2026-09-09]`. Carries the cheap
  defence (`|row3.xyz| == 1` and `row0 ⊥ row3`, with `|row0|/|row3|` scale-free so it reads `p00`
  *through* a scale), its known limit (a narrow-FOV camera passes), and the half that transfers
  furthest: **report the spread, not a cached "the" value**, and **a diagnostic that states a
  conclusion needs a test on the branch that picks the conclusion.**
- **`doom-2016-vr` → *An identity that the WRONG answer also satisfies*.** The
  `projection × inverse-projection = I` check rejects **200,000 of 200,000** random pairs and is a
  genuinely strong field identification — and **cannot separate a transposed inverse near a unit near
  plane**, because `d = zn·c` makes the inverse's lower-right block nearly symmetric there (error
  1e-4 at `zn=1`, 19 at `zn=0.05`). Generalised as: of any consistency check, ask **which wrong
  answers also pass** before quoting what it establishes.
- **`alice-madness-returns-vr` → *Enumerate EVERY input config the game ships*.** The estate's most
  useful single finding this week: a **working first-person camera in the retail build, on the `T`
  key**, in `AliceControlLayout.ini` — a second file in a directory the project had read several
  times, on a project that had spent four sessions on camera control. The generalised half is that
  *"the console is absent"* does not imply *"the commands are unreachable"*: **a key binding naming
  an engine command is a command channel with no console in the path.** Its correction is folded in
  as part of the same section rather than appended: **reading is not writing** — added rows were
  ignored, proven by moving a command *known to work* onto a free key and watching it do nothing
  `[disproved 2026-09-09]`.
- **`enslaved-vr` → the `DO_CHECK` section, and the ordering it left open is now measured.** The
  `unrealsdk` published `ProcessEvent` prologue **matched exactly one function in 23 MB and it was
  the wrong one** — one `push imm32` not two (older `_except_handler3` frame), `sub esp,0x54` not
  `0x50`. **A prologue pattern encodes a compiler's exception scheme and a build's frame size, not
  the function**, and its failure mode reads as *"the function is absent"* rather than *"wrong
  compiler"*. The assertion route found it in one pass. Also recorded: **a derived vtable index of 64
  that sat neatly between the two published values (60, 67) is an artefact** `[disproved 2026-09-09]`
  — plausibility was doing the verification.

**Web sweep — one targeted search, and it changed a claim I was about to publish.** Checked public
UE3 binding documentation (BeyondUnreal / Unreal Wiki, Epic's developer forums) against the input-ini
finding. **`ControlLayout.ini` and its `KeyBindArray` row syntax are not a stock UE3 convention** —
the documented home is `<Game>Input.ini` under `[Engine.Input]`, with `DefaultInput.ini` as the
shipped template `[reported 2026-09-10]`. That downgrades "look for a second file like Alice's" and
**upgrades the glob**: the transferable part is that a studio may put the half you need somewhere the
engine docs never mention, so search by vocabulary, never by filename. Both the technique section and
the UE3 page say so explicitly. The rest of `watch-list.md` was **not** re-checked this pass — the
in-house delta was large enough to fill the sweep, and saying so is more useful than a thin pass over
everything.

**⚠️ One defect fixed in this repo's own process docs.** `inbox/README.md` told curators to run
`grep -rn "^Supersedes:"`, which **cannot see a header written in bold** — `**Supersedes:** …`, which
markdown renders identically and nothing forbids. Six files estate-wide use the bold form
`[reported 2026-09-08]`. `/gs` fixed this inside its own automated check on 2026-09-08, after a real
correction was missed that way; **the human-facing instruction was never updated to match**, so a
curator following this repo's README could still drain a claim and meet its withdrawal afterwards.
Now `grep -rniE "^\*{0,2}Supersedes:"`, verified to match both forms. Author guidance is unchanged —
write it plain — but the check must not depend on the author getting that right.

**Dossiers/topics read by delta:** `alice-madness-returns-vr`, `doom-2016-vr`, `enslaved-vr` (the
changed material behind the four drops). Every other project repo was pulled; none had
`engine-research`/`external-research` changes in the window that were not already represented by a
drop.

**Inboxes filled: none.** Two candidates were considered and rejected on purpose. The UE3 input-config
rule would go to `enslaved-vr` — but that project's `engine-research/inbox/` **already holds both the
finding and its correction**, dropped there directly by the `/lm` session on 2026-09-09, so a pointer
would be a duplicate. And nothing in this pass answered a dead end in a project not already holding
the drop it came from. **The estate's bottleneck remains draining, not detection** — 36 undrained
files at this morning's `/gs`, 15 of them stalled.

### 2026-09-11 (ninth sweep, dev PC) — the headset round produced a structural finding, not a list of bugs

Delta since the eighth sweep (2026-09-10). Run alongside `/gs` and `/gr` in one session, in that order.

**In-house delta: the 2026-09-10 evening headset round on the home PC — eight games worn back to back,
102 commits in the window.** Eight project boards changed. That is the entire harvest for this sweep,
and it was unusually productive because **three unrelated engines produced the same defect on the same
evening**, which is precisely the signal this library exists to catch.

#### What was generalised up, and out of which projects

1. **⭐⭐ `techniques/` → new: "A frame has at least THREE stereo regimes, and one transform cannot
   serve all of them."** Out of `unreal-gold-vr` (UE1: screen-space 2D given **no** transform — `DrawTile`
   maps to full-window clip space, so HUD/explosions/projectiles draw once across the window),
   `XIII2003-vr` (UE2: screen-space 2D given the **world's** transform — the HUD and an objective marker
   slide and refuse to fuse) and `far-cry-2-vr` (Dunia: the **near-field viewmodel** given the world's
   transform — two guns at a realistic IPD, with per-eye parity measured healthy in the same run).
   Written as a symptom table — regime × correct treatment × what it looks like when it gets the world's
   transform × what it looks like when it gets none — plus the reason one global separation cannot work
   (disparity is a function of distance *in the projection that draws it*), and a still-head diagnostic
   that separates the three before any code.
   ⚠️ **One honest complication recorded in the section:** the UE1 behaviour is **byte-identical to a
   simplification this library already recommends on purpose** during a flat side-by-side proof. A
   deliberate choice and a bug can be the same code; the section now says to write down which one you
   shipped.
2. **⭐ The same section, extended from first-party sources by the same session's `/gr` work** — and the
   three-bucket structure arrived **independently** from NVIDIA's archived *3D Vision Automatic*
   documentation, which states the rule outright (*"to render an object without separation … render
   these objects at convergence depth"*, and world-referenced HUD at *"an apparent depth value"*
   matching its object). Added: that **"no offset" is NOT the rule** (it pins 2D at exact screen depth,
   which is what 3D Vision does by accident and is uncomfortable) so a 2D bucket needs a **third**
   treatment; the community convention of **exposing HUD depth on a key rather than hard-coding it**;
   3Dmigoto's **Auto Crosshair** as the published per-frame depth-finder for world-anchored UI; and
   **two detection rules** — identify ortho from the matrix (`m32 == 0`, `m33 == 1`), **but
   `D3DFVF_XYZRHW` pre-transformed vertices bypass the transform pipeline entirely and cannot be
   stereoised by any matrix edit**, which no amount of matrix inspection will reveal.
3. **⭐⭐ The same section, new end-state subsection: "it is a quad in the world."** Out of
   **UT99 Quest** (GhwstVR, 2026) — the only Unreal-family project found that actually ships stereo —
   which renders the 2D layer once and maps it to a plane in the world, with the controller pointer
   running the mapping backwards for clicks; and **OpenXR's `XrCompositionLayerQuad`**, the standardised
   form of the same construct. Recorded with **why it dominates** (rendered once so there is no eye
   state in the 2D path; correct by construction; comfortable by placement; pointer input for free) and
   with its honest unpaid cost in that project's own words. ⭐ **New library-level point:** a project
   already on OpenXR can use that layer type **directly**, which a half-SBS-to-desktop-compositor path
   cannot — a reason to prefer OpenXR beyond per-view poses, and it had not been written down here.
4. **⭐⭐ The structural root cause, now stated as a reusable move:** the fixed-function-era render APIs
   have **no eye parameter anywhere**, so a stereo implementation must carry that state itself — and
   whatever carries it becomes the thing 2D draws silently miss. **But UE1 turned out to provide the
   handle already:** `FSceneNode` carries `XB`/`YB` ("offset of top-left active viewport"), the engine's
   own sub-rect for editor panes, mirrors and warp-zone child frames, and **XOpenGLDrv and
   UT99VulkanDrv both position 2D relative to the current frame's centre inside the current frame's
   viewport rather than the window.** Generalised as: **before inventing eye-state, look for a
   sub-viewport, split-screen, mirror or render-to-texture concept the engine already has** — an engine
   that ever supported split-screen or a rear-view mirror already has a per-region view context, and
   routing the eyes through it fixes every 2D path at once instead of one entry point at a time.
5. **⭐⭐ `techniques/` → "The void behind the player" — the claim is upgraded from one project to a
   law.** Until now it rested on `psychonauts-vr` alone (UE2), which made it a well-measured anecdote.
   **It reproduced on `far-cry-2-vr` (Dunia)** — unrelated engine, renderer generation and injection
   route. ⚠️ **And the symptom differs in a way that matters for diagnosis:** Psychonauts gave a
   hard-edged black field; Far Cry 2 gave **ground and sky with no objects**, because a renderer that
   culls per-object while drawing terrain and skybox globally leaves a *populated-looking* scene with
   its contents missing — far easier to misread as streaming or LOD. **So the razor-straight black edge
   is no longer the entry condition for this diagnosis**; the appearance-independent test is "does the
   missing content appear when you turn the game's own camera to the same angle?"
6. **⭐ `techniques/` → new: "Your driver must write its VR verdict to a FILE."** Out of `XIII2003-vr`
   (a VR host logging only through `OutputDebugString` — invisible without attaching a debugger, which
   is exactly what you are not doing in a headset) and `unreal-gold-vr` (a status command printing to an
   in-game console that renders nothing, in a game whose log file is **buffered** and therefore 0 bytes
   until the process exits). **Both mods were working or nearly working and the session could not tell.**
   Corollary recorded separately because it bit one of them twice: **a buffered log is not a log during
   the session** — every mid-session reading taken from it was taken from nothing.
7. **`techniques/` → "Three rules that belong beside every `SendInput`" (was Two).** Drained from the
   inbox — see below.
8. **`engines/unreal-1-3.md`** — new family section carrying the UE1 `FSceneNode` answer, the `Z`-vs-`Span`
   discriminator (with SurrealEngine's split between HUD tiles at `Z = 1.0` and world coronas through
   `DrawTile` with real depth, and the explicit caveat that **the retail 227 `URender` is unproven**),
   XOpenGLDrv's `NoDrawTile` as a zero-code classification test, and four documented **absences**:
   227k's notes add nothing device-side for stereo; **no public UE1 or UE2 render device does stereo at
   all**; UE2's `FRenderInterface`/`D3D8Drv` internals are undocumented; and **no HelixMod or 3Dmigoto
   fix exists for any UE2 game** because both tools are D3D9/D3D11.
9. **`engines/dunia.md`** — new section on the first headset run, plus the public prior art that changes
   the cost of the work: **vorpX's DirectVR reportedly works in Far Cry 2** (so something already
   locates a Dunia camera-rotation address) **and weapons "not in scale" is already a known vorpX
   symptom in this game**; DHR's 2013 HelixMod fix, which notably does *not* claim to fix the weapon;
   and **FoxAhead's Far Cry 2 Multi Fixer, which patches Dunia in process memory at runtime** — a
   precedent and a collision check for anyone patching this engine.

#### Inbox drained — one file, by explicit name

`ls inbox/` returned exactly one file besides `README.md`, recorded before folding anything in and
deleted by name only:

- `2026-09-10-mod-sendinput-returns-zero-when-the-struct-size-is-wrong.md` (from `/lm`,
  `manhunt-2003-vr`, dev PC) → folded into `techniques/` as the **third** rule beside every `SendInput`.
  The mechanism: `INPUT` is **28 bytes at 32-bit and 40 at 64-bit**, so a hand-written size makes
  `SendInput` **return 0 with `GetLastError() == 87` and insert nothing**, and a 64-bit scripting host
  against 32-bit sample code makes that the *default* outcome rather than an unusual slip. **The rule
  kept is the second half** — assert the return value equals the number of events passed, every call —
  with its cost recorded: the false conclusion was plausible *and* reproducible, it motivated building
  an in-process DirectInput hook, and **every `SendInput` result on that project across six weeks had
  to be withdrawn at once; not one had been a test.** Folded in beside the existing UIPI and
  pointer-ballistics rules, which share its shape.

⭐ **`Supersedes:` check ran first** (`grep -rn "^Supersedes:" inbox/ --exclude=README.md`) — none, so
no correction risked being drained after the claim it withdraws.

#### No drops filed down — and that is a judgement, not an omission

This sweep produced nothing to hand down that was not already landing in the same projects from the
same session's `/gr` pass, which filed four `engine-research/inbox/` drops of its own
(`visceral-re2-vr`, `far-cry-2-vr`, `unreal-gold-vr`, `XIII2003-vr`). Duplicating any of it here would
put two files in one inbox for one finding, which the one-inbox-per-finding rule exists to prevent.

#### Coverage bookmark for the next sweep

Dossiers read in full this pass: none — the delta was board files and this morning's `/gr` output, not
dossiers. Projects whose boards changed in the window and were read: `alice-madness-returns-vr`,
`XIII2003-vr`, `unreal-gold-vr`, `far-cry-2-vr`, `visceral-re2-vr`, `re-village-scope-vr`,
`psychonauts-vr`, `enslaved-vr`, `doom-2016-vr`, `manhunt-2003-vr`, `mad-max-vr`. **Still never covered
in full by any sweep:** `the-evil-within-vr`, `prince-of-persia-2008-vr`, `alan-wake-vr`,
`burnout-paradise-vr`.

#### ⚠️ Web sources: three refused automated fetch, and that is not a negative result

Recorded so nobody treats them as checked-and-empty: the two **MTBS3D** pages documenting Vireio
Perception's 2.x HUD/GUI depth modes, and the **ModDB** D3D9DrvRTX page, all returned **HTTP 403**.
Vireio's `D3DProxyDeviceUnreal` is the closest public relative to this account's two patched Unreal
render devices, so that is a live browser lead, not an absence. Two further pages — bo3b's *Canonical
Stereo Code* (404 at the indexed URL) and CryEngine's *Tips, Tricks and Experiences using Stereo-3d*
(now redirects) — were read only via search-index snippets, and the claims resting on them are flagged
as weaker sourcing where they appear.

**Estate note, unchanged in direction but worse in degree:** this morning's `/gs` counted **24 undrained
inbox files, 19 of them STALLED** — the highest stalled count that log has recorded. **The bottleneck
remains draining, not detection**, and this sweep deliberately added nothing to it.

### 2026-09-17 (tenth sweep, HOME PC) — a week of first looks turned "the engine has stereo code" into four different claims

**Window:** since the 2026-09-11 sweep. **Clone root:** this machine's `-sr` root held 22 of 38 repos;
the 16 missing game repos were added by `git clone --local` from the canonical root (origin re-pointed
at GitHub), so this sweep could see the whole estate.

#### In-house delta

32 game repos had `engine-research/` or `external-research/` changes in the window; the heaviest were
`re-village-scope-vr` (30 commits), `visceral-re2-vr` (17), `dead-space-2-vr` (11), `the-darkness-vr`
and `XIII2003-vr` and `alice-madness-returns-vr` (8 each). Sixteen projects are **new since the last
sweep**, mostly at M0 (first static look). Read this pass: the identity/status and stereo/VR/renderer
lines of all sixteen new dossiers; `condemned-2-vr` §1–4 and `the-darkness-vr` §1–6 in full. **Not read
beyond their status lines:** the re-village, visceral, XIII, Alice and manhunt deltas — next sweep's
first job.

#### Generalised up

1. **`techniques/` → proxy exports, three new sub-sections:** a dynamic lookup whose caller never checks
   for NULL crashes at start-up with fault offset 0 (from `dead-space-2-vr`), with the account-wide audit
   of `d3d9` proxy export counts (1/1/1/2/9/17); an export called by `AcGenral.dll` **before `DllMain`**
   on two engines (from `prey-2017-vr`, `deus-ex-mankind-divided-vr`); and the self-test-outside-the-game
   rule.
2. **`techniques/` → dormant stereo paths:** four kinds of leftover stereo/VR code, each with its own
   first test — dead-driver toggle (`hard-reset-vr`), runtime interface missing one module (`portal-vr`),
   gameplay-only VR code (`metro-exodus-vr`), shader stereo term (`tomb-raider-2013-vr`).
3. **`techniques/` → new section:** windowed mode by config/registry/command line, never the in-game
   menu, with the per-engine routes from the six 2026-09-17 first live looks.
4. **New family page `engines/rexglue-static-recomp.md`** (Condemned 2, The Darkness): the route, the two
   seams (output at `IssueSwap`, render at the constant-register write), and the practical traps.
5. **`engines/criterion-burnout.md`:** first shared findings — a passive `d3d11` proxy loads under
   Denuvo; windowed config location. Family tables for UE1–3, Dunia and RenderWare gained their new
   siblings; `engines-index.md` gained ten engine rows.
6. **New case study `case-studies/mgs5vr-and-fnvvr.md`**, credited in `ATTRIBUTION.md`; both repos
   confirmed public via the GitHub API (MGS5VR MIT, fnvvr unlicensed).

#### Inbox drained — three files, by explicit name

`2026-09-14-mod-d3d9-proxy-must-export-all-17.md` → item 1 ·
`2026-09-16-mod-lessons-from-mgs5vr-and-fnvvr.md` → item 6 ·
`2026-09-17-mod-dxgi-proxy-early-call-and-windowed-routes.md` → items 1, 3, 5.
`Supersedes:` check ran first: none.

#### Web

- Watch-list tool releases (UEVR, REFramework, geo-11, starfield2vr, anvilengine2vr, vrframework):
  **no new release since the last sweep.** ReXGlue SDK: nightly builds continue (latest 2026-09-15).
- ReXGlue coverage (readonlymemo interview and others) confirms the Xenia GPU backend lineage
  `[reported]`; **no VR/OpenXR work on ReXGlue found.**
- Tomb Raider 2013's official 3D Vision support and a geo-11 re-enable how-to found →
  **dropped to `tomb-raider-2013-vr/engine-research/inbox/`**. ⚠️ The MTBS3D how-to returned **HTTP 403**
  to automated fetch — a browser lead, not a negative.
- `Demez/SourceEngineVR` (OpenVR base code for Source SDK mods) checked for Portal: it is SDK-mod code,
  not a `sourcevr.dll` replacement for retail Portal, so no drop.

#### Coverage bookmark

Never covered in full by any sweep: `the-evil-within-vr`, `prince-of-persia-2008-vr`, `alan-wake-vr`,
`burnout-paradise-vr`, and all sixteen new projects except `condemned-2-vr` and `the-darkness-vr`.

### 2026-09-23 (eleventh sweep, HOME PC) — the VR Modding Playbook, and one fault shape found in four places

**Window:** since the 2026-09-17 sweep. Run straight after a `/gs` and an estate-wide `/gr` in the same
session, at the user's request, with the instruction to dig into phunkaeg's VR Modding Playbook.
**Clone root:** this machine's `-sr` root holds every game repo on the account (only `mod-ideas`, not a
game, and the frozen `XIII2003-vr-dev-archive` are absent).

#### Watch-list sources

UEVR (last release 1.05, repo pushed 2026-08-30), REFramework (nightly 01424, 2026-09-16; no commits
since 2026-09-17), starfield2vr (unchanged since May), OldUnreal (227k_15, 2026-08-16), vrframework
(unchanged since June), fholger's OpenXR-Simulator (unchanged since March): **nothing new since the last
sweep.** Two sources added to the core table: the VR Modding Playbook and the OpenXR-Simulator forks.

#### In-house delta

Curated-file changes in 31 game repos, almost all `external-research/INDEX.md` stamps and the
2026-09-17 and 2026-09-23 `/gr` topics. Dossier changes read this pass: `re-village-scope-vr` (+3,123
lines; the section headings of §9aa–§9co, and §9bd–§9bo, §9cl, §9cn, §9co in substance),
`the-darkness-vr` (+515; the 2026-09-18 stereo and lighting sections), `far-cry-2-vr` (the 2026-09-19
#1253 correction and its "why four flags failed" note). **Not read:** `silent-hill-2-remake-vr`'s first
dossier, and the visceral, XIII, Alice and manhunt deltas the last sweep also deferred — next sweep's
first job.

#### Generalised up

1. **`techniques/` → four new sections:** *anything that must match between the eyes must advance once
   per frame* (CyberpunkVR Port, KisakCOD-VR via theHunter VR's notes, the playbook's ch14, and our
   `the-darkness-vr`); *two things that must agree must travel as one snapshot* (theHunter VR's flicker
   post-mortem, three `re-village-scope-vr` instances §9cl/§9cn/§9co, FC2VR's R4a, playbook
   FAIL-STR-062); *an eye offset inside the projection is invisible to CPU decisions* (`the-darkness-vr`
   plus the playbook's ch15); *a read-only hook on the hot path of your own feature is not read-only*
   and *find the step that builds the thing* (both `re-village-scope-vr`).
2. **`techniques/` → third-party stereo fixes** gained the 7-of-14 count from the 2026-09-17 `/gr`.
3. **`runtime-layers/` → two new sections:** headset-free OpenXR testing (fholger and forks, the MCP
   server, the probe pattern) and PureDark's AFW frame warping.
4. **Engine pages:** `unreal-1-3.md` (BL1GOTYVR's UE3 seams: never Draw twice, the two-view family),
   `avalanche.md` (theHunter VR on Apex), `dunia.md` (the playbook's Far Cry 2 chapter),
   `re-engine.md` (bullet spread built into the bullet; the read-only hook; RE4's scope camera),
   `rexglue-static-recomp.md` (The Darkness's offset-in-camera and world-hold; the Jupiter EX prior art
   for Condemned 2). New sections were placed inside "Shared findings", above "See also".
5. **New page `landscape/vr-modding-playbook.md`**: what the playbook holds, how its evidence grades
   map to our tags, its three most transferable ideas, and which of our projects it touches.

#### Inbox drained — nine files, by explicit name

`2026-09-17-gr-existing-3d-vision-fixes-as-static-camera-oracles.md` → item 2 ·
`2026-09-17-gr-fholger-openxr-simulator-mit.md` → item 3 ·
`2026-09-17-gr-second-engine-camera-stereo-and-shared-per-frame-state.md` → item 1 ·
`2026-09-18-mod-webhead2oo9-github-sweep.md` → item 3 (§1–§3; §4–§6 left out as not flat-to-VR, except
the probe pattern) ·
`2026-09-21-mod-a-read-only-lua-hook-on-a-per-frame-function-broke-the-feature-it-watched.md` → items 1, 4 ·
`2026-09-21-mod-puredark-afw-what-it-is-and-the-socket-it-exposes.md` → item 3 ·
`2026-09-21-mod-re-engine-bullet-spread-is-a-rotation-swapped-in-before-the-bullet-is-built.md` → items 1, 4 ·
`2026-09-23-gr-ue3-double-draw-corrupts-the-heap-and-a-two-view-family-does-not.md` → item 4 ·
`2026-09-23-mod-phunkaeg-vr-modding-playbook-and-desloppify.md` → item 5.

#### Dropped into other inboxes

None this sweep: every per-game hand-off from the playbook was already filed by the `/gr` pass an hour
earlier (borderlands, tomb-raider-2013 engine-research drops; seven external-research topics).

### 2026-09-29 (twelfth sweep, dev PC) — five lessons from one day of live work, two of them seen twice

- **Inbox:** empty; nothing to drain.
- **Changed since 2026-09-23:** re-village-scope-vr (37 commits in the research lanes), visceral-re2-vr (12),
  silent-hill-2-remake-vr (11), prototype-vr (7), manhunt-2003-vr (4), alice-madness-returns-vr (3),
  burnout-paradise-vr (3), the-darkness-vr (3), enslaved-vr (2), alan-wake-vr, doom-2016-vr, tomb-raider-2013-vr,
  unreal-gold-vr and witcher-2-vr (1 each). Read in depth: the 2026-09-29 changes to the prototype, manhunt, enslaved,
  alice and burnout dossiers and notes (the same day's `/gr` pass had just read them). Not read this sweep: the
  re-village, visceral, silent-hill-2, the-darkness and witcher-2 deltas; start there next time.
- **Generalised up into `docs/techniques/README.md`:** dirty-register constant windows (prototype-vr dossier §6);
  the world-space post-camera pose slot and `inv(C)·H·C` (prototype-vr, `modding-notes/2026-09-29b-...`);
  screen-space passes keeping the unedited camera (burnout-paradise-vr + alice-madness-returns-vr, the second
  sighting); vetting a render pass before re-running it per eye (manhunt-2003-vr dossier §11n); counting pools
  before a D3D9Ex plan (enslaved-vr); three window measurements that lie (prototype, manhunt, enslaved).
  One-line pointers added to `docs/engines/renderware.md`, `unreal-1-3.md` and `criterion-burnout.md`.
- **Web:** the same day's `/gr` checked the watch-list VR mods: KHARVOX 1.11 released (2026-09-29), Unreal Revived
  0.9.0 (2026-09-25), BL1GOTYVR unchanged since 0.5.6.6, SH2R-UEVR unchanged since 2024, and a new Prey VR mod
  (phunkaeg/PreyVR, OpenXR, created 2026-09-10); drops went to those games' `engine-research/inbox/`. No other
  watch-list source was re-read this sweep.
- **Drops filed by this sweep:** none.

#### 2026-09-29 addendum (second pass)

The five deltas the main sweep left unread, read now (`git log --since=2026-09-23` over each repo's research lanes):

- **Read:** `re-village-scope-vr` dossier §9cx–§9db, `modding-notes/2026-09-26-*` and `2026-09-27-the-golden-glass-is-beaten.md`,
  `external-research/topics/2026-09-29-reframework-writes-fov-only-on-the-primary-camera.md`; `visceral-re2-vr`
  `modding-notes/2026-09-24-the-aim-hunch-is-a-lookat-profile.md` (09-24/25 additions), `2026-09-26-the-running-shake-was-the-old-dlss-reframework.md`,
  `2026-09-27-the-gun-swing-is-the-shot-kick-on-lowered-arms.md`, `2026-09-27-one-title-background-nine-rounds.md`;
  `silent-hill-2-remake-vr` dossier §9–§15c; `the-darkness-vr` dossier (2026-09-27/28 additions); `witcher-2-vr` dossier
  (scripts unpacked, free camera and console commands).
- **Generalised into `docs/techniques/README.md`** (seven new sections before "Sources"): a fixed per-frame cost is our
  own code first (re-village §9cy); copy a shared intermediate target mid-frame at its barrier exit (re-village §9db);
  list our own loops and hotkeys before an A/B (re-village golden-glass note + visceral aim-hunch note — two projects);
  measuring what the wearer sees (visceral aim-hunch note, second sighting in re-village); choose the eye per packet
  (the-darkness dossier 2026-09-28); a clean reinstall is not clean (visceral running-shake note); headset frame-rate
  readings that mislead, with the UE5/UEVR specifics (silent-hill-2 §14–§15c). The Darkness's window-border crop also
  went into "three ways a window lies" as a pixel-work footnote.
- **Generalised into `docs/engines/re-engine.md`:** a cloned camera's ungraded target, RetroFilm grain, the upscaler's
  `MainCamera` filter, the golden highlights and the barrel near plane (re-village §9cx–§9db + the /gr topic); RE2's
  additive shot kicks and the owed callback (visceral 2026-09-27 notes).
- **Left in their repos:** Witcher 2's script and console findings (one game, REDengine 1, no family page); Silent
  Hill 2's bone names, community-profile study and the Ultra+ licence note; Visceral's dirty-hands Record system and
  port map.
- **Credit:** ATTRIBUTION.md gained a 2026-09-29 first-party paragraph and Intel's PresentMon. **Drops filed:** none.

### 2026-10-04 (thirteenth sweep, dev PC) — two patterns confirmed in a second game, and a tool that wakes shipped stereo

- **Root:** the `-sr` clone root was missing nine game repos (borderlands-goty, bulletstorm, deus-ex-md,
  far-cry-3-bd, heavy-rain, prey-2017, visceral-re3/re7/re8); cloned locally and re-pointed at GitHub.
- **Inbox drained (2):** `2026-09-30-mod-vr-grip-steers-by-animated-socket.md` (modding, visceral-re2-vr) and
  `2026-10-04-gr-wiz3d-revives-shipped-stereo-paths.md` (the same day's `/gr`).
- **Changed since 2026-09-29 (research lanes):** visceral-re2-vr (9), tomb-raider-2013-vr (5), mad-max-vr (5),
  prototype-vr (4), enslaved-vr (4), death-stranding-vr (3), burnout-paradise-vr (3), hard-reset-vr (2),
  bulletstorm-vr (2), and one each in witcher-2, the-evil-within, silent-hill-2-remake, re-village-scope,
  prince-of-persia-2008, prey-2017. Read in depth: the hard-reset, death-stranding, visceral-re2 (§8g.6 and the
  10-02 swing notes), tomb-raider and enslaved deltas. **Not read this sweep:** the prototype (HUD markers,
  WorldToScreen), burnout (car shadow blob), bulletstorm (CalcSceneView), the-evil-within (tilt) and witcher-2
  (DZIP writer) deltas; start there next time.
- **Generalised into `docs/techniques/README.md`** (two new sections before "Sources"): *waking a game's shipped
  vendor stereo through a stand-in vendor library* (hard-reset-vr dossier 2026-10-01; tomb-raider-2013-vr topic,
  checked 2026-10-04; death-stranding-vr's stubbed stereo setting as the counter-example; wiz3D); *a two-hand grip
  that aims along an animated socket* (re-village-scope-vr §9cf/§9cg + board 2026-10-01; visceral-re2-vr §8g.6, now
  worn in both games).
- **Engine pages:** `re-engine.md` gained the grip bullet; `unreal-1-3.md` gained "where the view is decided each
  tick" (enslaved-vr §9h, the BL1GOTYVR write-draw-restore shape, and the `eventXxx()` thunk count for the
  `ProcessEvent` slot).
- **Web:** the same day's `/gr` re-checked the watched VR mods (PreyVR has public preview builds; the others
  unchanged) and read effcol's wiz3D and TombRaiderVR's build files; nothing further searched here.
- **Credit:** ATTRIBUTION.md gained effcol (wiz3D, and the iZ3D developers), farmerarmor's TombRaiderVR, and a
  2026-10-04 first-party paragraph. **Drops filed:** none.

### 2026-10-11 (fourteenth sweep, dev PC) — the SteamVR 32-bit line corrected, two hand-over lessons

- **Inbox drained (2):** `2026-10-07-gr-steamvr-now-ships-32-bit-openxr.md` and
  `2026-10-08-gs-dunia-page-repeats-the-32-bit-steamvr-claim.md`, read together (both `Supersedes:`). Re-checked on
  the web first: SteamVR 2.17 added 32-bit OpenXR. Corrected in `docs/runtime-layers/README.md` (both places) and
  `docs/engines/dunia.md`; no other copy left in `docs/`. The Far Cry 2 dossier copy is modding's (its drop waits).
- **Changed since 2026-10-04 (research lanes):** hard-reset-vr (20), alan-wake-vr (11), the-evil-within-vr (9),
  visceral-re2-vr (9), far-cry-3-blood-dragon-vr (8), metro-exodus-vr (7), alice (6), bulletstorm (6), enslaved (5),
  heavy-rain (4), plus INDEX stamps elsewhere and a new `visceral-re3-vr/external-research/`. Read: the hard-reset,
  metro, alan-wake, FC3BD, TEW and enslaved dossier commit trail, and the hard-reset hand-over and metro keyed-mutex
  sections in full. **Not read:** alice, bulletstorm, burnout, XIII, psychonauts, heavy-rain deltas; start there.
- **Generalised into `docs/techniques/README.md`:** *gate the D3D9 lock on an event query* (hard-reset-vr dossier,
  "Hand-over speed": 14 ms to 1.1 ms), next to the D3D8 readback bullet it refines; *a game's D3D11 device can refuse
  keyed-mutex textures* (metro-exodus-vr dossier, 2026-10-07/08), next to the D3D9 keyed-mutex bullet.
- **Seen in four games this window, not written up as new:** head tracking working in the OpenXR simulator first
  (hard-reset, alan-wake, the-evil-within, enslaved). It is the estate's declared route, already in the library.
- **Web:** UEVR (still 1.05), OpenXR SDK (1.1.63, already known), dxwrapper (unchanged), REFramework (nightly-01432,
  2026-10-11: RE9 world_to_screen, session log kept across restarts; nothing estate-wide). The same day's `/gr`
  re-checked the watched VR mods (BL1GOTYVR now V0.5.7.1).
- **Credit:** ATTRIBUTION.md gained GamingOnLinux and VR.org. **Drops filed:** none.

### 2026-10-16 (fifteenth sweep, dev PC) — the headset's own lens through the engine's own input, and three hand-overs

- **Inbox drained (3), by name:** `2026-10-12-mod-old-msvcp140-in-game-folder-crashes-openxr-runtimes.md` → new
  section in `docs/runtime-layers/README.md`; `2026-10-15-mod-reframework-single-frame-multipass-with-dlss.md` →
  `docs/engines/re-engine.md`; `2026-10-15-mod-xbox360-lithtech-world-unit-and-offcentre-view.md` →
  `docs/engines/rexglue-static-recomp.md` and `docs/techniques/README.md`. No `Supersedes:` lines among them.
- **Changed since 2026-10-11 (research lanes):** mad-max-vr (25), manhunt-2003-vr (12), witcher-2-vr (6),
  metro-exodus-vr (6), condemned-2-vr (6), deus-ex-mankind-divided-vr (5), the-darkness-vr (4), hard-reset-vr (3),
  death-stranding-vr (3), and smaller ones. Read: commit subjects for the top six, and the per-eye-lens sections of the
  mad-max, manhunt, metro and condemned-2 dossiers, the death-stranding §4/§6 injection lines, and the PoP note of
  2026-10-16. **Not read:** deus-ex (its own side-by-side 3D mode, 2026-10-15) and the-darkness deltas; start there.
- **Generalised into `docs/techniques/README.md`:** *look for the engine's own offset input before building an
  off-axis matrix* (condemned-2-vr §8a, manhunt-2003-vr 2026-10-12, with metro-exodus-vr and mad-max-vr as the
  contrasting cases); *a compiler DLL in the folder is not proof the game compiles at run time* (death-stranding-vr
  dossier, 2026-10-16), added to the shader-compile section; *when the expected result looks like a fallback, swap in
  something that cannot* (prince-of-persia-2008-vr, 2026-10-16 note); and a follow-up on the 2026-09-07 DirectInput
  correction (same title: hardware scancodes passed the title screen once the window was proven to be in front).
- **Watch list (light pass):** REFramework-nightly last pushed 2026-10-11, UEVR-nightly 2026-08-30, the three
  OpenXR-Simulator repos unchanged since 2026-09-22 or earlier; nothing new to fold. BL1GOTYVR's V0.5.7.3 was handled
  by today's `/gr`.
- **Drops filed:** none. **Inboxes dropped into:** none.

### 2026-10-23 (sixteenth sweep, dev PC) — Hard Reset's lessons, the live-game MCP servers, one inbox drained

- **Inbox drained (1), by name:** `2026-10-17-mod-rea-reverse-engineering-mcp.md` → `docs/techniques/README.md`
  ("Ask the running engine itself"). No `Supersedes:` lines.
- **Changed since 2026-10-16 (research lanes):** hard-reset-vr (14 commits, dossier +206 lines), witcher-2-vr (7),
  visceral-re2-vr (4), death-stranding-vr (4); most other repos had only the 2026-10-23 e-mail clean-up. Read: the
  Hard Reset dossier delta in full, the Witcher 2 camera/console and archive-hash sections, RE2's two menu-flicker
  frames and the title-rain cause, Death Stranding's windowed/proxy lines, and (owed from the last sweep) Deus Ex's
  side-by-side 3D and camera-finder lines. The Darkness had only an inbox drop.
- **Generalised into `docs/techniques/README.md`:** move the game's scissor rectangle with a panel HUD; input that keeps
  working without focus, and the latched-post trap; per-frame pose source for jitter checks; world-space skinned view
  models and shader-role gating (all hard-reset-vr dossier, 2026-10-17); the live type-database MCP servers (RE Engine
  MCP, UEVR-MCP) and REA; Deus Ex's own side-by-side mode added to the shipped-stereo section
  (deus-ex-mankind-divided-vr dossier, 2026-10-15).
- **Into `docs/engines/re-engine.md`:** RE Engine MCP; the scratch-page nesting counter behind RE2's title-rain crash
  (visceral-re2-vr dossier, 2026-10-17); REFramework's single download.
- **Left in their projects (one-offs):** Witcher 2's remote-console camera steering and DZIP table hash (REDengine 2,
  no sibling project); Death Stranding's settings.cfg window and d3dcompiler proxy.
- **Watch list (light pass):** REFramework-nightly nightly-01433 (2026-10-21; single `REFramework.zip` since at least
  2026-09-10), UEVR-nightly unchanged since 2026-08-30, the three OpenXR-Simulator repos unchanged since 2026-09-22 or
  earlier, uevr-mcp last pushed 2026-06-15, re-engine-mcp 2026-03-11.
- **Credit:** techniques Sources gained Hard Reset VR, praydog (RE Engine MCP), elliotttate (UEVR-MCP), morluto (REA).
  **Drops filed:** none. **Inboxes dropped into:** none.

### 2026-10-26 (seventeenth sweep, dev PC) — what each eye must own, a new UE4–5 page, and lens bugs a simulator hides

- **Inbox drained (4), by name, after a `supersedes` grep that found none:**
  `2026-10-23-gr-playbook-two-pass-ownership-and-shared-machine.md` → `docs/techniques/README.md` (new "What each eye
  must own when the scene is drawn twice") and `docs/landscape/vr-modding-playbook.md` (chapter 08 compared with our
  lanes); `2026-10-26-gr-reframework-vr-standing-origin-retaken-on-start-and-recenter.md` → `docs/engines/re-engine.md`;
  `2026-10-26-gr-renderware-view-offset-moves-the-eye.md` → `docs/engines/renderware.md` (re-read in librw online
  first: the offset sits in both the picture-shift and the translation terms);
  `2026-10-26-gr-uevr-pad-callbacks-cpp-first-lua-last.md` → new `docs/engines/unreal-4-5-uevr.md`.
- **Changed since 2026-10-23 (research lanes):** visceral-re2-vr (7), the-darkness-vr (5), silent-hill-2-remake-vr (4,
  new dossier), manhunt-2003-vr (4), alice-madness-returns-vr (4), prey-2017-vr, metro-exodus-vr, hard-reset-vr,
  alan-wake-vr (3 each); everything else 1-2 (the 2026-10-23 e-mail clean-up, the 2026-10-25 commit-ID update, today's
  `/gr` stamps). Read in full: the RE2, The Darkness, Silent Hill 2, Manhunt and Alice dossier deltas; every
  `external-research/topics/` file dated 2026-10-23 to 2026-10-26 by title, and the Alan Wake, Witcher 2, Tomb Raider,
  Alice, The Darkness, Condemned 2, RE8 standing-origin and SH2 pad topics in full; the Gold Digger drops in Village,
  Manhunt and Alan Wake, and BeG0nE's checker-lessons idea file. **Covered in full now:** `silent-hill-2-remake-vr`'s
  new dossier (§1-§5). **Not read:** the other new topics (Burnout decomp, Psychonauts decomp, Deus Ex VR demo,
  RE7/RE8 one-offs); they are game-specific.
- **Generalised:** *what each eye must own* (phunkaeg ch. 14 + `alan-wake-vr` and `witcher-2-vr` topics, 2026-10-26);
  *the game copies the rendered camera back after a menu* under "Do not rotate twice" (`visceral-re2-vr` dossier,
  inventory exit jump, 2026-10-24); *read a checker's verdict against its own counters* under the jitter section
  (`BeG0nE` `ideas/fresh/begone--gd-2026-10-26-checker-lessons-from-the-shelves.md`); REFramework's overlay drawn after
  the eye copy on OpenXR (`visceral-re2-vr` dossier, menu squish); ReXGlue SDK seams and the first headset run
  (`the-darkness-vr` dossier §6c, 2026-10-23/25) plus the route moving (`the-darkness-vr` and `condemned-2-vr`
  2026-10-26 topics); the UE4–5 page from `silent-hill-2-remake-vr` dossier §2-§3b; Manhunt's headset sign fix on the
  RenderWare page.
- **Left in their projects (one-offs):** Alice's `ENGINEINI=` route (untested, UE3), Tomb Raider's HelixVision report,
  SH2's fire-gate offsets, The Darkness's dev-menu doorways, RE2's EMV pose import and magazine meshes.
- **Web:** REFramework-nightly still nightly-01433 (2026-10-21); UEVR and UEVR-nightly unchanged since 2026-08-30;
  **elliotttate's OpenXR-Simulator** gained screenshot-based controller UI targeting with per-app ray offsets
  (2026-10-24, not released; latest release still v1.5.0) → `docs/runtime-layers/README.md`; webhead2oo9's fork
  unchanged since 2026-09-22 but its source read for the headset profiles (Quest 3 asymmetric is the default);
  fholger's fork unchanged; uevr-mcp unchanged since 2026-06-15; the playbook's last push 2026-10-21 (chapters 08 and
  14 read online).
- **Credit:** ATTRIBUTION.md "Added 2026-10-26" (cursey's REFramework book, Artox, risa2000's HMD Geometry Database,
  portingpete, invinceble55-wq, fholger's Alan Wake VR); techniques Sources likewise.
- **Drops filed (1):** `manhunt-2003-vr/engine-research/inbox/2026-10-26-sr-simulator-has-an-asymmetric-quest-3-profile.md`
  (carries `Supersedes:` and `Still-wrong:` for the dossier's "can never show this" sentence).

### 2026-10-27 (eighteenth sweep, home PC, part of a `/fullscan`) — a quiet day after yesterday's sweep

- **Inbox:** empty; nothing to drain.
- **Changed since the seventeenth sweep (research lanes, 2026-10-26 14:44 on):** only inbox drops and `/gr` stamps —
  `alice-madness-returns-vr` (Gold Digger: the OpenXR camera is written ~15 times a second on the simulator, n=3,
  game-specific until a headset run confirms it), `hard-reset-vr` (the home PC's profile never got the dev PC's
  settings), `prey-2017-vr` (phunkaeg's PreyVR side branch adds hands and zero-g), `burnout-paradise-vr` (no Xbox 360
  copy, decomp route closed for now), and `/gs` notes in Alan Wake, Condemned 2 and Visceral RE2. No dossier changed.
  **Covered in full now:** nothing new (no dossier moved).
- **Web:** UEVR (nightly-01143, 2026-08-30), REFramework (nightly-01433, 2026-10-21), phunkaeg's playbook (last push
  2026-10-21) and OpenXR Toolkit all unchanged since the last sweep. Watch-list mods: only phunkaeg's PreyVR moved
  (side branch), filed by `/gr`.
- **Generalised:** nothing; one-eye-per-frame camera rate (Alice) waits for a second game or a headset measurement.
- **Drops filed:** none.

### 2026-11-01 (nineteenth sweep, dev PC, part of a `/fullscan`) — the one-eye family on pd-upscaler, hands, seven notes drained

- **Inbox drained (7):** `2026-10-27-mod-one-zip-download-link.md` (README download line), `2026-10-27-mod-openxr-simulator-original-author.md`
  (elliotttate is the original, checked with GitHub's fork record; runtime-layers, this list, ATTRIBUTION fixed),
  `2026-10-27-mod-vrframework-guides.md` (guides 07/08 folded into techniques: frame timing, temporal history),
  `2026-10-29-mod-correction-re7-sfm-not-fine.md` and `2026-10-29-mod-single-frame-multipass-eye-mismatch.md` (re-engine:
  RE7 bullet corrected, new section on the cost of Single Frame Multipass), `2026-11-01-gr-pd-upscaler-one-eye-foliage-re4.md`
  (folded into that section), `2026-11-01-gr-reframework-hook-out-float-corrupts.md` (re-engine: hook warning).
- **Changed since the eighteenth sweep:** manhunt-2003-vr (lens offset confirmed in code; first person, kill camera, arm
  bones), the-darkness-vr (dossier 6d/6e: camera rows, the game's own hand IK fed our point), visceral-re2-vr (exposure
  held off, shadow head), heavy-rain-vr (picture to the headset proven outside the game), death-stranding-vr (camera
  logger), prince-of-persia-2008-vr (follow-camera chain), psychonauts-vr (head-follow fix); the rest were privacy
  wording, `/gr` stamps and inbox drops. **Covered in full now:** the-darkness-vr 6d-6e; nothing else read in full.
- **Web:** REFramework master moved (#1853 out/ref float hook fix, #1795 atomic `json.dump_file`, nightly 01436,
  2026-11-01); pd-upscaler unchanged since 2026-10-10. UEVR nightly (01143, 2026-08-30), OpenXR Toolkit and phunkaeg's
  playbook (last push 2026-10-21) unchanged.
- **Generalised:** motion-controlled hands, game IK first (the-darkness-vr dossier 6e + manhunt-2003-vr board) into
  techniques; the RenderWare view offset confirmed in Manhunt's binary into renderware.md; the shared eye counter
  (visceral-re4-vr `modding-notes/2026-11-01-one-eye-counter-for-both-eyes.md`) into re-engine.md as one of two candidates.
- **Drops filed:** none.


### 2026-11-07 (twentieth sweep, home PC, part of a `/fullscan`) — UEVR's frame order, two RE Engine facts, three notes drained

- **Inbox drained (3):** `2026-11-02-mod-chasms-vr-framework.md` (into techniques → two-handed weapons, and
  runtime-layers → headset-free testing), `2026-11-07-gr-reframework-hookmanager-1885.md` (into re-engine → the
  `out`/`ref` float hook warning), `2026-11-07-gr-shared-wide-cull-camera-and-shared-shadows.md` (into techniques →
  "What each eye must own", as the shared-pass side).
- **Projects with dossier changes since 2026-11-01:** silent-hill-2-remake-vr (§5–8), visceral-re8-vr (§5–8, the
  Duke's shop, Euler order), visceral-re2-vr (the get-item screen), the-darkness-vr (two small edits, nothing to
  generalise). All four read as deltas only.
- **Generalised up:** from `silent-hill-2-remake-vr` dossier §5–7 into the UE4–5 / UEVR page (UEVR moves the hands at
  the second eye's view step; the poseable mesh's one-frame lag; where `VR_SynchronizationMode` waits, and that the
  simulator gain did not hold in the headset; the connector dll's 7 ms a frame). From `visceral-re8-vr` §7 (joint
  Euler order YXZ) and `visceral-re2-vr` (a menu hides the world by scene folder) into the RE Engine page.
- **Web:** today's `/gr` estate sweep (same `/fullscan`) checked REFramework master and pd-upscaler, UEVR nightly,
  PureDark's AFW and joeyhodge's fork, rexglue-sdk (v0.10.1) and the watched VR mods; nothing else re-checked here, so
  the rest of this list keeps its 2026-11-01 date.
- **Inboxes dropped into:** none.

### 2026-11-11 (twenty-first sweep, home PC, part of a `/fullscan`) — the simulator's three traps, per-draw cost on ReXGlue, RE Engine hand-built meshes

- **Inbox drained (2):** `2026-11-11-gr-openxr-simulator-master-lifts-the-4096-cap.md` (runtime-layers → headset-free
  testing, new "three traps" entry with the quit abort beside it), `2026-11-11-gr-rexglue-d3d12-upload-barriers-per-draw.md`
  (rexglue page, new section on per-draw costs). No `Supersedes:` lines.
- **Delta since 2026-11-07:** silent-hill-2-remake-vr (optimiser step 3, quit-abort topic), the-darkness-vr (ten modding
  notes 2026-11-10 to 10j, dossier, two `/gr` topics), visceral-re2-vr (clean rebuild, options book), visceral-re3-vr
  (clean rebuild, hip ammo), visceral-re8-vr (hand and gun notes 11-07 to 11-11, the .NET topic), ashes-2063-weapons
  (Doom VR and ModelSwapper topic); the rest `/gr` stamps or indexes. Read as deltas only.
- **Generalised up:** the 4096 cap, matching headset pixel load at a desk, and the silently reset upscaler (SH2); the
  simulator preview window taking the polite close, the 360's three-strip replay and the menu held in the room (the
  Darkness); hand-assembled meshes DO draw on RE2/RE3 once two traps are avoided, narrowing the Village prefab rule;
  the .NET 10 cause of the REFramework.NET load error (RE8, via `/gr`); REFramework's off-by-far second arm solve (RE8);
  the velocity pass drawn with blur off (portingpete, via the Darkness `/gr`); Doom VR and ModelSwapper into
  source-available (via Ashes `/gr`); Alan Wake VR v2.0.0 noted in techniques.
- **Web (1 search + 1 fetch):** vendor guidance on D3D12 barriers (NVIDIA, Microsoft) for the ReXGlue per-draw pattern;
  no Xenia-side fix found (one search, not a negative). Everything else as checked by today's `/gr`.
- **Inboxes dropped into:** `silent-hill-2-remake-vr/engine-research/inbox/2026-11-11-sr-close-asks-the-simulator-preview-window.md`
  (its `run-sim.ps1` closes `MainWindowHandle`, which may be the preview).
- **Root sync:** the sr root needed nothing; the run was still copying a `builds` repo into the pd root when this
  entry was written.

### 2026-11-14 (twenty-second sweep, Keeper PC, part of a `/fullscan`) — one-viewpoint tricks, the focus line, AFW's hand pass

- **Inbox drained (2, by name):** `2026-11-14-gr-sky-dome-and-shared-per-eye-pictures.md` (to
  `engine-agnostic-core/README.md`, a new "ONE viewpoint" section, marked one engine so far) and
  `2026-11-14-gr-xr-session-not-focused-from-xrsyncactions-is-a-success-code.md` (to `runtime-layers/README.md`, a new
  "not focused is not a fault" section). No `Supersedes:` lines.
- **Delta since 2026-11-11:** silent-hill-2-remake-vr (frame warp on the real headset, the hands' own pass b020-b025, the
  look inside AFW), ba-ttr-vr-bridge (`/gr` folder bootstrapped, FNVVR Reborn and Stewie topics), the-darkness-vr
  (ReXGlue issue 525 heap corruption on self-quit, portingpete v0.1.10), condemned-2-vr (the read-only disc mount, F.E.A.R.
  VR melee prior art), visceral-re8/re2/re3-vr (the focus line), plus seven check-in stamps. Read as deltas only.
- **Generalised up:** AFW beta 6's hole filling, the hands jumping on warped frames and the pass that fixes them, and the
  warp-on-start crash under Virtual Desktop (SH2, into the AFW section).
- **Web:** none of its own this sweep; everything as checked by today's three `/gr` passes (2026-11-14).
- **Inboxes dropped into:** none.

### 2026-11-21 (twenty-third sweep, Keeper PC, part of a `/fullscan`) — timers run per eye, skipped updates at high rates, teardown at exit

- **Inbox drained (1, by name):** `2026-11-21-gr-puredarks-afw-also-exists-for-re-engine.md` (to
  `runtime-layers/README.md` → AFW, a new "not only UEVR" part, and a pointer in `engines/re-engine.md`). No
  `Supersedes:` lines.
- **Delta since 2026-11-14:** read in full only today's `/gr` topics (visceral-re4-vr DLSS kit, ashes-2063-weapons
  Doom VR shots, visceral-re8-vr AFW, the-darkness-vr portingpete PR #175, it-never-gets-old-vr FNVVR Reborn v0.20.0,
  silent-hill-2-remake-vr joeyhodge teardown) and the visceral-re4-vr inbox hint on volumetrics; of the modding
  notes, only SH2's `2026-11-18-hands-at-the-headsets-rate-the-carry-by-the-drawn-hand.md` and the b033 part of
  `2026-11-19-the-long-gun-that-curled-up.md`. **Not read:** the large visceral-re4-vr dossier and static-reading
  delta (2026-11-19 to 11-20, RE Engine second eye from zero), the-darkness-vr dossier 6h-6i (heap corruption on quit,
  the hand skeleton), RE2/RE3/RE8 hands, walls and doors notes, it-never-gets-old-vr's water and sky notes. Start
  there next time.
- **Generalised up:** per-eye timers (water at double speed, fades, eye adaptation; FNVVR via it-never-gets-old-vr)
  into techniques → "once per FRAME"; the skipped update at high frame rates (portingpete via the-darkness-vr), new
  section; no framework teardown at process exit (joeyhodge's UEVR fork and Microsoft's `DllMain` page, via SH2), new
  section plus a line on the UEVR page; shots must start and point along the drawn barrel (Doom VR via
  ashes-2063-weapons), new section; volumetrics and the previous view-projection (PureDark's RE4 branch), into
  temporal effects; adding DLSS yourself and two eyes in one texture (NVIDIA's kit, via visceral-re4-vr); carrying a
  warped hand by the drawn pose (SH2, our own) into the AFW section.
- **Web:** checked by `pushed_at` and newest release: REFramework master moved (`55d377c` exit-crash fix #1895,
  kananlib deadlock fix; nightly 01441, 2026-11-17; into re-engine.md); phunkaeg's playbook moved (`b228217`,
  2026-11-16: chapters 09 and 18 read, headset frame timing and admit versus present into techniques, UEVR plugin traps
  into the UEVR page); VRto3D V5.1.0 (2026-11-17, emulated controllers, into runtime layers). Unchanged: UEVR and
  UEVR-nightly (01143), PureDark's UEVR (beta 6) and REFramework (RE9 beta 6), mutars (starfield2vr 2026-05-05,
  anvilengine2vr 2026-01-25), OldUnreal 227k_15 (2026-08-16), vrframework (2026-06-09), OpenXR-Simulator (elliotttate
  v1.7.1, last push 2026-11-08; webhead2oo9 v1.5.1; fholger 2026-03-31), OpenXR Toolkit. Hubs and press not re-read.
  One fetch of Microsoft's `DllMain` page and one of joeyhodge's commit to confirm the teardown section.
- **Inboxes dropped into:** `silent-hill-2-remake-vr/engine-research/inbox/2026-11-21-sr-uevr-plugin-traps-from-a-shipped-plugin.md`.
- **Renamed project:** `ba-ttr-vr-bridge` (later `atomic-fork-vr`) is now `it-never-gets-old-vr`; ATTRIBUTION's
  2026-11-14 line now names it. Older sweep-log entries keep the name they were written with.
- **Root sync:** added `holster-zones-vr` to all four lane roots.

### 2026-11-25 (twenty-fourth sweep, Build PC, part of an unattended `/fullscan`) — two outside OpenXR testers, the heap-lock freeze, Fallout as source

- **Inbox drained (3, by name):** `2026-11-21-mod-xr-tape-and-xr-sim.md` (to `runtime-layers/README.md`, a new
  part beside the simulators), `2026-11-21-mod-fnv-and-f3-matching-decompilations.md` (to
  `case-studies/mgs5vr-and-fnvvr.md`, an update section), `2026-11-25-gr-kananlib-heap-lock-freeze.md` (to
  `engines/re-engine.md` and a new techniques section). No `Supersedes:` lines.
- **Delta since 2026-11-21:** only tonight's `/gr` check-ins (visceral-re8-vr heap-lock topic, it-never-gets-old-vr
  FNVVR Reborn v1.0.0) and the Gold Digger notes (visceral-re8-vr b164 freeze, silent-hill-2-remake-vr crashes) were
  read. **Still not read** (carried from 11-21): the visceral-re4-vr dossier and static-reading delta, the-darkness-vr
  dossier 6h-6i, RE2/RE3/RE8 hands, walls and doors notes, it-never-gets-old-vr's water and sky notes. Start there.
- **Generalised up:** the heap-lock freeze (kananlib, via visceral-re8-vr); xr-tape's injector FOV rule and
  xr-sim's Virtual Desktop focus-loss model (via a Build PC note).
- **Web:** REFramework (nightly 01451, 2026-11-23, build fix only), kananlib (114de171 and eeb97a5b, 2026-11-17),
  UEVR and UEVR-nightly unchanged (01143), FNVVR Reborn v0.21.0 and v1.0.0 (to it-never-gets-old-vr's research
  lane by /gr, not copied up). Other watch-list sources not re-checked this sweep.
- **Inboxes dropped into:** none.

### 2026-11-28 (twenty-fifth sweep, Build PC, part of a `/fullscan`) — joint writes that freeze others, the neck not the eyes, the sleeping controller

- **Inbox:** empty, nothing to drain.
- **Delta since 2026-11-25:** visceral-re8-vr (dossier §9, §10, §11: run-time meshes, the prologue, the body in VR;
  read in full), hard-reset-vr (dossier: a hold per morph, the gun ripper; game-specific, not copied up; plus tonight's
  Gold Digger and /gr crash notes), mad-max-vr (Max's position found live; game-specific), silent-hill-2-remake-vr (one
  start-values line), visceral-re2-vr (a grenade-launcher shell recon drop; game-specific), and tonight's /gr stamps and
  watch-list drops in 14 paused projects. **Still not read** (carried from 11-21): the visceral-re4-vr dossier and
  static-reading delta, the-darkness-vr dossier 6h-6i, RE2/RE3/RE8 hands, walls and doors notes, it-never-gets-old-vr's
  water and sky notes.
- **Generalised up (all from visceral-re8-vr's dossier):** joint writes at BeginRendering and hooks on the joint
  setters freeze other objects (to `engines/re-engine.md`), with the mesh material-order rule; placing a body from the
  neck (to `techniques/README.md`); the put-down Quest controller at 0 0 0 (to `runtime-layers/README.md`).
- **Web:** REFramework (no nightly after 01451, no master commits since 11-24; `pd-upscaler` unchanged since 10-11),
  UEVR and UEVR-nightly unchanged (01143). Through /gr's watch-list check the same night: a public Dead Space 2 VR mod
  (chortdev, DS2PCVR 0.3.0) and the Blood Dragon and Psychonauts VR mods (game-specific, in those repos' inboxes, not
  copied up). Other watch-list sources not re-checked this sweep.
- **Inboxes dropped into:** none.


### 2026-12-12 (twenty-sixth sweep, Build PC, asked for by Tefa after a `/gr`) — physical melee, repeating draws instead of scenes, the render graph's lists, REFramework's managed frame

- **Inbox:** empty, nothing to drain.
- **Delta since 2026-11-28:** today's `/gr` topics in silent-hill-2-remake-vr, hard-reset-vr, condemned-2-vr,
  the-darkness-vr, visceral-re8-vr, prototype-vr, mad-max-vr, it-never-gets-old-vr and ashes-2063-weapons (all read);
  dossier edits in silent-hill-2-remake-vr, the-darkness-vr, visceral-re8-vr and mad-max-vr (game-specific, not copied
  up); the-darkness-vr's four reader notes (snake steering, reload and ammo, give-all templates, pickup refusal;
  game-specific); research stamps and watch drops in 17 paused projects. **Still not read** (carried from 11-21): the
  visceral-re4-vr dossier and static-reading delta, RE2/RE3/RE8 hands, walls and doors notes, it-never-gets-old-vr's
  water and sky notes.
- **Generalised up:** physical melee on the game's own hit path, gated by tip speed and latched per target
  (`condemned-2-vr`, from linkazoid91's condemned-vr) and repeating each draw instead of the whole scene, with the DXVK
  3.2.1 note (`hard-reset-vr`), both to `techniques/README.md`, with a first-stereo-build checklist (`prototype-vr`);
  the render graph's parallel lists and their knobs, and UEVR's gamma-slot fix and joeyhodge's eye-staleness guard
  (`silent-hill-2-remake-vr`) to `engines/unreal-4-5-uevr.md`; REFramework's managed-frame fix and the sphere and
  capsule sweeps (`visceral-re8-vr`) to `engines/re-engine.md`; ReXGlue v0.12-v0.14 and the busy-waiting application
  thread (`the-darkness-vr`, `condemned-2-vr`) to `engines/rexglue-static-recomp.md`; theHunter VR's full view and Mad
  Max's camera data file (`mad-max-vr`) to `engines/avalanche.md`. Not copied up: FNV tree sway (game family only,
  no Gamebryo page yet), FNVVR Reborn, Doom VR 1.3.x.
- **Web:** through today's `/gr` helpers: REFramework (nightly 01470, 2026-12-11), UEVR and UEVR-nightly unchanged
  (01143), joeyhodge's UEVR fork (release 2026-12-11), PureDark's AFW unchanged, DXVK 3.2.1, ReXGlue SDK v0.14.0,
  wiz3D (moved to Stereopticon-Org), and the watched VR mods (Borderlands, Portal, Doom 2016, Prey, Far Cry 2 moved;
  Far Cry 3 Blood Dragon's maker found: DrGonzaga's Blood Dragon VR). Checked here: OpenXR-Simulator (11-08), VRto3D
  (11-17), uevr-mcp, re-engine-mcp and the VR Modding Playbook (11-16): nothing new since the last sweep.
- **Inboxes dropped into:** none.

### 2026-12-23 (twenty-seventh sweep, Build PC, asked for by Tefa with a `/gr`): six VR mods by others found, unwiped pictures in one eye, a pose that ages while the game waits, a Gamebryo page

- **Inbox:** two `/gr` drops of the same day (UE3 through DXVK; lessons from December's releases), both folded in and deleted.
- **Delta since 2026-12-12:** dossier edits read in full in hard-reset-vr, silent-hill-2-remake-vr (§30 to §38), the-darkness-vr and visceral-re8-vr; it-never-gets-old-vr's
  2026-12-22 readers (the hit path and JIP's switch) and its December notes in part; condemned-2-vr's and prototype-vr's 2026-12-17 readers (openings only; game-specific); today's `/gr` topics and stamps
  in 38 projects.
- **The carried list is shorter:** now read: visceral-re4-vr's dossier (a **private** project, so nothing from it is copied up), the RE2/RE3 hands, walls and doors notes with Village's wall reader, and
  it-never-gets-old-vr's water and sky notes. **Still not read:** visceral-re4-vr's static readings one by one, condemned-2-vr's seven readers of 2026-12-17 in full, silent-hill-2-remake-vr's
  weapon and Enhanced VR Presence readers of 2026-12-22, visceral-re8-vr's twenty-odd readers of 2026-12-22, enhanced-vr-presence's GAMES-LOG from the top. Start there.
- **Generalised up:** to `engines/unreal-4-5-uevr.md`: unwiped Lumen reflection pictures, a new weapon made while the game runs, the 2D-mode hitch and the late cutscene flag (`silent-hill-2-remake-vr`);
  to `engines/re-engine.md`: the expired layer description, hands, guns and doors against the world, the material switch that removes a piece (`visceral-re8-vr`, `-re2-vr`, `-re3-vr`); to
  `engines/rexglue-static-recomp.md`: v0.15.0 and the 2x MSAA line (`the-darkness-vr`); to `engines/unreal-1-3.md`: DXVK as the road to OpenXR (`enslaved-vr`); to `techniques/README.md`: the ageing head
  pose and the checker that can be wrong, one grip one owner, putting a hand on a gun part, December's small lessons. **New page:** `engines/gamebryo-fallout.md` (`it-never-gets-old-vr`).
- **Web (through today's `/gr`, 247 cited repositories checked, 64 had moved):** VR mods new to us: Hard Reset Redux (Dimobox), Enslaved (univrsal), Burnout Paradise (MonsterDeadWood), Death Stranding
  (scubasteve2365), a second New Vegas one (MCassador), and names for the Mankind Divided and Bulletstorm ones. Moved: REFramework (nightly 01481), ReXGlue SDK (v0.15.0), joeyhodge's UEVR fork (three
  releases, nothing general), Far Cry 2 VR 1.2.5, Metro Exodus VR 0.9.4, Blood Dragon VR 0.75.1, BetterVR 1.0.3, Quake VR 1.2.0 beta 14, UZDoom 5.0.4, safetyhook 0.8.0, Ultimate ASI Loader 10.1.4, dxwrapper
  1.10.8800.25, dgVoodoo2 2.87.8. Unchanged: UEVR and its nightly, PureDark's AFW, DXVK (3.2.1), `pd-upscaler`. **No longer reachable:** vaas993/thehuntercotw-vr, itsbrank/ue3sdkgenerator,
  kozgit/doom-3-bfg-vr, presidentkoopa/rs_modelswapper, furqanagwan/recomp-framework, openvr-advanced-settings/vireio-perception (links to them in our pages are records only).
- **Inboxes dropped into:** none by this sweep (today's per-game drops were `/gr`'s).
