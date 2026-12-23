# Deisim EventTap (clean-room LibreHaptics haptics)

Clean-room **0.1.0-beta** haptics mod for **Deisim** (Steam appid 525680, Unity Mono).
Generated with EventForge from the game's own decompiled code (`dump.cs` -> extracted events -> hook
selection -> generated BepInEx plugin); 8 hooks, 8 LHFX rules,
8 effect tags, original first-pass mapping (no vendor code or assets).

Speaks the **LibreHaptics LH Native ABI** (64-byte `LH_EventPacket` over UDP 127.0.0.1:19800
+ Windows SHM ring; `SendSetActiveGame("pc-Deisim")`); the release asset is the `LhNative` variant.
The LibreHaptics Player forwards the packets to the vest/haptics device.

## Install

- **LibreHaptics Player (MODS tab, catalogue):** install the release asset; it drops `DeisimEventTap.dll` into
  `BepInEx/plugins`.
- **Manual:** copy `DeisimEventTap.dll ` from the release zip into `<game>/BepInEx/plugins/`.
- **Requires** BepInEx 5.4.x x64 (Mono) installed in the game folder (the zip carries only the plugin DLL).

Config: `BepInEx/config/dev.chris.eventforge.deisim.cfg` (transport host/port/ActiveGame, capture). Runtime mapping override:
`<game>/BepInEx/config/EventForge/DeisimEventTap/mapping.json` (hot reload, no rebuild;
the same JSON is embedded in the DLL as `src/DefaultMapping.g.cs`).

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks (game events) | bus | intensity | fill/position | decay ms |
|---|---|---|---|---|---|
| `DeisimFallDamage` | `Human.TakeFallDamage` | CRITICAL_IMPACT | `0.45` | `front` | 180 |
| `DeisimHumanDie` | `Human.Die()` | PLAYER_VITALS | `0.45` | `both` | 300 |
| `DeisimLeaderDie` | `Realms.RealmManager.OnLeaderDie` | PLAYER_VITALS | `0.60` | `both` | 400 |
| `DeisimExplosion` | `Human.Explode` | ENVIRONMENT | `0.65` | `both` | 400 |
| `DeisimBigExplosion` | `Exploder.Explode` | ENVIRONMENT | `0.75` | `both` | 450 |
| `DeisimHeal` | `Human.Heal` | PLAYER_VITALS | `0.25` | `both` | 220 |
| `DeisimBurn` | `Human.Burn` | ENVIRONMENT | `0.35` | `front` | 200 |
| `DeisimHammerGround` | `HumanAnimationEvenReceiver.HammerHitGround` | ENVIRONMENT | `0.35` | `front` | 150 |

## Mapping

`mapping.json` is the source of truth; table in `docs/MAPPING.md`, tuning state and open items in
`docs/TUNING.md`. Check offline:

    python -m lhmodengine validate mapping.json
    python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run

## Build

    export EVENTFORGE_GAME_DIR="<game install dir>"
    ./scripts/build_release.sh 0.1.0-beta        # builds src/ (LhNative) -> dist/DeisimEventTap-0.1.0-beta.zip

`src/` is the generated plugin project (Plugin.cs, Defs.g.cs, Patches.g.cs, Runtime/); the mapping is
embedded with `python -m eventforge gen ... --default-mapping mapping.json`.

## Status

`0.1.0-beta`: built and installed offline, **playtest pending** (first in-game run = capture + tune).
`dev/` holds the extracted event list (`events.json`) and the extraction report.
