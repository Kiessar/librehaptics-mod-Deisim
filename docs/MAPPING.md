# Deisim EventTap — mapping (0.1.0-beta)

`mapping.json` (LHFX v1.1, 8 rules -> 8 effect tags) for **Deisim** (`pc-Deisim`, Steam appid 525680).

First-pass original design: each rule fires one LHFX effect on one hook (`on`, plus optional `when` condition and `cooldown_ms`/`mutex`). Edit in the LH Mapper / LH Editor; verify offline with `python -m lhmodengine validate mapping.json` and `python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run`.

## Rules

| # | event (`on`) | when | effect tag | effect name | bus | intensity | zone/fill | decay ms | cooldown ms | mutex |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `Human.TakeFallDamage` | — | `DeisimFallDamage` | Human fall damage | CRITICAL_IMPACT | `0.45` | Torso/`front` | 180 | 300 | — |
| 2 | `Human.Die()` | — | `DeisimHumanDie` | Human dies | PLAYER_VITALS | `0.45` | Torso/`both` | 300 | 250 | — |
| 3 | `Realms.RealmManager.OnLeaderDie` | — | `DeisimLeaderDie` | Realm leader dies | PLAYER_VITALS | `0.60` | Torso/`both` | 400 | 500 | — |
| 4 | `Human.Explode` | — | `DeisimExplosion` | Human explodes | ENVIRONMENT | `0.65` | Torso/`both` | 400 | 300 | — |
| 5 | `Exploder.Explode` | — | `DeisimBigExplosion` | Big explosion | ENVIRONMENT | `0.75` | Torso/`both` | 450 | 300 | — |
| 6 | `Human.Heal` | — | `DeisimHeal` | Human healed | PLAYER_VITALS | `0.25` | Torso/`both` | 220 | 300 | — |
| 7 | `Human.Burn` | — | `DeisimBurn` | Human burns | ENVIRONMENT | `0.35` | Torso/`front` | 200 | 250 | — |
| 8 | `HumanAnimationEvenReceiver.HammerHitGround` | — | `DeisimHammerGround` | Hammer strikes ground | ENVIRONMENT | `0.35` | Torso/`front` | 150 | 150 | — |

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks | bus | tags |
|---|---|---|---|
| `DeisimFallDamage` | `Human.TakeFallDamage` | CRITICAL_IMPACT | impact |
| `DeisimHumanDie` | `Human.Die()` | PLAYER_VITALS | death |
| `DeisimLeaderDie` | `Realms.RealmManager.OnLeaderDie` | PLAYER_VITALS | death |
| `DeisimExplosion` | `Human.Explode` | ENVIRONMENT | impact, explosion |
| `DeisimBigExplosion` | `Exploder.Explode` | ENVIRONMENT | impact, explosion |
| `DeisimHeal` | `Human.Heal` | PLAYER_VITALS | heal |
| `DeisimBurn` | `Human.Burn` | ENVIRONMENT | fire |
| `DeisimHammerGround` | `HumanAnimationEvenReceiver.HammerHitGround` | ENVIRONMENT | impact, tool |
