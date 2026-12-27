# Official Koin agent skills

- Upstream: https://github.com/InsertKoinIO/koin-skills
- Commit: 3bc405a5f69def4a77c0b781c6f4efa967808f1f
- Plugin version: 2.0.3 (tag v2.0.3)
- Retrieved: 2026-12-27
- License: Apache-2.0, see LICENSE
- Documentation: https://insert-koin.io/docs/tooling/ai-agents/

The complete upstream plugin/skills/ tree is copied without modifications into
skills/. Local generation copies it into the selected agents' project skill
directories.
No upstream scripts are run. Kotzilla configuration uses the upstream plugin's
HTTP endpoint, https://mcp.kotzilla.io/mcp; OAuth remains a user login step.

These skills include Gradle examples. Generated AGENTS.md preserves the owning
project's Kotlin Toolchain backend and existing DSL; installing these skills
does not install the Koin Compiler Plugin, Gradle, KSP or the Kotzilla SDK.
