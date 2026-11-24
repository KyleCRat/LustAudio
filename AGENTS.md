# WoW addon reference sources

Use the installed client's local Blizzard exports before online UI-source
references. Apply the `wow-blizzard-ref` skill. Retail code is at
`D:/World of Warcraft/_retail_/BlizzardInterfaceCode/Interface/AddOns/`; art is at
`D:/World of Warcraft/_retail_/BlizzardInterfaceArt/Interface/`.

Do not use GitHub UI-source mirrors as an automatic fallback or redundant
cross-check. If the local export is missing, stale, or its build is unknown,
ask the user in plain chat to update the required export/build. Continue
independent work, but wait for refreshed exports before build-dependent
conclusions. Use remote UI-source comparisons only when explicitly requested,
and identify the builds. An unpinned `live` branch is not the installed client.

# Lua tooling

Use StyLua 2.5.2 and Selene 0.31.0, Lua 5.1, UTF-8, LF, a final newline,
four spaces, and an 80-column wrapping guide. The configurations cover owned
Lua; the explicitly excluded directories under `Libs/` are upstream vendors.
There are no separately maintained embedded libraries in this repository.

Apply formatting with `stylua --verify .`. Before handoff run:

```powershell
stylua --check .
selene .
luac -p LustAudio.lua
git diff --check
```

Resolve TOC/XML file references after load-list changes. Keep nonempty
functions, callbacks, loops, and multi-branch conditionals multiline. Short
single-branch conditionals may collapse; group related declarations and
separate multiline blocks from same-scope neighbors. Review names, spacing,
and behavior even when tools pass. Add only verified runtime globals to
`wow.yml`. Do not modify vendor code to satisfy these checks.

Do not add automated addon tests unless the user explicitly requests them for
specific paths. Validate behavior in game and report any checks still needed.

# Playback invariants

- Detect lust on the player and play at most once per application cycle.
- Preserve suppression of existing buffs/lockouts after loading screens.
- Check secret-value contracts before inspecting aura data.
- Keep explicit previews separate from automatic buff-driven playback.
- Review death, resurrection, duplicate aura updates, and zoning when changing
  playback lifetime. Record material player-facing changes in the existing
  changelog's Unreleased section; version only during release preparation.
