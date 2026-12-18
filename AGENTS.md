# MekBitsHitStats

WoW 3.3.5a addon (Lua 5.1) that adds talent and racial hit chance to the character sheet's Hit
field and its tooltip. Cosmetic only: it reads talents, gear and rating in the client and sends
nothing to the server.
Cross-repo rules: the `mekbits:workspace` skill.

## Build and test

- `bash test/run.sh` (needs Docker): `luac5.1 -p` on every file, then `test/run.lua` with client
  API mocks.
- Regenerate `test/dbc_expected.lua` from the server's `Spell.dbc`, `Talent.dbc` and `TalentTab.dbc`:
  `python3 -I test/tools/extract_hit_talents.py <dbc dir> --lua test/dbc_expected.lua`
  (`py -3 -I` on Windows).

## Rules

- `Data.lua` must match `test/dbc_expected.lua`, which is generated and never edited by hand.
- Talents are identified by tab, tier and column, never by name, so every client language works.
- What counts as hit follows what the server applies, not the talent text: check the core code
  (`SpellAuraEffects.cpp`, `StatSystem.cpp`, `Unit.cpp`, `Player::HasItemFitToSpellRequirements`) and
  keep README "Talents it knows" and "Limitations" in step with `Data.lua`.
- The addon sends nothing to the server and changes no combat behaviour; keep it that way.

## Layout

- `Data.lua` talent and racial data; `Calc.lua` the hit calculation; `UI.lua` the character sheet
  hook, tooltip and `/mbhs`
- `test/` harness, client mocks and the generated DBC list
