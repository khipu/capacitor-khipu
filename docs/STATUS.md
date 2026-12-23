# Status

**Last updated:** 2026-12-22 — `8.1.4` and `7.1.4` published, both on Android SDK
`2.30.1`, from Maven Central, and iOS SDK `2.17.1`. The device check of a real QR
authorisation is still pending; see "Known pending".

This is the entry point for picking up plugin work without prior context. The design
and plan for a pass in progress are kept next to it while it is being worked, and are
not retained once it lands — this document, not those files, is the durable record.

## Plugin hardening pass (pushed to `7.x`)

Twelve tasks changed TypeScript, Swift, Java, the three guard scripts, the podspec and CI.
What landed:

- **The contract is now optional and documented**: `KhipuOptions` fields that a merchant
  omits are treated deliberately rather than by accident, and the behaviour is written
  down rather than left to be discovered.
- **The README is held to the compiler**: `verify:readme` extracts every TypeScript
  block from `README.md` and compiles it against `src/index.ts` with
  `exactOptionalPropertyTypes`, so a README example that would not actually compile for
  a merchant fails the build instead of shipping.
- **The web layer loads on demand and always settles**: the Khipu web SDK script is
  fetched lazily rather than bundled, and the promise it returns resolves or rejects in
  every path, including the ones that previously left a caller hanging.
- **Android has a tested mapper and result reader**, and **refuses a concurrent
  operation** instead of leaving a second call to interfere with one already in flight.
- **The Android SDK moved to `2.28.3`, then to `2.28.4`** (`com.khipu:khipu-client-android`).
  `2.28.3` fixed a defect in `2.28.1`: the socket guard's terminal-type list omitted
  `OPERATION_WARNING`, even though `OPERATION_WARNING` has its own handler that finishes
  the operation exactly like the three types the guard did list; `2.28.3` adds it. That
  fix was about a *decodable* `OPERATION_WARNING` being tracked correctly — it did
  nothing for an *undecodable* message of any terminal type, which still left the call
  in flight indefinitely in `2.28.3` exactly as in `2.28.1`. This document briefly
  recorded that hang as closed by `2.28.3`; it was not, and the item was reopened once
  the SDK source made that clear. **`2.28.4` closes it for real**: on an undecodable
  terminal message the socket guard now calls `returnToApp()` instead of leaving it
  unhandled, and `buildResult` has a branch for the unprocessable case, so the
  `PluginCall` resolves instead of hanging — see the `IKW-1232` entry below for exactly
  what the merchant now receives. **The iOS SDK moved to `KhipuClientIOS 2.16.6`, then
  to `2.17.1`**, in sync across `Package.swift` and the podspec throughout, fixing a
  socket frame that could kill the merchant's app and a terminal-message parse failure
  that left the payer with no exit while the merchant got no callback; it also pins
  Starscream, closing a CocoaPods/SPM resolution divergence that matters here because
  this plugin ships both managers. `2.17.0` was skipped: it fixed two real defects
  (denying the location permission no longer ends the operation, matching Android; a
  CoreLocation failure no longer hangs) but introduced a wrong-label one of its own,
  fixed in `2.17.1` — see "Known pending" for the resolution.
- **The vocabulary guard (`verify:keys`) now covers the web surface and both platforms'
  return path**, not just the options each platform reads: it checks `src/web.ts`
  against `src/definitions.ts`, and checks the result fields both the iOS and Android
  plugins emit against the same contract.

**Local verification for the `plugin-hardening` branch is complete; CI has not run on
it.** `npm run
verify` passes end to end: 55 Vitest tests, the versions guard, the keys guard, the
readme guard, `xcodebuild build`, `./gradlew clean build test` (24 JUnit tests, all
passing), and `npm run build`.

`npm run lint` first **failed** at the `prettier --check` stage, on
`android/src/test/java/com/khipu/capacitor/KhipuOptionsMapperTest.java`, formatting
drift introduced in `d1c8c5d` (Task 8, round 4) that no later round of that task's
review caught because none of them re-ran `npm run lint` after the file's last edit, and
the pre-commit hook didn't catch it either. This was not cosmetic: CI's `web` job runs
`npm run prettier -- --check` directly, so the branch could not have merged without it
failing there. **Fixed** with `npm run prettier -- --write` on that one file — diff
confirmed to be whitespace/line-wrapping only, no assertion, value, or ordering changed
— and the 24 Android JUnit tests re-run clean afterward, `mapsTheTwelveColors` included.

With that fixed, `npm run lint` now **passes end to end**, including reaching the
SwiftLint stage for the first time in this pass — reaching it is not the same as it
having checked anything. `node-swiftlint` prints, verbatim:

```
!!! WARN: SwiftLint not found in PATH. You can install it with Homebrew:

    > brew install swiftlint
```

and exits 0 without linting a single line of Swift, because the binary is absent on
this machine — the exact failure mode `.github/workflows/ci.yml` documents and guards
against by checking for the binary separately in the `ios` job. **A green `npm run
lint` on this machine is not evidence the Swift is clean** — nothing has reviewed it.
Swift lint coverage for the `plugin-hardening` branch comes from CI only.

**The versions to publish are `7.0.0` on this line and `8.0.0` on `main`.** From now on
the plugin's major matches the Capacitor major it supports, so the lines are `7.x` and
`8.x` rather than `3.x` and `4.x`.

That is a decision (2026-09-12), not a whim. The old scheme gave each line exactly one
major, so a breaking change *inside* a line had nowhere to go: this pass wanted `4.0.0`
for this line, and **`4.0.0` is already published** — it is `main`'s current release, and
npm versions are global to the package, not per dist-tag. An earlier version of this
document prescribed exactly that impossible number. Tying the major to Capacitor's own
removes the ceiling permanently and makes the number say which Capacitor it is for.
Publishing is not done here: `npm publish` needs a human with 2FA.

**The gate is lifted: `khipu-client-android 2.28.5` ships the `KhipuCookieJar` fix, and
both lines are on it.** The release was held rather than publish a version carrying a
crash that kills the merchant's process and cannot be contained from here (decided
2026-09-12). Steps 1-3 below are done; what remains is the device re-validation and the
publish itself.

1. ~~Bump `com.khipu:khipu-client-android` in `android/build.gradle`~~ — done, `2.28.5`
   on both lines. One line each, the only place this version lives. (`verify:versions`
   covers only the iOS pair, `Package.swift` against the podspec; Android has no second
   file to drift from.)
2. ~~**Verify the fix in the artefact, not by running it.**~~ Done, and worth keeping as
   the method. This is a race: a payment that does not crash proves nothing. The fix
   (IKW-1247) is `@Synchronized` on `saveFromResponse` and `loadForRequest`, so **look
   for the method flag, not for `monitorenter`**:

   ```bash
   # en el AAR publicado
   javap -p com/khipu/client/socket/KhipuCookieJar.class | grep synchronized
   #  -> public synchronized void saveFromResponse(...)
   #  -> public synchronized java.util.List<okhttp3.Cookie> loadForRequest(...)
   javap -c -p com/khipu/client/socket/KhipuCookieJar.class | grep -c monitorenter
   #  -> 0. ESPERADO. No significa que falte el arreglo.
   ```

   A method-level `synchronized` sets `ACC_SYNCHRONIZED` in the descriptor and emits no
   `monitorenter` at all — only `synchronized (x) { }` blocks do. Verified with a probe
   class before trusting it. So **the marker that diagnosed this bug reports a false
   negative on its fix**, and so does "is `cache` still a `HashSet`" — it deliberately
   still is, because the lock also covers a `size`-then-iterate window in `persistToDisk`
   that a concurrent set would not close.

   **And verify the packaged APK, not `build.gradle`.** Five SDK versions shipped in
   three days; packaging a stale one is a live risk. The same marker does the job, via
   `dexdump`, because `2.28.4`'s copy of the class is not synchronized:

   ```
   dexdump classes*.dex  ->  KhipuCookieJar.saveFromResponse  0x20001 (PUBLIC DECLARED_SYNCHRONIZED)
                             KhipuCookieJar.loadForRequest    0x20001 (PUBLIC DECLARED_SYNCHRONIZED)
                             KhipuCookieJar.persistToDisk     0x0012  (PRIVATE FINAL)
   ```

   That last row is the control: the check is not reporting "synchronized" for
   everything. Confirmed in both apps' APKs.

   **Negative control, which matters more:** run the same marker against the versions
   that do *not* have the fix and it must come back empty. It does — `2.28.3` and
   `2.28.4` report zero `synchronized` methods on that class, `2.28.5` reports two. So
   the marker distinguishes fixed from unfixed, rather than merely matching something.
3. ~~`npm run verify` and `npm run lint` on both lines.~~ Both green, `2.28.5` resolved on
   `releaseRuntimeClasspath`. No regression on the `2.28.4` fix this dependency was taken
   for: `SocketMessageGuardKt` still calls `returnToApp`, `setUnprocessableMessage`,
   `setOperationFinished` and `disconnectClient`, with a nonexistent-method control at 0.

4. ~~**Re-run the device validations, Android first.**~~ **Done for `2.28.5`, on both
   lines**, driven by hand. Both returned exactly what iOS now returns:

   ```
   KHIPU_RESULT_KEYS ["operationId","exitTitle","exitMessage","result","exitUrl","events"]
   KHIPU_RESULT_RESULT OK
   ```

   Six keys, `continueUrl` and `failureReason` absent, 22 events ending in `succeeded`,
   no crash. Both payments reached `done`/`normal`.

   **Why the automated driver kept failing, which is worth knowing before rebuilding it:**
   uiautomator reports a button's bounds even when the soft keyboard covers them, so
   tapping those coordinates types a character into the focused field instead of pressing
   the button. That is the whole mystery of the 15-character password — four characters
   plus one per retry of a loop that could never succeed. **Dismiss the keyboard
   (`KEYCODE_BACK`) before tapping any control that sits below a text field.** And
   `adb input text` *appends*: clear the field first, always.

   The live screen order is **email → bank → login → account → coordinates → authorise**.
   The bank picker needs no search — DemoBank is already listed, and typing into the
   search box is what made an earlier label lookup match the box instead of the row. The
   coordinates are printed on screen ("Usa: 11-22-33"); read them there, never from
   `.env`.

   **And one that nearly invalidated the run:** the Cap 7 emulator was running a stale
   build reporting `v2.28.3`. The APK had been rebuilt but never installed — the driver
   only ever installed Cap 8's. Caught because the SDK renders its own version in the
   screen footer. Check the version the app *reports*, not the one you built.
5. Publish `7.0.0` from `7.x` and `8.0.0` from `main`, both majors for the iOS null-key
   alignment already in these branches. Each line's release-it config lives in its own
   `package.json` and already carries the right `requireBranch` and dist-tag (`cap7` for
   this line, `latest` for `main`), so no `--npm.tag` on the command line. The increment
   is explicit — `release-it 7.0.0` / `release-it 8.0.0` — because `major` alone would
   land on `4.0.0` and `5.0.0`, and `4.0.0` is taken.

## Port to `7.x`

The pass above has also been ported onto the `7.x` line (Capacitor 7, `cap7` dist-tag,
currently published `3.0.0`), in a separate worktree, keeping every 7.x-specific value
(AGP `8.7.2`, `compileSdk`/`minSdk` 35/23, `.iOS(.v14)`, the `@cap7` install command,
the older Groovy assignment syntax in `android/build.gradle`, etc.) and taking only the
substance of the hardening pass.

Before porting, the concurrency guard's safety property was independently re-verified
against the vendored `@capacitor/android@7.6.9` sources (not assumed from the Capacitor
8 behaviour): `MessageHandler.sendResponseMessage` still calls `call.release(bridge)`
for a call that is not kept alive, `PluginCall.release` still calls
`bridge.releaseCall(this)`, and `Bridge.releaseCall` still removes the call from
`savedCalls` — identical mechanism, so `bridge.getSavedCall(id) != null` is an
authoritative liveness check on this line too, and `PendingCall` ported unchanged.

`7.x` already targets `JavaVersion.VERSION_21` (same as the branch), so the JUnit
Mockito-based tests needed no Java-level change either.

Verified independently on `7.x`, not assumed from the branch's results: `npm run
verify` (55 Vitest tests, versions/keys/readme guards, `xcodebuild build`, `./gradlew
clean build test` — 24 new JUnit tests plus the boilerplate one, `npm run build`);
`./gradlew clean build test --rerun-tasks` forced (142/142 tasks executed, no
UP-TO-DATE false green); `xcodebuild test` on `iPhone 16, OS=18.5` (16 XCTests);
`pod lib lint --allow-warnings`; `npm run lint` (eslint and prettier genuinely check;
swiftlint is a no-op here for the same reason as on `main` — binary absent, coverage is
CI-only); and the `verify:keys` guard's failure path, re-proven on this line with a key
rename and a `git diff` confirmation before and after.

The analogous next version for this line is `3.1.0`; the README's "Behaviour changes"
section on `7.x` is titled accordingly (the branch's own copy says `4.1.0`, which is
`main`'s next version, not this line's).

## Published lines

The iOS SDK moved from CocoaPods to Swift Package Manager, and the plugin split from a
single Capacitor 5 target into three lines: two maintained, one frozen.

| Line | Branch        | Capacitor | iOS min | dist-tag | Version  |
| ---- | ------------- | --------- | ------- | -------- | -------- |
| 8.x  | `main`        | 8         | 15      | `latest` | `8.1.4`  |
| 7.x  | `7.x`         | 7         | 14      | `cap7`   | `7.1.4`  |
| 2.x  | `release/2.x` | 5 and 6   | 13      | `cap6`   | `2.11.3` |

**Both maintained lines expose `Package.swift` and `CapacitorKhipu.podspec`**, so a
merchant can install via SPM or CocoaPods on either one. The `2.x` line ships no
`Package.swift`: it stays CocoaPods-only, because Capacitor 6's own guide calls its SPM
support experimental, and the `capacitor-swift-pm` package that would be required
conflicts on resolution. Between the two maintained lines, what differs is which package
manager each line's example app demonstrates: `7.x` uses CocoaPods (Capacitor 7's
default) and `main` uses SPM (Capacitor 8's default), so together they exercise both
paths against real builds.

All three lines are published to npm, as of 2026-12-22, with these dist-tags:

```
{ latest: '8.1.4', cap6: '2.11.3', cap7: '7.1.4' }
```

**A version can take a couple of minutes to appear after `npm publish`.** release-it 21
runs `npm publish` before the git commit, tag and push, and aborts if it throws, so a
release tag on `origin` means npm accepted the upload. On 2026-10-01 `7.1.1` was
accepted, but npmjs.com showed it as *validating* and the registry did not list it for
about two minutes. In that window `npm view` answers `E404` and `npm pack` `ETARGET`,
and the local npm cache keeps that answer, so query with `--prefer-online`. A missing
version in the first minutes is not a failed publish. On 2026-12-03 `8.1.3` took about
a minute and a half and `7.1.3` about three. The abbreviated metadata that `npm install`
reads (`Accept: application/vnd.npm.install-v1+json`) still listed `cap7` on `7.1.2`
for a while after the full document had `7.1.3`, so check the full document,
`https://registry.npmjs.org/capacitor-khipu`, before concluding anything.
On 2026-12-22 the registry dated `7.1.4` at 00:35:28 UTC and `8.1.4` at 00:37:09 UTC,
between half a minute and a minute after each GitHub release, which release-it creates
only after `npm publish` returns.

**A GitHub release that release-it creates takes the Latest label, whatever its
version.** `7.1.3`, published after `8.1.3` on 2026-12-03, carried it until 2026-12-22.
That day `7.1.4` went out first and `8.1.4` second, so the label is on `v8.1.4`, as
npm's `latest` is. Publish `7.x` before `main` to keep it there. npm's dist-tags do not
depend on the order.

**Rehearse each release with `release-it <version> --dry-run --ci` first.** A dry run
executes only read-only commands: it checks the npm session (`npm whoami`), the branch,
its upstream and the changelog, and publishes, commits and tags nothing. On 2026-12-22
it caught an expired npm session (`ERROR Not authenticated with npm`; `npm whoami`
answered `E401`), fixed with `npm login`. Run it with Node 22 and
`GITHUB_TOKEN=$(gh auth token)`, as the release itself.

## Defects fixed that reached merchants in production

1. **Crash from `as!`** in iOS option mapping: a `title: 123` sent from JS crashed the
   app mid-payment. The wrong-typed value is now discarded instead of crashing. Covered
   by `testDiscardsWrongTypedValuesInsteadOfCrashing`.
2. **The payment screen never appeared** when the merchant already had its own modal on
   screen: UIKit refuses to present over a controller that is already presenting. Added
   `KhipuPlugin.topMost(from:)`, which walks the presentation chain.
3. **The web layer's timeout never fired**: `KWS_TIMEOUT` and `KHIPU_WEB_ROOT` were
   declared with `:` instead of `=` — type annotations with no initializer — so they
   were `undefined` at runtime.
4. **The README was wrong on three points**, each with a real consequence: it said iOS
   needs no configuration (without `LSApplicationQueriesSchemes` the SDK silently skips
   opening the bank app, **with no error**, so 2FA never happens); it asked for
   `kotlin-gradle-plugin:1.9.0` when the Android SDK is built with Kotlin 2.0.21 (a
   merchant with their own Kotlin sources fails to compile); and it carried no
   compatibility matrix, so after `4.0.0` shipped, a merchant on Capacitor 7 would hit
   an unexplained `ERESOLVE` with no hint that `@cap7` exists.
5. **`npm run verify:android` could never work**: the plugin's `android/build.gradle`
   did not declare the Maven repository that hosts `com.khipu:khipu-client-android`,
   which is not on Maven Central.

## What was built

- A **test harness** in `example/`, exercising all 21 `KhipuOptions` fields with
  **per-field tri-state**: an "include" toggle distinguishes "key not sent" from "key
  sent with a value" — the same distinction the native SDKs make, and without it their
  default behaviour cannot be tested.
- **95 tests** where before there were zero for JS and two broken for iOS: 55 JS/TS and
  guard tests (Vitest), 24 Android (JUnit), 16 iOS (XCTest).
- **Three guards** in `scripts/`, protecting invariants nothing else watches: that
  `KhipuClientIOS` stays in sync between `Package.swift` and the podspec; that every
  TypeScript block in `README.md` still compiles against `src/index.ts`; and that the
  option and result vocabulary does not drift, checked as ten surface checks across
  seven files — `src/definitions.ts` against the Swift options mapper, against
  `KhipuOptionsMapper.java` (not `KhipuPlugin.java`, which holds no option key at all),
  against the harness catalogue, and against `src/web.ts`, plus the two result builders,
  `KhipuPlugin.swift` and `KhipuResultReader.java`, checked back against the same
  contract. All three guards have tests for their failure path, not only their success
  path.
- **CI on GitHub Actions**, the repository's first, running on `main` and `7.x`.

## CI operational notes

CI's first run, on 2026-09-05, failed on **both** maintained lines from the same cause:
`package.json` and `package-lock.json` were out of sync for the runner's npm. The lock
had been generated with npm 11.16 under Node 26, and CI runs Node 22, whose npm resolves
a different dependency tree; `npm ci` is strict about that mismatch and fails, while a
local `npm install` doesn't notice it.

**Rule: regenerate any lockfile in this repo with
`~/.nvm/versions/node/v22.23.2/bin/npm install`, not Homebrew's Node.** And do it per
line, not once — the fix is **not cherry-pickable** between lines: `main` and `7.x`
have different dependency trees, so each branch that touches its lockfile needs its own
regeneration with the Node 22 npm.

**A targeted change is the exception: make it with npm 11, then check it with the Node 22
npm.** The lockfiles carry `libc` fields on the platform binaries of rollup and rolldown,
which npm 11 writes and Dependabot keeps. Node 22's npm (10.9) drops them on any
`npm install`: an override that moved one package came out as a 72-line lockfile diff.
For an override or an `npm update <pkg>`, run `npx -y npm@11 install`, confirm with
`git diff --stat` that only the intended package moved, then delete `node_modules` and
run `npm ci` with the Node 22 npm, which is what CI does. #65 and #66 were made this way.
A full regeneration still follows the rule above.

Separately, if the iOS job's simulator destination ever becomes ambiguous: pin the
runner's actual runtime version. `OS=latest` does not work — `xcodebuild` rejects it,
confirmed when this was investigated.

**A failed `example` job with no cause may be the runner: rerun it before
investigating.** On 2026-12-03 the push of `2e878b1` to `7.x` failed in
`:app:packageDebug` with `A failure occurred while executing
com.android.build.gradle.tasks.PackageAndroidArtifact$IncrementalSplitterRunnable`, no
nested cause and no stack trace. The push only moved npm lockfiles that never reach the
Android build, the same tree built locally, and `gh run rerun <id> --failed` passed on
the same commit. If a rerun fails too, rerun again with `--debug` and read that log.

### Verifying a check, before trusting it

Six checks in this project reported green while measuring nothing, in a single day of
work across the four bridge repositories. Every one had the same shape: the method could
not distinguish "I found nothing" from "there is nothing". A grep for accented characters
that cannot see Spanish without diacritics. A SwiftLint step that exits 0 when the binary
is absent. A count of exception tables that is identical with and without the fix it was
looking for. A test double that satisfied both the correct and the broken mechanism. A
guard pointed at a file the keys had moved out of, which would have matched an empty set
against an empty set. And a `sed` that failed with the wrong flag syntax, printed its
error, and left the next command's green output looking like an answer.

Two habits catch these, and they catch different failures:

- **A positive control** — search for something you know is present, mutate the thing the
  check is supposed to notice — proves the instrument can see.
- **Confirm the experiment happened** — `git diff` after applying a mutation, before
  reading any result — proves there was something to see.

The second is the one usually skipped, and it covers the worse case: a healthy
instrument faithfully measuring an event that never occurred.

A variety this section didn't have yet, measured by a peer project: `pod trunk push`
failed with the same `Calling the GitHub commit API timed out` error and the same exit
code across four consecutive releases — and two of them published anyway while two did
not. Nothing in the message or the exit status tells the two outcomes apart. The
entries above are about a *check* that cannot see; this one is about a *tool* whose own
success and failure look identical in its output. The report cannot be the verdict —
the state has to be checked afterwards, independently.

## Verified on device

**As of 2026-09-05**, before the `plugin-hardening` branch moved the Android SDK to
`2.28.4` (by way of `2.28.3`) and the iOS
SDK to `2.16.6` (see "Known pending" below — neither version has been re-verified on a
device since). Every row
was run against the SDK version named in the last row, on that date; a later dependency
bump invalidates only the rows measured against the version that changed, not the rows
above them.

|                                  | Line 7 (CocoaPods)             | Line 8 (SPM)            |
| -------------------------------- | ------------------------------ | ----------------------- |
| iOS: native install              | `pod install`, confirmed       | `CapApp-SPM`, confirmed |
| iOS: SDK resource bundle         | confirmed                      | confirmed               |
| iOS: `title` and brand colours   | confirmed                      | confirmed               |
| iOS: dark theme and `showFooter` | not tested                     | confirmed               |
| Android: builds and renders      | confirmed                      | confirmed               |
| SDK version this table measured  | iOS `2.16.5`, Android `2.27.0` | iOS `2.16.5`            |

The biggest risk going in — that SDK resources would fail to load when built by SPM
instead of CocoaPods — **is resolved**: the bundle changes name and location depending
on the package manager (`KhipuClientIOS.bundle` inside the framework under CocoaPods,
`KhipuClientIOS_KhipuClientIOS.bundle` at the app root under SPM), and the logo and
fonts load correctly either way.

## Verification with apps built from scratch

After publishing, three empty apps were built, one per major version. Each installed
the plugin using the command its own README gives, following **only** the published
documentation — nothing known from inside the repo. All six combinations reached the
payment screen with a real `operationId`.

|                  | iOS                  | Android                     |
| ---------------- | -------------------- | --------------------------- |
| Cap 6 (`@cap6`)  | `v2.16.5`, CocoaPods | `v2.27.0`, **needs Kotlin** |
| Cap 7 (`@cap7`)  | `v2.16.5`, CocoaPods | `v2.27.0`, no Kotlin needed |
| Cap 8 (`latest`) | `v2.16.5`, **SPM**   | `v2.27.0`, no Kotlin needed |

The apps were deleted once the exercise was done. To repeat it for the next release,
with `<N>` the Capacitor major version:

```bash
mkdir doctest-cap<N> && cd doctest-cap<N>
npm init -y
npm i @capacitor/core@^<N> && npm i -D @capacitor/cli@^<N> esbuild
npx cap init "Doctest Cap<N>" com.khipu.doctest.cap<N> --web-dir=www
npm i @capacitor/ios@^<N> @capacitor/android@^<N>
npm install capacitor-khipu@<dist-tag>     # exactly the command the README gives
npx cap add ios && npx cap add android
```

Then a minimal page calling `Khipu.startOperation({operationId, options})`, bundled
with esbuild because the import does not work without a bundler, and **only** the setup
steps the README calls for: the `LSApplicationQueriesSchemes` in `Info.plist` and, before
`8.1.3` and `7.1.3`, the khenshin Maven repository in `allprojects`. Anything that turns
out to be needed and is not written down is the finding.

Two practical notes: use Node 22, since Homebrew's Node 26 builds a different
dependency tree; and point `xcodebuild` at the simulator **by UDID**, not by name, which
is ambiguous once several runtimes are installed.

All three documented install commands resolved correctly, checked against the
registry: `@cap6` to `2.11.3`, `@cap7` to `3.0.0`, bare to `4.0.0`. And the `7.x`
README's warning holds up: the bare install command in a Capacitor 7 app fails with
`ERESOLVE ... peer @capacitor/core@">=8.0.0" from capacitor-khipu@4.0.0`.

**The finding this exercise uncovered, that no test in the repo could have uncovered:**
the Kotlin plugin **is** required on Capacitor 6. The README said it was not, and that
claim had been written by looking at the repo's own example apps, which are Capacitor 7
and 8. Measured on the from-scratch Cap 6 app:

| AGP                   | Kotlin plugin                    | Result                                                     |
| --------------------- | -------------------------------- | ---------------------------------------------------------- |
| 8.2.1 (Cap 6 default) | none                             | fails: hundreds of `Duplicate class androidx.compose.ui.*` |
| 8.2.1                 | 1.9.0 (what docs.khipu.com said) | fails: `Unknown Kotlin JVM target: 21`                     |
| 8.2.1                 | 2.0.21                           | builds                                                     |
| 8.7.2                 | none                             | builds                                                     |

`androidx.compose.ui:ui` is multiplatform: something has to request the
`org.jetbrains.kotlin.platform.type` attribute, or Gradle resolves the `jvmstubs`
variant and it collides with `ui-android`. The Kotlin plugin requests it; so does AGP
8.7 and later. **The axis is AGP, not the Capacitor major version** — Capacitor 6 ships
AGP 8.2.1, while 7 ships 8.7.2 and 8 ships 8.13.0. Fixed in all three lines' READMEs,
and `2.11.3` was published specifically for this.

The exercise also reproduced, outside the harness, the `locale` divergence: the same
operation with no `locale` came up in Spanish on iOS and in English on Android.

### This round (`plugin-hardening`, pre-publish)

This branch has not been published, so the exercise above could not be repeated as
written: installing by dist-tag would have tested the old release, not this branch's
code. Instead, two apps were built from nothing, Capacitor 7 and Capacitor 8, each
installing the plugin from a **local `npm pack` tarball** rather than a dist-tag.
Packing also exercises the `files` array in `package.json` — the same place a package
can ship incomplete and nobody finds out until after publishing.

Both lines were built on **both** native platforms. **This line's app — Capacitor 7 —
went through CocoaPods**: `npx cap sync ios` ran `pod install` itself and produced a
workspace, resolving `KhipuClientIOS 2.16.6` and `Starscream 4.0.8`. The Capacitor 8 app
used SPM (`CapApp-SPM`, no Podfile). The Starscream pin exists so the two package
managers stop resolving different dependency graphs, and this is the first time both
paths were exercised against it.

The README's usage snippets were copied literally into a **TypeScript strict** file, and
`tsc --noEmit` passed on both lines. This check is now part of the recipe because the
previous round bundled with esbuild alone, which strips types without checking them —
exactly how a contract requiring every option key shipped with a README example that did
not compile.

Kotlin-free Android builds succeeded on both lines. **This line's** ran at AGP `8.7.2`
— the exact boundary where the README's "you do not need Kotlin" claim starts being
true, which makes it the stronger data point: the Capacitor 8 app's Kotlin-free build
ran at AGP `8.13.0`, well past the boundary, where a regression at the edge would not
show up.

**Not verified: no real payment was run on either line.** There are no Khipu API
credentials in this environment, so there is no `operationId`, so nothing past the
plugin being wired in and callable was exercised.

## End-to-end payments on device

Real payments driven through the from-scratch doctest apps, against a production
developer account whose only bank is DemoBank. Every row below is a payment the SDK
carried to `result: "OK"` with the exit screen "¡Listo, transferiste!" (rendered as
"Ready, you have transferred!" on an English-language emulator), so the key sets are
comparable to each other one for one. The first eight rows were measured 2026-09-12, the
last four 2026-10-01.

| line | platform | SDK | `Object.keys(result)` |
| --- | --- | --- | --- |
| Cap 8 | iOS | `2.16.6` | 8 keys, `continueUrl`/`failureReason` present as `null` |
| Cap 7 | iOS | `2.16.6` | 8 keys, both present as `null` |
| Cap 7 | Android | `2.28.3` | 6 keys, both absent |
| Cap 7 | iOS | `2.17.1` | 8 keys, both present as `null` |
| Cap 8 | iOS | `2.17.1`, post-fix | **6 keys, both absent** |
| Cap 7 | iOS | `2.17.1`, post-fix | **6 keys, both absent** |
| Cap 8 | Android | `2.28.5` | **6 keys, both absent** |
| Cap 7 | Android | `2.28.5` | **6 keys, both absent** |
| Cap 8 | Android | `2.28.6`, `8.1.1` from npm, debug | 8 keys |
| Cap 7 | Android | `2.28.6`, `7.1.1` from npm, debug | 8 keys |
| Cap 8 | Android | `2.28.7`, local pack, release with R8 | 8 keys, `continueUrl`/`failureReason` present as `null` |
| Cap 7 | Android | `2.28.7`, local pack, release with R8 | 8 keys, both present as `null` |

The four six-key rows measured `8.0.0`/`7.0.0`, which omitted the two empty keys — that
is why they show six. **`8.1.0`/`7.1.0` send all eight**, the three optional ones holding
`null` (see "The encoding of an empty result field"). The rows are kept because what they
establish is still true and still the point: the two platforms agree with each other, and
both lines agree, measured on device rather than argued from source. Only the encoding of
the empty ones changed afterwards, and it changed on both at once.

**The two R8 rows have a negative control, and it matters more than they do.** Each
doctest app was built as a release with `minifyEnabled true`, signed with the debug key,
and with no rules of its own in `proguard-rules.pro`. The same build of the published
`8.1.1` and `7.1.1`, on `2.28.6`, ends at once in `result: "ERROR"` with zero events and
no crash, before the bank picker appears, on both lines. That is IKW-1266 as a merchant
who turned on R8 meets it, and it shows the test tells a fixed build from a broken one
instead of passing either way. The Capacitor templates for 7 and 8 ship
`minifyEnabled false`, so a merchant who never touched it is not affected. Two harness
details to keep: Capacitor writes `console.log` to logcat only in debug builds unless
`loggingBehavior: 'production'` is set, and a `uiautomator dump` that fails leaves the
previous `/sdcard/ui.xml` in place, so delete it before each dump or the driver reads a
stale screen.

**What these runs establish, and what they are not for.** The verdict is the SDK's own
result, read from the driver log: every row resolved `result: "OK"` with the exit screen
the payer saw. That is what these runs measure — the bridge launches the SDK, the flow
reaches its end, and the result comes back into the host language with the right shape.
**Server-side reconciliation is not our gate** (decided 2026-09-12): the backend owns it,
so do not poll `GET /v3/payments/{id}` for `status: done` before calling a box green.

That matters because those fields are easy to lose days to. Three of the first six sat at
`verifying` with no `conciliation_date` for hours, and the cause is real: all six were
minted at 1000 CLP while several were in flight together, and reconciliation cannot tell
concurrent operations apart when they share an amount — the test RUT is constant, so the
amount is all that is left to distinguish them by. The supported claim is the narrow one,
**concurrency plus a shared amount**, not "a repeated amount collides": a sibling project
reuses 200 CLP across every test and sees no delay when nothing else is live. **Keep
minting a random amount per payment regardless**, as the drivers now do — not as a
verdict, but because it keeps each operation attributable to one box and removes the
variable for free.

**Two fields that look like verdicts and are not.** `authorizer_operation_code` is a
per-reconciliation-batch value, not a per-payment authorisation: across 14 operations
spanning two projects, two platforms and two merchants it took exactly **two** distinct
values, grouped by reconciliation date. An earlier version of this document read two
same-day payments sharing a value as one bank authorisation credited to two records, and
called one of those greens false. That was wrong. Its absence means nothing either — a
sibling session has an operation that reached `done`/`normal` without the field at all.
Whether the window is the calendar day or one batch run was never measured.

**The amount on DemoBank's screen is not the amount minted, and that is correct.** This
test merchant is configured with a **10% discount**, applied server-side, so the screen
shows what the payer actually pays: `round(amount * 0.9)` reproduces it exactly across
nine payments in three projects (five of them ours: 8407→7566, 3105→2794, 3237→2913,
8082→7274, 7804→7024).

Unlike the two fields above, this one misleads nobody — it is right, and it answers a
different question: what the payer pays, not what was minted. An earlier version of this
document filed it alongside them as "a third thing that looks authoritative and is not",
which was wrong. The operational point is narrower: a harness must not compare that
number against the minted amount as though they should match. Compare against
`round(amount * 0.9)`, or do not compare it at all.

The cardinality is the lesson: 32 hex characters look unique, and on a three-payment
sample a batch value is indistinguishable from a collision bug. Count the distinct values
over a wide sample before reading meaning into one.

None of this touches the key measurement, which comes from the `KhipuResult` the bridge
handed back and not from reconciliation. Separately, **the web layer has never been
exercised by a real payment**, and it is the most-changed code in this pass.

## The encoding of an empty result field

**Settled 2026-09-15: the key is always present and carries `null`.** This applies to the
three fields the Android SDK declares `@Nullable` — `exitUrl`, `continueUrl`,
`failureReason` — and to no others. Published type: `string | null`.

This took two attempts in one week and the record of why is worth more than the outcome.

`8.0.0` went the other way, aligning both platforms on *omitting* the key. The argument
was that `KhipuResult` declared `string | undefined`, which `null` does not satisfy, so
iOS was contradicting the published type. **That argument was weaker than it was
presented.** `tsc --strict` flags neither `=== null` against `string | undefined` nor
`=== undefined` against `string | null` — verified in both directions with a positive
control that does fail. The declaration only bites on assignment, so changing the `.d.ts`
was as available as changing the bridge, and treating the type as ground truth begged the
question it was supposed to answer. Credit for the objection goes to the `cordova-khipu`
session, which reproduced the experiment symmetrically.

What actually decides it is that this plugin is one of four, and the other three had
already converged:

| plugin | encoding | how it got there |
| --- | --- | --- |
| `cordova-khipu` | present as `null`, both platforms | deliberate, shipped `2.11.0` |
| `react-native-khipu` | present as `null`, both platforms | deliberate, type widened to `string \| null` |
| `flutter-khipu` | split, but invisible in Dart | no stake; `map['k']` is `null` either way |
| `capacitor-khipu` | was the only one omitting | corrected here |

And upstream agrees: `KhipuResult.asJson()` builds its `Gson` with `serializeNulls`,
verified in the `2.28.4` and `2.28.5` bytecode. The SDK's own serialisation emits the
three keys holding `null`.

**What is *not* in dispute, and never was:** which fields are optional. `javap` on the
AAR puts `@Nullable` on exactly `getExitUrl`, `getContinueUrl` and `getFailureReason`,
and `@NotNull` on the other five. Every bridge applies its optional handling to those
three and only those three. There were never two contracts — one contract, two encodings
of emptiness. That framing came from the `flutter-khipu` session and is the clearest way
to hold the problem.

**Version.** Shipped as `8.1.0` / `7.1.0`, a minor, with `8.0.0` and `7.0.0` deprecated
on npm pointing at them. Strictly this is a breaking change and wants a major, but the
versioning scheme adopted the same morning — plugin major equals Capacitor major — leaves
no free major inside a line, and the two releases being corrected were hours old with
effectively no adoption. `npm deprecate` is the tool built for exactly that population.
`cordova-khipu` shipped the equivalent change as a documented minor too.

**The scheme's ceiling is real and unresolved.** Tying the major to Capacitor's was
recommended here as removing it "for good"; it relocated it. The next breaking change
inside a maintained line will face the same wall. Options when that happens: wide bands
(`70.x` for Capacitor 7, `80.x` for Capacitor 8), or accept documented minors as the
convention. Decide it before it is urgent.

**How to hand a result-shape change to the docs session.** Twice in one week the code
and the README were right and the *summary* sent to `khipudocs` was wrong. The first
said "breaking, iOS only", which described the diff of `7.0.0` rather than the merchant's
position; the second described the new state without saying where it is reached from. A
reader building a migration guide from either would have told Android merchants they had
nothing to check, when Android is the only side that changed.

So state it as a delta, per platform, against the last stable release — not as a
description of the new behaviour:

| platform | on `3.x` | on `7.1.0` | changes? |
| --- | --- | --- | --- |
| iOS | `null` | `null` | no |
| Android | key absent | `null` | **yes** |

A well-written README does not protect against this, because whoever writes the other
side's documentation works from the summary.

## Cross-SDK finding to report upstream

**The two native SDKs disagree on the `locale` default.** When the merchant does not
send the key:

```
iOS      KhipuOptions.swift:70   var _locale: String = "es_CL"
Android  KhipuOptions.kt:39      var locale: String? = null
```

So iOS forces Chilean Spanish, while Android follows the phone's language. This was
observed with the same operation and the same payload: the screen came up in Spanish on
iOS and in English on Android, with the emulator set to English. This is not a plugin
defect — the mapper omits the key correctly — but an inconsistency between the SDKs, and
it is worth reporting to those teams.

It surfaced **thanks to the harness's tri-state fields**: if the example always sent
`es_CL`, as the previous one did with everything hardcoded, both sides would have
looked the same and the difference would have stayed hidden until a merchant reported
it.

## Known pending

- **`tar` is forced to 8 under `@capacitor/cli`, through `overrides` in `package.json`
  and `example/package.json`, on both lines. Drop it when `@capacitor/cli` asks for tar 8
  itself.** Every `@capacitor/cli` up to `9.1.0` asks for `tar ^7.5.3`, and 16 of the 17
  advisories against tar `7.5.22` are fixed only in `8.0.0` or `8.0.2`, so Dependabot
  could not move it: 34 alerts were open on `main` on 2026-12-07, and this line, which
  gets no alerts of its own, had the same version. Upstream, ionic-team/capacitor#8768
  moves the CLI to `^8.0.2`; on 2026-12-07 it was unreviewed and targets Capacitor 9
  only, so it may never reach the 8 and 7 lines.
  - **The risk was never real here; the override clears the alert list.** The CLI calls
    tar in one place, `extract({ file, cwd })`, on the five templates inside its own
    package (`cap add`, every `cap sync`, `cap migrate`). Every advisory needs a crafted
    archive, and none is ever read.
  - **tar 8 rewrote its API, but that call still works.** The five templates of
    `@capacitor/cli` `8.6.2` and `7.6.10` extract identical (paths, types, modes,
    content) with tar `7.5.22`, `8.0.3` and `8.1.4`, and `cap sync android` writes the
    same `capacitor-cordova-android-plugins` with `7.5.22` and `8.0.3` on both lines.
    The lockfiles hold `8.0.3`, the newest release past the seven-day cooldown on the
    day; tar 8 needs Node 22, which the repository already requires.
  - **Nothing reaches a merchant.** npm reads `overrides` only in the root project, so
    the copy in the published `package.json` is ignored where the plugin is installed.
  - **To drop it**, remove both `overrides` blocks and check with `npm ls tar`, at the
    root and in `example/`, that the CLI's own range resolves tar 8. Otherwise the
    alerts come back.

- **`khipu-client-android 2.30.1` improves how a payment is resumed when Android kills
  the app's process. Published in `8.1.4` and `7.1.4` on 2026-12-22.** The API the
  plugin uses does not change, and the update is recommended for every merchant.
  - **The GitHub releases of `8.1.4` and `7.1.4` carry a note for Android merchants**
    with the wording of this entry's first line, plus that the SDK still comes from
    Maven Central. The packages, checked from the registry by dist-tag, pin `2.30.1`.
    The docs session checked the Capacitor page on docs.khipu.com, and it needs no
    change: it cites neither the Android SDK's version nor the plugin's latest version.
  - **The API the plugin calls is byte-identical.** `KhipuKt`, `KhipuOptions` with its
    `Builder` and `Theme`, `KhipuColors` with its `Builder`, `KhipuResult` and
    `KhipuEvent` have the same bytes in both AARs. 56 of the 297 classes differ or are
    new, all internal to the SDK's payment screen, and the plugin calls none of them. So
    the note on `2.30.0` below, that a release changes only three version constants,
    does not hold for this one.
  - **The rest of the AAR does not change**: the dependencies in the `.module` and the
    `.pom`, and every entry outside `classes.jar`, the manifest and `proguard.txt`
    included. `kotlin-stdlib` stays at `2.0.21` and the Kotlin metadata at `2.0.0`, so
    the README's Kotlin note still holds.
  - **From `2.30.1` the SDK is published only on Maven Central**, no longer on Khipu's
    Nexus. Since `2.30.0` the plugin and the example app declare only `google()` and
    `mavenCentral()`, so the build does not change. With `--refresh-dependencies`,
    Gradle gets a 404 from Google's Maven and takes the `.module` and `.pom` from
    `repo.maven.apache.org`, and the AAR it caches has the SHA-1 Central publishes.
  - **`releaseRuntimeClasspath` differs only in the SDK's own coordinate**: 150
    artifacts on `main` and 148 on `7.x`, before and after.
  - **The published `-sources.jar` is a placeholder**: a `README.md` and a manifest, no
    code, where `2.30.0`'s carried the sources. Builds do not use it; an IDE shows the
    SDK decompiled.
  - **Checked on both lines on 2026-12-22.** `npm test` (57 tests), `verify:versions`,
    `verify:keys`, `verify:readme`, `verify:android` and the web build pass. The example
    app builds as the CI's `example` job does, with `cap sync android` and
    `assembleDebug`, and has `2.30.1` in its runtime classpath. iOS does not change; the
    CI's `ios` job covers it. The CI of both merges passed, the `example` job included.
  - **Not checked: a real payment on `2.30.1` through this bridge, or resuming a payment
    through it after Android kills the process.** The SDK session tested that natively
    with `2.30.1`'s code, a DemoBank payment with the process killed during the
    authorisation.

- **`khipu-client-android 2.30.0` is on Maven Central (IKW-1278), so the plugin and the
  README drop Khipu's Nexus repository. Published in `8.1.3` and `7.1.3` on
  2026-12-03.** Up to `2.28.7` the SDK was only on
  `https://dev.khipu.com/nexus/content/repositories/khenshin`, which the plugin declared
  in `android/build.gradle` and the merchant in `allprojects`. `2.30.0` and its two
  Khipu dependencies, `com.khipu.khenshin:protocol:1.0.60` and
  `com.khipu.khenshin:khenshin-java-securemessage:4.0.0.32`, answer 200 on
  repo1.maven.org. `2.29.0` does not exist: a tag with no artifacts, 404 on Central.
  The frozen `2.x` line (`@cap6`) stays on `2.27.0` and on Nexus, so a merchant on
  Capacitor 5 or 6 still needs that repository, and loses the build if Nexus goes away.
  - **The GitHub releases of `8.1.3` and `7.1.3` carry a note for Android merchants**:
    the Nexus line can go from `allprojects`, and securemessage changes its group, so a
    build that excludes, forces or substitutes `com.browser2app:khenshin-java-securemessage`
    has to move to `com.khipu.khenshin`. The packages, checked from the registry by
    dist-tag, pin `2.30.0` and declare no Nexus. The docs session was told the version
    numbers, so it can drop the repository step for those versions and keep it for
    `@cap6`.
  - **`releaseRuntimeClasspath` differs in two coordinates, on both lines**, measured
    with Nexus removed and `--refresh-dependencies`: the SDK version, and securemessage
    moving from `com.browser2app` to `com.khipu.khenshin` at the same `4.0.0.32` (150
    resolved artifacts on `main`, 148 on `7.x`, before and after). The classes stay in
    the same Java packages: securemessage's three entries and protocol's 96 are
    identical by content between the Nexus and Central jars; only the zip bytes differ.
  - **The AAR differs from `2.28.7` in three classes, all version constants.** 325 of
    328 entries are identical. `javap -c` on the other three shows only the version
    string: `BuildConfig.VERSION_NAME`, the `v2.30.0` footer in
    `KhipuActivityKt$MainComponent$7`, and `KhipuSocketIOClient`, which sends it to the
    server as `clientVersion` in the socket handshake. The SDK team says the same three
    change on every release. Per their local copies of the server, not checked against
    what is deployed, `clientVersion` is only stored as payment metadata, and nothing
    decides anything on it.
  - **Two apps built from scratch, Capacitor 8 (`8.6.3`) and 7 (`7.6.11`), assemble
    debug and release with only `google()` and `mavenCentral()`**, installing the plugin
    from an `npm pack` of each branch and following only its README. `verify:android`
    passes on both lines.
  - **A real payment on `2.30.0` passed, through cordova-khipu rather than this bridge.**
    The Cordova session ran its example app with the SDK from Central and no Nexus, on
    DemoBank staging and an API 36 emulator: `result: 'OK'`, 26 events ending in
    `succeeded`, no errors in logcat, as the SDK session reported it. That covers the new
    `clientVersion` against the server.
  - **A real payment through this bridge passed on both lines, on 2026-12-03.** The two
    apps built from scratch above, debug builds, on a Pixel 8 emulator at API 34, paid
    through DemoBank with one operation each, created by Emilio. Both ended in
    `result: 'OK'` with all eight result keys, 22 events from `start` to `succeeded`, the
    `operationId` passed in, and the SDK footer reading `v2.30.0`. No crash: the only
    `E/` lines from the app's process were WebView and OpenGL emulator noise. Those
    operations had no `payer_email`, so the SDK asked for one, which a payment created
    with it skips.

- **`khipu-client-android 2.28.7` ships the SDK's R8 consumer rules (IKW-1266).
  Published in `8.1.2` and `7.1.2` on 2026-10-01.** `2.28.6` and earlier published an empty
  `proguard.txt` in the AAR, so under R8 the SDK's public API and protocol classes were
  stripped or renamed unless the merchant copied the rules from docs.khipu.com by hand,
  and the payment ended in `ERROR` as soon as it started. `2.28.7` ships four rules that
  R8 applies on its own; across the AAR, `proguard.txt` goes from 0 to 1035 bytes,
  `AndroidManifest.xml` is identical and `releaseRuntimeClasspath` differs in the SDK
  version alone. Measured on device with R8, failing on `2.28.6` and passing on `2.28.7`,
  on both lines: see "End-to-end payments on device".
  - **The other half of IKW-1266 never reached this bridge.** Under R8,
    `KhipuResult.asJson()` emitted renamed keys even with the docs rules, because those
    keep only public and protected members and the Kotlin backing fields are private.
    `KhipuResultReader` calls `asJson()` nowhere: it builds the result from string
    literals and public getters, which R8 leaves alone.
  - **The README has an "R8" section** in "Android setup": from `8.1.2` (`7.1.2` on
    Capacitor 7) the merchant needs no rules of their own, and it lists the four rules
    for whoever cannot upgrade yet. The GitHub releases of both versions carry the same
    note.

- **`khipu-client-android 2.28.6` replaces ML Kit with ZXing (IKW-1264). Published in
  `8.1.1` and `7.1.1` on 2026-10-01, before the device check this entry had set as the
  gate, by decision. That check is still pending.** The SDK now decodes the QR of a
  QR-type `AuthorizationRequest` with `com.google.zxing:core:3.5.4` instead of ML Kit.
  Nothing changes for the bridge: across
  every class in both jars, `javap -public` shows only the QR helper moving to
  `com.khipu.client.util`, and the bridge never called it. What changes is what the
  merchant's app packages. 16 artifacts leave `releaseRuntimeClasspath`, among them ML
  Kit with its `libbarhopper_v3.so` (3 to 6 MB per ABI), the firebase and datatransport
  telemetry, `kotlinx-coroutines-play-services` and `javax.inject`. Only `zxing:core`
  enters. `play-services-base`, `-basement` and `-tasks` stay, at the same versions,
  through `play-services-location`. The compile classpath differs in the SDK version
  alone. Count resolved artifacts, not lines of `gradlew dependencies`: a line such as
  `play-services-base:18.1.0 -> 18.5.0` disappears when nothing requests `18.1.0` any
  more, while `18.5.0` itself stays. Counting lines first gave 24 and three false
  removals.
  - **`ACCESS_NETWORK_STATE` leaves the merged manifest.** It arrived only through
    `datatransport:transport-backend-cct`, as the example app's manifest-merger blame
    report shows. Nothing here calls `ConnectivityManager`: not the bridge, not
    Capacitor core on either line, not the example. But a merchant whose own code does,
    without declaring the permission, worked by accident until now and gets a
    `SecurityException` on `2.28.6`. The GitHub releases for `8.1.1` and `7.1.1` say so.
  - **Still pending: a real QR on a device.** Neither the SDK team nor this repository
    has decoded a real bank's QR on a device; the SDK's coverage is five Robolectric
    tests. If ZXing cannot read a QR that ML Kit could, that bank's payer is stuck, and
    no bridge can contain it. The public DemoBank test cases list no QR authorisation,
    and whether one exists is still an open question. When the check runs, read the
    version the SDK prints in its footer.

- ~~**`khipu-client-android 2.28.4` carries a crash that kills the merchant's process.**~~
  **Fixed in `2.28.5`; both lines are on it.**
  `KhipuCookieJar.cache` is a plain `java.util.HashSet`, and the class contains no
  synchronisation whatsoever — zero `monitorenter` in the disassembly of `2.28.3` and
  `2.28.4` alike. Every HTTP response carrying a cookie reaches `saveFromResponse` on an
  OkHttp Dispatcher thread, which iterates that set, adds to it, and then iterates it
  again in `persistToDisk`, writing one `SharedPreferences` entry per element. So the
  path races against *itself* whenever two responses land at once, which is ordinary for
  OkHttp — it does not need a second caller to collide with. The thread holding the
  iterator throws `ConcurrentModificationException`, uncaught on a background thread, so
  no bridge can contain it: the merchant's app disappears. Observed firing twice in
  ~700 ms on two Dispatcher threads with identical stacks during an Android run on
  `2.28.3`. The `2.28.4` bytecode is unchanged in this respect, so shipping `2.28.4`
  does not avoid it — the Cap 8 run on `2.28.4` simply did not lose the race. Reported upstream 2026-09-12 with the disassembly
  evidence and a suggested fix. The SDK team went with method-level `@Synchronized` on
  `saveFromResponse` and `loadForRequest` (IKW-1247) rather than a concurrent set,
  because the lock also closes a `size`-then-iterate window in `persistToDisk` that a
  concurrent collection would leave open. Verified in the published AAR and in both
  doctest APKs — see "The gate is lifted" above for the marker, which is **not** the
  `monitorenter` count that diagnosed the bug.

- **Merchants need no manifest entry for `KhipuActivity`.** The AAR's own
  `AndroidManifest.xml` declares
  `<activity android:name="com.khipu.client.KhipuActivity" android:exported="false" …>`;
  this plugin's manifest is empty and the example app does not declare it either, yet
  the payment screen renders — the manifest merger injects it from the AAR. Recorded so
  nobody adds a phantom setup step to the README.
- **The AAR injects location permissions.** Its manifest declares `INTERNET`,
  `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION`, and the merger puts all three
  into every merchant app. Merchants publishing to Play must declare location use in
  their data safety form. Documenting it in the README was considered and deliberately
  left out of the hardening pass; it wants a channel to the Android SDK team.
- **An unknown enum value from the protocol can crash the whole process** — tracked as
  `IKW-1232`, the single ticket all four bridge repositories reference. On a failure
  event the SDK threw
  `JsonMappingException: Cannot deserialize FailureReasonType` inside
  `com.khipu.khenshin.protocol.Converter`, on socket.io's `EventThread`, uncaught: the
  process died, and a dead process cannot resolve or reject anything.

  Status, in three parts, because they resolve at different speeds:
  - _The value that was hit_ is covered. Protocol `1.0.60` adds `USER_DISCONNECTED` and
    `forValue` recognises it.
  - _The mechanism_ is fixed under IKW-1232, which wraps the SDK's 23 socket listeners
    so a throwing handler never reaches the event thread. Expected as a patch release
    after `2.28.0`. That stops the crash — it does not, on its own, stop a terminal
    message that fails to parse from hanging the call. See the next part for that hang
    and how `2.28.4` closes it.
  - _A terminal message that fails to deserialise_ used to leave the call in flight
    indefinitely instead of ending it, the same symptom as a non-terminal failure like
    `FORM_REQUEST`. Verified directly against `khipu-client-android 2.28.3` source:
    `operationFinished` (`KhipuActivity.kt:307`, `:588`) only gated the socket
    connection and a snackbar, never a return to the host app; `buildResult(...)` ran
    exactly once (`:318`), inside `if (khipuUiState.returnToApp)`; and every
    `returnToApp()` call site was either a payer action (the cancel dialog at `:232`,
    the manual-transfer path at `:328`) or sat inside `operationSuccess?.let`,
    `operationFailure?.let` or `operationWarning?.let` (`:445`, `:458`, `:491`) — all
    null, and so skipped, when deserialisation failed. There was no inactivity timer, in
    `2.28.3` exactly as in `2.28.1`. The only recoveries were the payer pressing back and
    confirming the cancel dialog, or this plugin's bridge clearing `savedCalls` on a
    WebView navigation.

    **This document previously recorded this hang as closed by `2.28.3`. It was not.**
    `2.28.1`/`2.28.3` fixed the *decodable* `OPERATION_WARNING` case (see the "Plugin
    hardening pass" section above) and stopped the crash described in the mechanism
    above — going from "kills the app" to "the call hangs" is a real improvement, just
    not the one this document used to claim. An *undecodable* message of any terminal
    type still hung exactly as before, and the item was reopened once the `2.28.3`
    source made that clear.

    **`2.28.4` closes it.** `javap -c -p` on `SocketMessageGuardKt` shows the
    discriminator directly, reproduced against both jars (292 classes in each, so the
    method reads the same thing both times): `2.28.3`'s guard calls only
    `disconnectClient` and `setOperationFinished` on an undecodable terminal message;
    `2.28.4` additionally calls `returnToApp` and `setUnprocessableMessage`. Reading
    `KhipuActivityKt.buildResult` bytecode confirms what that produces: it branches on
    `KhipuUiState.getUnprocessableMessageType() != null`, reads the operation ID, and
    constructs the result with `exitTitle`, `exitMessage` and `exitUrl` as empty-string
    literals, `continueUrl` and `failureReason` as `null`, `result` as the literal
    `"ERROR"`, and an empty `events` array — so the `PluginCall` resolves instead of
    hanging. What the merchant now receives:

    | field | value |
    | --- | --- |
    | `operationId` | populated |
    | `result` | `"ERROR"` |
    | `failureReason` | `null` |
    | `exitTitle`, `exitMessage`, `exitUrl` | `""` |
    | `continueUrl` | `null` |
    | `events` | empty |

    **This interacts with the boundary decision above.** `failureReason` arrives as an
    explicit `null` at the SDK layer, not absent and not `"USER_CANCELED"`. Both our
    readers omit null keys as of 7.0.0 — see "Decide the canonical shape of an absent
    result field" — so the merchant sees the key absent rather than `null`, and sees it
    that way on either platform. That remains our deliberate choice, but it now reduces
    an explicit `null` rather than standing in for a wrong label. A genuine cancellation
    still reports `failureReason: "USER_CANCELED"`.
  - _The deserialisation itself_ is not hardened. Verified against protocol `1.0.60`:
    `forValue` declares `throws IOException`, there is `@JsonValue` and `@JsonCreator`
    but no `@JsonEnumDefaultValue`, the converter configures only
    `FAIL_ON_UNKNOWN_PROPERTIES`, and it is 8 of 8 enums with that pattern. Making
    unknown values degrade instead of throwing is a proposal in the ticket, in another
    repository, neither decided nor prioritised. **Assume it never arrives.**

  A bridge reading only the middle bullet may conclude it needs its own timeout. It does
  not: a timeout over a payment operation that is still alive is worse than the problem.

- **Verify dark mode colour mapping on Android**, and **compare `KhipuResult` fields
  between iOS and Android** on the same operation.
- **`khipu-client-android 2.28.4` has never been exercised at runtime here.** "Verified
  on device" above is against `2.27.0`; the evidence for `2.28.4` is a clean Gradle
  build (`./gradlew clean build test --rerun-tasks`, forced, no `UP-TO-DATE` false
  green) resolving `com.khipu:khipu-client-android:2.28.4` on
  `releaseRuntimeClasspath`, plus the jar's own bytecode markers, not a device run.
  Re-verify on device before trusting that table for `2.28.4`, and before trusting the
  merchant-visible fields recorded above for the undecodable-terminal-message case.
- **`KhipuClientIOS 2.17.1` has now been exercised at runtime**, in three real payments
  on device (see "End-to-end payments on device"), resolved as `2.17.1` in both the
  CocoaPods `Podfile.lock` and the SPM `Package.resolved`. The "Verified on device"
  table above is still measured against `2.16.5` for the packaging questions it covers;
  what `2.17.1` has is live payment evidence, not a re-run of that table.
- **Resolved: took `KhipuClientIOS 2.17.1`, not `2.17.0`.** We held at `2.16.6` because
  `2.17.0` fixed two real defects — denying the location permission used to end the
  operation and return to the merchant's app, and any CoreLocation failure used to leave
  the payment stuck on a spinner with no way out — but **introduced** a wrong-label
  defect of its own: an unreadable terminal message made the merchant receive
  `failureReason: "USER_CANCELED"` when the SDK simply could not read it. Taking
  `2.17.0` then would have traded a hang the payer can see for a wrong label the
  merchant's code would act on. `IKW-1245`, the fix for that defect, has now shipped in
  `2.17.1`. The wait bought exactly what it was for: both `2.17.x` fixes land — denying
  location no longer ends the operation, matching Android, and a CoreLocation failure no
  longer hangs — without the wrong-label defect ever reaching a merchant. The hold is
  resolved, not abandoned.
- **Exercise `canOpenURL` on a physical device** with a bank app installed. The nine
  `LSApplicationQueriesSchemes` are still verified only as a declaration.
- **`exitUrl` shipped mistyped in `2.11.2` and `2.11.3`** (`string` instead of
  `string | undefined`). It stays that way **on purpose**: fixing it would break
  compilation for merchants who already read the field without a guard, and that line
  is frozen. Both maintained lines have had the correct type since `48aabf7`. Without
  this reason on record, someone "fixes" it in a year and breaks merchants in
  production.
- **The `@typescript-eslint` warning** about parsing TypeScript 5.9.3 outside its
  officially supported range (`<5.2.0`). Accepted on purpose: it is exactly the stack
  the official Capacitor 8 plugins run on — `@ionic/eslint-config@0.4.0` is the latest
  release and pins `^5.58` — and stepping off it means maintaining a custom eslint
  config. Without the reason on record, someone reopens this from scratch.
- **A latent `merge()` bug in `example/src/js/storage.js`**: the `colors` guard
  operates on the whole object, so a `stored.colors = {}` would overwrite
  `colors.include` with `false`. Latent, no impact under real-world use, and it only
  affects the harness. A known defect nobody has fixed yet, and those get recorded.
