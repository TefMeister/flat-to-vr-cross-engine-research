# An OpenXR layer struct must still be alive when `xrEndFrame` reads it (REFramework had this wrong until 2026-12-19)

**Finding.** `xrEndFrame` gets pointers to the layer structs, so each struct has to live until the call returns. In
REFramework's `OpenXR::end_frame()` the projection layer was declared inside the `if (shouldRender)` block while the
list of pointers lived outside it: the call read memory whose lifetime had ended. Fixed by moving one declaration up
`[reported 2026-12-19: the author reproduced it with AddressSanitizer on the real function body]`. Whether it ever
showed in a headset is unknown: an optimised build usually leaves the bytes where they were, so it works by luck
`[inferred-static]`. The author says the rebased build was not tried in a game.

**Who it concerns here.** Every REFramework copy built before 2026-12-19 and used through OpenXR. Village's copy on the
Build PC is revision `22c713ce` (files of 2026-11-26), so it is from before the fix `[measured 2026-12-25]`; the first
nightly with it is `nightly-01481` (2026-12-23) or slightly earlier. RE2 and RE3: not checked. A possible suspect for a
rare flicker, a black frame or a crash at the end of a frame under OpenXR; not a proven cause of anything we have seen.

**Why it generalises.** The same shape (layer struct built inside `if (shouldRender)`, pointer pushed to an outer list)
is easy to write in any of our own OpenXR layers and mods: check ours for it.

**Source.** praydog/REFramework pull request 1898, by armax9: https://github.com/praydog/REFramework/pull/1898
