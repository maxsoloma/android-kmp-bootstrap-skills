# Third-party notices

This project is MIT licensed. Kotlin and kotlinx.serialization (JetBrains and
contributors), JetBrains annotations, and the bundled Kotlin Toolchain wrapper
scripts use Apache License 2.0. Original script notices/checksums are retained.
The CLI's executable includes runtime dependencies and their upstream notices.
See `src/main/resources/META-INF/licenses/` for bundled license texts.

Kotlin Toolchain upstream: https://github.com/JetBrains/kotlin-toolchain
Kotlin: https://github.com/JetBrains/kotlin
Serialization: https://github.com/Kotlin/kotlinx.serialization

Official Koin agent skills (Kotzilla/InsertKoinIO), Apache License 2.0:
https://github.com/InsertKoinIO/koin-skills
Vendored unchanged at commit 3bc405a5f69def4a77c0b781c6f4efa967808f1f (plugin 2.0.3)
in `src/main/resources/koin-agent/skills/`, with LICENSE, PRIVACY.md and SOURCE.md
alongside. Included in both skills' CLI sources and copied to generated projects
only for Koin DI with coding agents selected.
