# Changelog — UaHamAward fork of WSJT-Z

Only this fork's changes. Upstream WSJT-Z's own history is in its commit log
and release notes.

Written for whoever picks this up next, including an agent in a fresh session:
each entry says what changed and, where it matters, why it is that way rather
than the obvious alternative.

---

## 3.0.0-2.0.21-uaham5 — 2026-12-05

### Windows: ship the OpenSSL that Qt actually loads

uaham4's PSK Reporter window, the headline fix of WSJT-Z 2.0.21, could not
work on Windows: the query goes to `https://retrieve.pskreporter.info`, and
the installer carried no OpenSSL its Qt would load. Qt 5 on Windows has no
TLS of its own; `QSslSocket` loads OpenSSL by file name at run time, and the
name follows the OpenSSL Qt was built against. This tree installed
`contrib/tls/libssl-1_1*.dll`, copied from WSJT-X when Qt there still wanted
1.1. MSYS2's MINGW64 Qt, which built uaham1–3, asks for `libssl-3-x64.dll`;
its UCRT64 Qt asks for `libssl-4-x64.dll`. So every Windows build of this
fork has shipped an OpenSSL nothing loads, and QRZ lookups
(`https://xmldata.qrz.com`) failed the same way.

It went unnoticed because the test machine has WSJT-X installed: its `bin`
is on `PATH` and carries `libssl-3-x64.dll`, which uaham1–3 found there.
uaham4 wants version 4, which nothing on that machine has, and that gave it
away — reading which names `Qt5Network.dll` asks for and comparing them with
the files in `bin/` (the commands are in AGENTS.md, under the gotchas).

The fix is upstream WSJT-X's own from May 2026 ("Bundle OpenSSL runtime DLLs
from build environment, not static repo copy"), made after the same failure
on a clean Windows 11: install whatever `libssl-*`/`libcrypto-*` DLLs the
build environment's `$MSYSTEM_PREFIX/bin` holds, and warn at configure time
when there are none. Upstream deleted `contrib/tls`; here the files stay,
because upstream WSJT-Z still carries them and deleting them would turn its
next change there into a conflict. Nothing installs them any more.

Checked on the lab PC before release: both builds unpacked side by side, one
throwaway configuration (callsign set, no rig, no spotting), the PSK Reporter
window opened from the View menu. uaham4 loaded no OpenSSL, opened no
connection, and the window's first cell read "TLS initialization failed".
uaham5 loaded `libssl-4-x64.dll` and `libcrypto-4-x64.dll`, held a TLS
connection to `retrieve.pskreporter.info`, and its table came back empty and
without an error — the station had no spots that hour.

---

## 3.0.0-2.0.21-uaham4 — 2026-12-05

### Upstream WSJT-Z 2.0.19, 2.0.20 and 2.0.21

Everything SQ9FVE released after the fork was cut: the DX Station Map, AutoRx,
log rotation, the PSK Reporter query migration (the old endpoint stopped
answering in late October, so uaham3's PSK Reporter window has been empty
since), the TCI out-of-band fix, the startup freeze fix, and fresh `cty.dat`,
`ALLCALL7.TXT` and `USState.db`. Nothing upstream touched `UaHam/`. The fork's
own changes came through unaltered, file for file.

Three things about how it came over, because the next merge will meet them:

- **The base had to be named.** This tree's copy of upstream history is a
  rewrite, so git's merge base with `sq9fve/master` is an April commit. The
  fork was really cut from `695bd51` (`c86ce54` here: same files, other id).
  Upstream's commits since were replayed onto `c86ce54` with `cherry-pick -x`,
  the replayed tree checked byte-identical to upstream's `decedf3`, and that
  branch merged — so the merge saw only the fork's changes against upstream's.
- **One pull request did not linearise.** Inside #129 upstream applied
  `patch-map`, reverted it, built `patch3`/`patch3a` on the reverted state and
  merged that with a second `patch-map`. Replayed in a line, the pair that
  cancels out was skipped and `patch3 + patch3a` went in as one commit, since
  `patch3` alone does not apply on the surviving `patch-map`.
- **Line endings.** `Configuration.cpp`/`.hpp` are CRLF upstream and LF here
  since `e37c2e9`, so every line conflicted. Merged with
  `-X ignore-cr-at-eol`, then normalised back to LF.

AI co-author trailers in upstream's messages were dropped on replay, per the
commit rules; the one human co-author was kept.

The map plots stations calling you from three places. Two are behind the
country filter already: the Rx Frequency branch tests `!uahamHidden`, and
`processMessage` runs only for a station that got through. The third is the
MSK144 fast path in `fastSink`, which no filter in this fork has ever gated —
the WSJT-X fork gates it (`45f3d0d51` there), this one does not yet.

### Windows build moved to UCRT64

On 2026-12-05 the Windows job stopped at its first step: MSYS2 has dropped
the Qt5 modules and libusb from its MINGW64 repository ("target not found").
It builds in UCRT64 now, where all of them are still published and where
upstream WSJT-X builds 3.3; the WSJT-X fork moved at the same time. The next
stop was Hamlib: current winpthreads no longer defines `_POSIX_TIMERS`, so
Hamlib 4.7.0's `lib/precise_time.c` skips its `clock_gettime` timer for a
Windows fallback that calls `assert()` without `<assert.h>` and does not
compile. Upstream WSJT-X's one-line patch, which tests `CLOCK_MONOTONIC`
instead, is copied verbatim to the same path
(`.github/patches/hamlib-windows-precise-time.patch`) and applied before
Hamlib is configured.

So uaham4 is the first Windows build of this fork on the Universal C Runtime
rather than `msvcrt.dll`, and it was checked for the two ways that can go
wrong. Mixed runtimes: all 78 executables and DLLs in the installer import
the UCRT, none imports `msvcrt.dll`, and everything else they import is
either shipped or part of Windows. Upgrades: the installer does not remove
the previous version first (`CPACK_NSIS_ENABLE_UNINSTALL_BEFORE_INSTALL` is
not set), but it ships every file uaham3 did, plus `libz-1.dll`, so
installing over uaham3 overwrites every old-runtime file. Unpacked on
Windows 10 22H2 without installing, the branch build started cleanly:
Hamlib, `jt9` and the Ukrainian interface loaded, the title read
`v3.0.0-uaham4`, and with the site connection switched on it answered
`hello` on loopback.

---

## 3.0.0-2.0.18-uaham3 — 2026-08-20

### Auto-sequencing answered a filtered station it had just worked

From ddanilchenko in PR #1, then narrowed. `callsignFiltered()` lets the
current or last QSO partner through untouched — the `m_lastCall` /
`m_hisCall` shortcut near the top. That is right while a QSO is running: the
partner has to stay visible, alertable and un-filtered or the operator loses
the second half of their own contact. While calling CQ it is a hole. The same
station can come back with nothing but a report, `R-report`, `RR73` or `73`,
which carries no grid and so trips no other re-check; `isFiltered` stays false
and `auto_sequence()` opens a second automatic QSO with someone the filters
had already rejected.

The obvious fix — re-run `callsignFiltered()` before every `auto_sequence()`
call while CALLING — is what the PR did, and it is too broad, because that
function is not a predicate. It appends to the alert pane outside the
`!m_beeped` guard, so an alert-worthy CQ got listed twice; it re-picks
`m_priorityCall`; and it repeats two logbook matches, a LOTW lookup and the
prefix and continent loops on every decode of a busy band.

So `isAutomaticQsoAllowed()` asks the narrow question instead: only the
QSO-partner shortcut can produce a false "not filtered" here, every other path
already set `isFiltered` and the caller's guard acts on it, so only that case
is re-examined. The re-check is a probe — `callsignFiltered(dt, probeOnly)`
skips the shortcut *and* the side effects and stops at the verdict. Anything
that adds side effects to that function must guard them the same way.

The check honours `cb_autoCQfiltering` ("Apply filtering to stations calling
us") and the auto-CQ / auto-call boxes, the same scope as the `isFiltered`
guard it sits beside. A version that ignored them would silently override
operators who had turned the setting off, and that checkbox's tooltip
describes this exact behaviour.

## 3.0.0-2.0.18-uaham2 — 2026-08-14

Functionally identical to `uaham1`. `map65` and `qmap` had been building with
`-Werror` switched off, which was a way of not fixing a warning rather than a
fix; upstream WSJT-X had repaired the real cause in `2e3b066b0` (four dead
audio counters). Ported here and `-Werror` restored across the tree. The port
had to be applied as byte replacements: WSJT-Z's `map65` sources are still
CRLF and upstream converted them to LF, so every hunk failed on line endings
alone. It also replaced `sprintf` with `snprintf` in the touched code, closing
several unbounded writes into fixed buffers in the sound-device listing.

## 3.0.0-2.0.18-uaham1 — 2026-08-14

First release. Five installers: Windows, and Linux x86_64/aarch64 as `.deb`
and `.rpm`. The version has three parts and the release job refuses a tag that
disagrees with any of them.

### Country filter

Settings → UaHam Filter. Any number of DXCC entities, in two modes: hide the
chosen ones, or show only those. A hidden station is hidden from Band
Activity, Rx Frequency and Active Stations, and auto-sequencing will not
answer it even when it calls directly. ALL.TXT stays complete, and the UDP
feed other programs read is only filtered if the operator has ticked WSJT-Z's
own "Apply filtering to UDP messages".

WSJT-Z made this easier and harder at once. Easier because it already funnels
its filtering through `callsignFiltered()`, so feeding the country verdict into
`isFiltered` reaches every gate at once. Harder because WSJT-Z's filtering is
deliberately overridable in two places the country filter must survive: a
message addressed to us passes via `for_us`, and the Rx Frequency window takes
`isFiltered` as a colouring hint rather than a gate. Hence the separate
`uahamHidden` flag — do not fold it into `isFiltered`.

### Direct connection to uahamaward.com

Settings → UaHam Site. A WebSocket on 127.0.0.1 hands every logged contact to
the site as it is logged, whether the operator logged it or auto-sequencing
did. This replaces `uaham-bridge`, the separate program the site used to
require. The protocol is the bridge's exactly, so the site needed no change.

### Ukrainian interface

About 1160 of 1550 strings, plus a Language tab. 736 came from the WSJT-X fork
by merge — the two trees share most of their text — and the rest are WSJT-Z's
own: the permanent ignore list, the filtering panel, alert commands, mode
switching, Auto CQ, the PSK Reporter window.

The merge refuses ambiguous matches rather than guessing. `Troposheric
ducting` — a typo this tree carries and WSJT-X does not — was therefore
translated by hand rather than matched to the correctly spelled string.

### Fixed while in there

`filtered` was cleared once per call to `readFromStdout` rather than per
decode, so one filtered decode hid every later decode in the same period and
suppressed auto-sequencing with it. The same bug exists in WSJT-X and is fixed
in that fork too. Note WSJT-Z reads its lines into a batch first, so the reset
belongs at the top of the processing loop.

### Windows build fixes

Six of them, in six consecutive attempts. **Every one is in inherited code,
every one is Windows-only, and every one was already fixed upstream in
WSJT-X** — WSJT-Z has no CI, its Windows builds are made by hand on a machine
whose toolchain was set up years ago, so nothing here had ever been compiled
on a current one. This fork's CI is effectively that tree's first clean-room
build in years.

- **`.tls_common`**: `decoder.f90` and `map65_mmdec.f90` still included
  `timer_common.inc`, whose `!$omp threadprivate(/timer_private/)` makes
  gfortran emit a directive the PE/COFF assembler does not know. Neither file
  used anything that include defines. Removed, as upstream did.
- **`-Werror=maybe-uninitialized`** on the placement-new'd `HRDMessage` struct,
  a false positive from MinGW gcc 16. Demoted to a warning for Windows +
  gcc 16 or newer only, scoped exactly as upstream scopes it.
- **`OmniRigTransceiver`**: a narrowing conversion in a `switch` subject.
- **FFTW threads** were not linked — `CMake/Modules/FindFFTW3.cmake` was too
  old to look for them. Replaced wholesale with WSJT-X's version.
- **`NFFT` undeclared** in `map65/libm65/decode0.f90`. Upstream fixed this on
  6 June with `parameter (NFFT=32768)`; the same line, arrived at
  independently, is what fixes it here.
- **`-Werror=unused-but-set-variable`** in `map65/getdev.cpp` and
  `map65/devsetup.cpp`. First silenced by dropping `-Werror` for `map65/` and
  `qmap/`, then done properly: upstream's `2e3b066b0` removes the four dead
  counters and replaces every `sprintf` in the touched code with `snprintf`,
  so it closes some unbounded buffer writes too. `-Werror` is back everywhere.

  **That patch cannot be applied with `git apply` or `patch`.** WSJT-Z's map65
  sources are CRLF and upstream converted them to LF, so every hunk fails on
  line endings alone. It was applied as byte replacements that leave the CRLF
  alone; the diffstat then matches upstream's file for file, which is the
  check worth repeating if more of these need porting.

### CI, which upstream does not have

Windows (`.exe`) and Linux x86_64/aarch64 (`.deb`, `.rpm`), plus a release
workflow driven by one pushed tag. Two checks earn their lines: the build
fails if the fork marker is missing from the binary, and nothing is published
unless every platform produced an installer.

**No AppImage.** `linuxdeploy` rejects this tree's AppDir with "Could not find
suitable icon for Icon entry: wsjtx_icon" while accepting one built the same
way from WSJT-X. Reproduced locally: it fails with WSJT-X's own icon too, and
with the icon stripped of its colour profile, so it is neither the icon nor
the desktop file — a defect in linuxdeploy. Upstream WSJT-Z ships no Linux
build at all, so this was not worth more time; `.deb` and `.rpm` come from
CPack and do not involve linuxdeploy.

### Fork marking

`WSJT_FORK_TAG` appends the marker to the version, the About box names the
build and its author, and the window title reads
`WSJT-Z MOD by SQ9FVE 2.0.18 · UaHamAward by UR3PKI`. GPLv3 §5(a) asks for the
notice; the practical reason is that a bug report about the country filter
must reach neither the WSJT-Z author nor the WSJT-X team.

---

## Base

Forked from `sq9fve/wsjt-z` at `695bd51` (2026-08-06), which is WSJT-X 3.0.0
plus WSJT-Z mod 2.0.18.
