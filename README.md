Windows reverse engineering and game tooling. PE files, memory, hooks — x64, standalone, no installers.

Tools:

- [pe-info](https://github.com/OnyixRE/pe-info) — PE section table, headers, per-section entropy. `--json`.
- [rva-conv](https://github.com/OnyixRE/rva-conv) — RVA / file offset / VA conversion through the section table.
- [pe-imports](https://github.com/OnyixRE/pe-imports) — import, export and delay-load dump. `--json`.
- [sigscan](https://github.com/OnyixRE/sigscan) — byte-pattern scan with `??` wildcards, module-relative mode for live targets.
- [siggen](https://github.com/OnyixRE/siggen) — minimize a byte range into a unique wildcard signature; ships a corpus verifier.
- [pe-patch](https://github.com/OnyixRE/pe-patch) — JSON patch build/apply/revert with checksum fixup and backups.
- [hook-kit](https://github.com/OnyixRE/hook-kit) — trampoline, IAT and VMT hooks; D3D11 Present detour scaffolding.
- [dbg-bridge](https://github.com/OnyixRE/dbg-bridge) — x64dbg plugin: sigscan output to breakpoints from the command console.
- [trainer-base](https://github.com/OnyixRE/trainer-base) — external trainer skeleton with build-keyed offset config and ImGui panel.
- [pe-scripts](https://github.com/OnyixRE/pe-scripts) — Python triage, batch sigscan, entropy and decompiler dump scripts.

All MIT licensed. Built for Windows 10/11 x86-64.
