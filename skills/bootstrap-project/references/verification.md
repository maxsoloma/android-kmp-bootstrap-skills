# Verification

Use `<skill>/bin/bootstrap doctor --targets TARGETS` for environment
inspection. Toolchain can provision build tools on first use; iOS requires full
Xcode and a runtime for simulator tests. Optional Android CLI is independent.

Run `<skill>/bin/bootstrap verify PROJECT` or the plan's commands.
Each selected platform has separate Toolchain build and test commands. Logs and
structured results are written under `.bootstrap/`. Failures do not prevent the
other checks from running. Return codes: 0 passed; 1 failed; 2 includes skips.
SwiftUI also gets shared JVM logic checks without Xcode.

`verify` serializes iOS simulator test processes on the same host and bounds the
lock wait by the command timeout. Toolchain 0.15.0's own simulator lock is local
to one JVM; concurrent direct `./kotlin test --platform iosSimulatorArm64` calls
can race during shutdown (observed on 0.13.0). Use `verify` for parallel agent checks, or run direct
native test commands sequentially.

Do not run Toolchain 0.13.0 and 0.15.0 commands that use the same JDK concurrently
on one user cache. They write the shared `extract.cache` flags in different formats
(4 and 5), and each deletes and re-extracts the shared JDK when it sees the other's
flag, so a running process can lose JDK files. In an isolated test the 3.5.0
launcher (0.13.0) crashed in 3 of 3 runs when the 3.6.0 launcher started beside it;
two 0.15.0 launchers ran side by side without failures. Upgrade every installed
copy of these skills. `verify` from 3.6.0 over 3.5.0 projects passed for desktop and
Android, because the CLI uses JDK 25 and those projects JDK 21. Building a 3.5.0 app
(0.13.0) beside a 3.6.0 app (0.15.0) was not tested; both use JDK 21, so expect the
same conflict and build them one after another.

A successful build is not a UI test. Browser unit tests exercise mock transport
and actual origin-local localStorage, native storage tests reopen NSUserDefaults,
and JVM tests reopen temporary files. These do not prove physical-device signing,
app-store publication, CORS/service availability or all privacy/quota policies.
Never claim missing SDK/network/Xcode/browser checks passed.
