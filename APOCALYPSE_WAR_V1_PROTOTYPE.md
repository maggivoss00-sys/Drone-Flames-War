# Apocalypse War v1.0 — two-unit combat prototype

Scope: Cyber Knight and Laser Trooper only. No factories, extra units, new factions,
God units, production UI, or changes to native unit enums.

## Integration
- Native `Unit.Type` values are unchanged.
- `unit_key`, `faction_id`, and `weapon_key` are additive Unit fields and are
  automatically included by the project's `Save.dump()` / `Save.fill()` reflection.
- `Army.unit_spec()` returns the original native `Army.SPEC` entry for units with
  an empty `unit_key`; custom units overlay only their validated base-type spec.
- `Army.apocalypse_spawn_for_test()` is a development/test hook, not connected
  to production or player UI.
- Cyber Knight uses the original ASSAULT movement archetype, existing navigation,
  and central `_damage()` / `_kill()` paths.
- Laser Trooper uses the original INFANTRY movement archetype, existing target
  acquisition, laser tracer effect, and central `_damage()` / `_kill()` paths.
- The original 11 enum entries and production tables are not changed.

## Run the Godot test
From the project root with Godot 4.7.2:
`godot --headless --path . --script res://dev/test_apocalypse_prototype.gd`

## Validation status
The source and JSON checks can be run without Godot. Runtime combat, rendering,
legacy save loading in the running game, and Android export must still be run in
Godot 4.7.2. This environment did not have a Godot executable or network access
to install one, so this package is **not represented as runtime-tested**.
