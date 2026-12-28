# Architecture

Starlight Client is organized into independent layers:

- `core/` provides events, modules, settings, and platform contracts.
- `adapters/` implements platform-specific integrations.
- `ui/` provides HUD and Click GUI presentation code.
- `features/` contains opt-in client features.
- `tests/` verifies core behavior and integrations.

Dependencies should point from adapters and features toward core abstractions, not in the reverse direction.
