# EventForge extraction report - deisim

source: dump/deisim\dump.cs
generated: 2026-12-19T09:43:35 by eventforge 0.1.0

types: 562   methods: 3287   candidates: 405   kept: 405

## Categories

| category | events | best |
|---|---|---|
| impact | 95 | Dispel.OnTriggerEnter (0.99) |
| ui | 75 | TextFader.PauseFadeForMenu (0.90) |
| combat | 66 | Mock.HumanMock.MeleeAttack (0.90) |
| progression | 50 | GameController.UnlockLevelAchievement (0.97) |
| signal | 28 | AnimationStateHelper.OnDisableEvent (0.45) |
| death | 26 | Realms.RealmManager.OnHeirDie (0.88) |
| movement | 19 | HumanSoundManager.PlayFootstep (0.83) |
| status | 18 | Disasters.Alien.AlienCapsule.Electrocute (0.72) |
| item | 16 | GameController.CheckAndConsumeEnergy (0.77) |
| damage | 12 | Vehicles.AbstractVehicle.ReceiveDamage(float) (0.95) |

## Player candidates

- **Human** (Assembly-CSharp.dll) score 0.65: hp fields ['Hp'], damage methods ['TakeFallDamage']
- **Creatures.Creature** (Assembly-CSharp.dll) score 0.55: hp fields ['Hp'], damage methods ['TakeFallDamage', 'DealDamage']

## Top 60 events overall

| score | id | category | signature |
|---|---|---|---|
| 0.99 | `Dispel.OnTriggerEnter` | impact | `public void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.99 | `Spatial.AlienCapsuleShuttle.OnCollisionEnter` | impact | `public void OnCollisionEnter(UnityEngine.Collision other)` |
| 0.99 | `Spell.OnCollisionEnter` | impact | `public void OnCollisionEnter(UnityEngine.Collision other)` |
| 0.97 | `GameController.UnlockLevelAchievement` | progression | `public void UnlockLevelAchievement(Deisim.Enums.TechLevel currentLevel)` |
| 0.95 | `Vehicles.AbstractVehicle.ReceiveDamage(float)` | damage | `public bool ReceiveDamage(float damage)` |
| 0.95 | `Vehicles.AbstractVehicle.ReceiveDamage(float,ResourceType, int>,Vector3)` | damage | `public bool ReceiveDamage(float damage, out System.Collections.Generic.Dictionary<Deisim.Enums.ResourceType, int> loot, UnityEngine.Vector3 attackPosition)` |
| 0.94 | `Army.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Army.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Cleaner.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Cleaner.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Cleaner.OnTriggerStay` | impact | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `CreatureMouth.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Creatures.CreatureArmy.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Creatures.CreatureArmy.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Disasters.Meteor.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision other)` |
| 0.94 | `Disasters.Meteor.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Disease.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `EmptyTerrain.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Exploder.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `FirePit.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `HeldObject.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision other)` |
| 0.94 | `Human.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `Human.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Human.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Lava.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `MaelstromBehavior.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `MaelstromBehavior.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `MaelstromBehavior.OnTriggerStay` | impact | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `MyronVR.Interactions.Interactor.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `MyronVR.Interactions.Interactor.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `PlayerAwareManager.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `PlayerAwareManager.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Spatial.Moon.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Tornado.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Tornado.OnTriggerStay` | impact | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `Vehicles.AbstractVehicle.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Vehicles.AbstractVehicle.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `VolcanoSacrificeHole.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `VolcanoSacrificeHole.OnTriggerStay` | impact | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.92 | `Creatures.Creature.DealDamage` | damage | `private System.Collections.IEnumerator DealDamage(float delay, int damage, Deisim.Enums.DamageType type)` |
| 0.91 | `ExplosionBlast.ExplosionBlastEffect` | impact | `private System.Collections.IEnumerator ExplosionBlastEffect()` |
| 0.90 | `Mock.HumanMock.MeleeAttack` | combat | `public void MeleeAttack()` |
| 0.90 | `TextFader.PauseFadeForMenu` | ui | `public void PauseFadeForMenu()` |
| 0.90 | `Human.TakeFallDamage` | damage | `private void TakeFallDamage(float impactMagnitude)` |
| 0.89 | `Creatures.Creature.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.89 | `Creatures.Creature.OnCollisionStay` | impact | `private void OnCollisionStay(UnityEngine.Collision collision)` |
| 0.89 | `Creatures.Creature.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.89 | `Creatures.Creature.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.88 | `Realms.RealmManager.OnHeirDie` | death | `public void OnHeirDie(Human heir)` |
| 0.88 | `Realms.RealmManager.OnLeaderDie` | death | `public void OnLeaderDie(Human leader)` |
| 0.87 | `Town.ImpactFaith` | impact | `public void ImpactFaith(float value, bool atheism)` |
| 0.85 | `GameController.UnlockAchievement` | progression | `public void UnlockAchievement(Deisim.Enums.Achievement achievement)` |
| 0.85 | `Platforms.PlatformController.ReallyUnlockAchievement(Achievement)` | progression | `public void ReallyUnlockAchievement(Deisim.Enums.Achievement achievement)` |
| 0.85 | `Creatures.Creature.TakeFallDamage` | damage | `private void TakeFallDamage(float impactMagnitude)` |
| 0.83 | `HumanSoundManager.PlayFootstep` | movement | `public void PlayFootstep()` |
| 0.83 | `Mock.HumanMockSoundManager.PlayFootstep` | movement | `public void PlayFootstep()` |
| 0.83 | `TextDisplay.NotifyNuclearMissileImpact` | impact | `public void NotifyNuclearMissileImpact()` |
| 0.83 | `UFO.OnExplode` | impact | `public void OnExplode(UnityEngine.Collision cause)` |
| 0.82 | `NewMainUIController.BtnSettingsStickTeleport` | movement | `public void BtnSettingsStickTeleport(bool value)` |
| 0.80 | `Exploder.Explode` | impact | `public void Explode(bool impactKarma)` |

## combat (66)

| score | id | signature |
|---|---|---|
| 0.90 | `Mock.HumanMock.MeleeAttack` | `public void MeleeAttack()` |
| 0.78 | `ShootEventReceiver.OnShoot` | `public void OnShoot()` |
| 0.73 | `Creatures.Creature.PlayAttackVFX` | `public void PlayAttackVFX()` |
| 0.70 | `Human.Attack(IFighter)` | `public void Attack(Deisim.IFighter newOpponent)` |
| 0.70 | `Human.Shoot` | `public void Shoot()` |
| 0.70 | `HumanAnimationEvenReceiver.Shoot` | `public void Shoot()` |
| 0.70 | `Mock.AirshipMock.PreShoot` | `public void PreShoot()` |
| 0.70 | `Mock.AirshipMock.Reload` | `public void Reload()` |
| 0.70 | `Mock.AirshipMock.Shoot` | `public void Shoot(int canonIndex, bool leftCanons)` |
| 0.70 | `Mock.AirshipMockAnimationEventReceiver.PreShoot` | `public void PreShoot()` |
| 0.70 | `Mock.AirshipMockAnimationEventReceiver.Reload` | `public void Reload()` |
| 0.70 | `Mock.AirshipMockAnimationEventReceiver.Shoot` | `public void Shoot(int canonIndex)` |
| 0.70 | `Mock.HumanMock.Shoot` | `public void Shoot()` |
| 0.70 | `Mock.HumanMockAnimationEventReceiver.Shoot` | `public void Shoot()` |
| 0.70 | `Mock.ShipMock.PreShoot` | `public void PreShoot()` |
| 0.70 | `Mock.ShipMock.Reload` | `public void Reload()` |
| 0.70 | `Mock.ShipMock.Shoot` | `public void Shoot(int canonIndex, bool leftCanons)` |
| 0.70 | `Mock.ShipMockAnimationEventReceiver.PreShoot` | `public void PreShoot()` |
| 0.70 | `Mock.ShipMockAnimationEventReceiver.Reload` | `public void Reload()` |
| 0.70 | `Mock.ShipMockAnimationEventReceiver.ShootLeft` | `public void ShootLeft(int canonIndex)` |
| 0.70 | `Mock.ShipMockAnimationEventReceiver.ShootRight` | `public void ShootRight(int canonIndex)` |
| 0.70 | `Mock.TankMock.PreShoot` | `public void PreShoot()` |
| 0.70 | `Mock.TankMock.Reload` | `public void Reload()` |
| 0.70 | `Mock.TankMock.Shoot` | `public void Shoot(int canonIndex, bool leftCanons)` |
| 0.70 | `Mock.TankMockAnimationEventReceiver.PreShoot` | `public void PreShoot()` |
| 0.70 | `Mock.TankMockAnimationEventReceiver.Reload` | `public void Reload()` |
| 0.70 | `Mock.TankMockAnimationEventReceiver.Shoot` | `public void Shoot(int canonIndex)` |
| 0.70 | `Naval.VehicleAnimationEventReceiver.PreShoot` | `public void PreShoot()` |
| 0.70 | `Naval.VehicleAnimationEventReceiver.Reload` | `public void Reload()` |
| 0.70 | `Naval.VehicleAnimationEventReceiver.Shoot` | `public void Shoot(int canonIndex)` |
| 0.70 | `Naval.VehicleAnimationEventReceiver.ShootLeft` | `public void ShootLeft(int canonIndex)` |
| 0.70 | `Naval.VehicleAnimationEventReceiver.ShootRight` | `public void ShootRight(int canonIndex)` |
| 0.70 | `Realms.ArmyManager.AttackCity` | `public void AttackCity(Realms.Realm realm, Town target)` |
| 0.70 | `Realms.MilitaryObjective.Attack(Army)` | `public void Attack(Army attackingArmy)` |
| 0.70 | `Realms.MilitaryObjective.Attack(CreatureArmy)` | `public void Attack(Creatures.CreatureArmy attackingArmy)` |
| 0.70 | `Vehicles.AbstractVehicle.PreShoot` | `public void PreShoot()` |
| 0.70 | `Vehicles.AbstractVehicle.Reload` | `public void Reload()` |
| 0.70 | `Vehicles.AbstractVehicle.Shoot(int,bool)` | `public void Shoot(int canonIndex, bool leftCanons)` |
| 0.65 | `Mock.HumanMock.DelayedSpawnRangedAttackVfx` | `public System.Collections.IEnumerator DelayedSpawnRangedAttackVfx()` |
| 0.64 | `Creatures.CreatureAnimationEventReceiver.AttackVFX` | `private void AttackVFX()` |
| 0.64 | `Human.Attack()` | `private void Attack()` |
| 0.64 | `Realms.ArmyManager.CheckAttack` | `private void CheckAttack()` |
| 0.64 | `Vehicles.AbstractVehicle.Shoot()` | `protected void Shoot()` |
| 0.62 | `Mock.AirshipMock.FireCanons` | `public void FireCanons()` |
| 0.62 | `Mock.ShipMock.FireLeft` | `public void FireLeft()` |
| 0.62 | `Mock.ShipMock.FireRight` | `public void FireRight()` |
| 0.62 | `Mock.TankMock.FireCanons` | `public void FireCanons()` |
| 0.62 | `PirateShipAnimationController.FireCanon` | `public void FireCanon()` |
| 0.60 | `Human.Aim` | `public void Aim()` |
| 0.60 | `HumanAnimationEvenReceiver.Aim` | `public void Aim()` |
| 0.60 | `Mock.HumanMock.Aim` | `public void Aim()` |
| 0.60 | `Mock.HumanMockAnimationEventReceiver.Aim` | `public void Aim()` |
| 0.59 | `Creatures.Creature.Attack()` | `private void Attack()` |
| 0.59 | `Creatures.Creature.Attack(IFighter)` | `private void Attack(Deisim.IFighter newOpponent)` |
| 0.59 | `Human.DelayedShoot` | `private System.Collections.IEnumerator DelayedShoot(float delay)` |
| 0.59 | `NameManager.ReloadKingdomNames` | `private void ReloadKingdomNames()` |
| 0.59 | `Realms.ArmyManager.AttackByClosestCityCoroutine` | `private System.Collections.IEnumerator AttackByClosestCityCoroutine(Town target, System.Collections.Generic.HashSet<Town> cities)` |
| 0.59 | `Realms.ArmyManager.AttackClosestTargetCoroutine` | `private System.Collections.IEnumerator AttackClosestTargetCoroutine(Town attacker, System.Collections.Generic.HashSet<Town> targets, bool waitBetweenCreations)` |
| 0.59 | `Realms.ArmyManager.CheckAttackCoroutine` | `private System.Collections.IEnumerator CheckAttackCoroutine()` |
| 0.57 | `HumanModelManager.FireRandomizedAnimation` | `public bool FireRandomizedAnimation(MyronUtils.RandomizedAnimation randomizedAnimation)` |
| ... | 6 more | |

## damage (12)

| score | id | signature |
|---|---|---|
| 0.95 | `Vehicles.AbstractVehicle.ReceiveDamage(float)` | `public bool ReceiveDamage(float damage)` |
| 0.95 | `Vehicles.AbstractVehicle.ReceiveDamage(float,ResourceType, int>,Vector3)` | `public bool ReceiveDamage(float damage, out System.Collections.Generic.Dictionary<Deisim.Enums.ResourceType, int> loot, UnityEngine.Vector3 attackPosition)` |
| 0.92 | `Creatures.Creature.DealDamage` | `private System.Collections.IEnumerator DealDamage(float delay, int damage, Deisim.Enums.DamageType type)` |
| 0.90 | `Human.TakeFallDamage` | `private void TakeFallDamage(float impactMagnitude)` |
| 0.85 | `Creatures.Creature.TakeFallDamage` | `private void TakeFallDamage(float impactMagnitude)` |
| 0.75 | `DamagePositionManager.FindDamagePosition` | `public UnityEngine.GameObject FindDamagePosition(UnityEngine.Vector3 attackPosition)` |
| 0.75 | `Human.Hurt` | `public void Hurt(Deisim.Enums.DamageType damageType)` |
| 0.66 | `HumanAnimationEvenReceiver.HammerHitGround` | `public void HammerHitGround()` |
| 0.66 | `Mock.HumanMockAnimationEventReceiver.HammerHitGround` | `public void HammerHitGround()` |
| 0.66 | `MotherShip.TakeOff` | `public void TakeOff()` |
| 0.56 | `Creatures.CreatureAnimationEventReceiver.Strike` | `private void Strike()` |
| 0.56 | `Creatures.CreatureAnimationEventReceiver.StrikeVoice` | `private void StrikeVoice()` |

## death (26)

| score | id | signature |
|---|---|---|
| 0.88 | `Realms.RealmManager.OnHeirDie` | `public void OnHeirDie(Human heir)` |
| 0.88 | `Realms.RealmManager.OnLeaderDie` | `public void OnLeaderDie(Human leader)` |
| 0.80 | `Human.Die(DeathCause)` | `public void Die(Deisim.Enums.DeathCause cause)` |
| 0.80 | `HumanModelManager.Die` | `public void Die()` |
| 0.80 | `Mock.TankMockAnimationEventReceiver.DeathVFX` | `public void DeathVFX()` |
| 0.75 | `Creatures.Creature.Die(DeathCause)` | `public void Die(Deisim.Enums.DeathCause cause)` |
| 0.75 | `Disasters.Alien.AlienCapsule.Kill` | `public void Kill()` |
| 0.75 | `Resource.Kill` | `public void Kill()` |
| 0.74 | `Creatures.CreatureAnimationEventReceiver.Death` | `private void Death()` |
| 0.74 | `Creatures.CreatureAnimationEventReceiver.DeathVoice` | `private void DeathVoice()` |
| 0.74 | `Human.Die()` | `private void Die()` |
| 0.70 | `Creatures.Creature.Kill` | `public void Kill()` |
| 0.70 | `Human.IsDeadGrabbedOrThrown` | `public bool IsDeadGrabbedOrThrown()` |
| 0.70 | `Vehicles.AbstractVehicle.IsDeadGrabbedOrThrown` | `public bool IsDeadGrabbedOrThrown()` |
| 0.69 | `Creatures.Creature.Die()` | `private void Die()` |
| 0.65 | `Creatures.Creature.IsDeadGrabbedOrThrown` | `public bool IsDeadGrabbedOrThrown()` |
| 0.64 | `Creatures.Creature.SwitchToLoFiAfterDeathAnimation` | `private System.Collections.IEnumerator SwitchToLoFiAfterDeathAnimation()` |
| 0.62 | `Addon.CleanAndDestroy` | `public void CleanAndDestroy(float delay)` |
| 0.62 | `Realms.RealmManager.DestroyRealm` | `public void DestroyRealm(Realms.Realm realm)` |
| 0.57 | `Realms.Realm.ChangeCapitalOrDestroy` | `public void ChangeCapitalOrDestroy()` |
| 0.56 | `Town.CleanAndDestroy` | `private void CleanAndDestroy(float delay)` |
| 0.52 | `Bhaptics.SDK2.BhapticsLibrary.Destroy` | `public static void Destroy()` |
| 0.51 | `Audio.AudioManager.DestroyAudioSource` | `private static void DestroyAudioSource(UnityEngine.Object gameObject, Audio.AudioClipDescriptor clipDescriptor)` |
| 0.51 | `Creatures.CreatureManager.DestroyCarcass` | `private static void DestroyCarcass(Creatures.Creature carcass)` |
| 0.51 | `Spatial.SpaceShuttle.DestroyAndSync` | `private void DestroyAndSync()` |
| 0.46 | `Creatures.Creature.InterruptLastVoiceAndDestroyAfterDelay` | `private System.Collections.IEnumerator InterruptLastVoiceAndDestroyAfterDelay(float delay)` |

## impact (95)

| score | id | signature |
|---|---|---|
| 0.99 | `Dispel.OnTriggerEnter` | `public void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.99 | `Spatial.AlienCapsuleShuttle.OnCollisionEnter` | `public void OnCollisionEnter(UnityEngine.Collision other)` |
| 0.99 | `Spell.OnCollisionEnter` | `public void OnCollisionEnter(UnityEngine.Collision other)` |
| 0.94 | `Army.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Army.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Cleaner.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Cleaner.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Cleaner.OnTriggerStay` | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `CreatureMouth.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Creatures.CreatureArmy.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Creatures.CreatureArmy.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Disasters.Meteor.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision other)` |
| 0.94 | `Disasters.Meteor.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Disease.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `EmptyTerrain.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Exploder.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `FirePit.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `HeldObject.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision other)` |
| 0.94 | `Human.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `Human.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Human.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Lava.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `MaelstromBehavior.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `MaelstromBehavior.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `MaelstromBehavior.OnTriggerStay` | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `MyronVR.Interactions.Interactor.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `MyronVR.Interactions.Interactor.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `PlayerAwareManager.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `PlayerAwareManager.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Spatial.Moon.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Tornado.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Tornado.OnTriggerStay` | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `Vehicles.AbstractVehicle.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Vehicles.AbstractVehicle.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `VolcanoSacrificeHole.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `VolcanoSacrificeHole.OnTriggerStay` | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.91 | `ExplosionBlast.ExplosionBlastEffect` | `private System.Collections.IEnumerator ExplosionBlastEffect()` |
| 0.89 | `Creatures.Creature.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.89 | `Creatures.Creature.OnCollisionStay` | `private void OnCollisionStay(UnityEngine.Collision collision)` |
| 0.89 | `Creatures.Creature.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.89 | `Creatures.Creature.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.87 | `Town.ImpactFaith` | `public void ImpactFaith(float value, bool atheism)` |
| 0.83 | `TextDisplay.NotifyNuclearMissileImpact` | `public void NotifyNuclearMissileImpact()` |
| 0.83 | `UFO.OnExplode` | `public void OnExplode(UnityEngine.Collision cause)` |
| 0.80 | `Exploder.Explode` | `public void Explode(bool impactKarma)` |
| 0.80 | `Human.Explode` | `public void Explode()` |
| 0.77 | `NuclearMissile.OnImpact` | `private void OnImpact()` |
| 0.75 | `Creatures.Creature.Explode` | `public void Explode()` |
| 0.75 | `Town.ImpactHappiness` | `public void ImpactHappiness(float modification)` |
| 0.75 | `MyronVR.Vendors.OculusSdk.TriggerHapticPulse` | `public override void TriggerHapticPulse(MyronVR.Enums.ControllerEnum controllerEnum, float strength, float duration, float pulseInterval)` |
| 0.75 | `MyronVR.Vendors.OpenXrSdk.TriggerHapticPulse` | `public override void TriggerHapticPulse(MyronVR.Enums.ControllerEnum controllerEnum, float strength, float duration, float pulseInterval)` |
| 0.75 | `MyronVR.Vendors.PicoVrSdk.TriggerHapticPulse` | `public override void TriggerHapticPulse(MyronVR.Enums.ControllerEnum controllerEnum, float strength, float duration, float pulseInterval)` |
| 0.75 | `MyronVR.Vendors.SteamVRSdk.TriggerHapticPulse` | `public override void TriggerHapticPulse(MyronVR.Enums.ControllerEnum controllerEnum, float strength, float duration, float pulseInterval)` |
| 0.74 | `Creatures.CreatureAnimationEventReceiver.Explode` | `private void Explode()` |
| 0.74 | `Disasters.Alien.AlienCapsule.PreExplosion` | `private void PreExplosion()` |
| 0.74 | `Disasters.Alien.AlienCapsule.SmallExplosion` | `private void SmallExplosion()` |
| 0.74 | `MaelstromBehavior.CheckForExplode` | `private void CheckForExplode(UnityEngine.Collider other)` |
| 0.72 | `NewMainUIController.BtnSettingsGrabObjTrigger` | `public void BtnSettingsGrabObjTrigger(bool value)` |
| 0.70 | `HumanAnimationEvenReceiver.Land` | `public void Land()` |
| 0.70 | `MapManager.ClaimLand` | `public void ClaimLand(Deisim.Map.Position position, int id)` |
| ... | 35 more | |

## item (16)

| score | id | signature |
|---|---|---|
| 0.77 | `GameController.CheckAndConsumeEnergy` | `public bool CheckAndConsumeEnergy(float amount, bool isTerrain)` |
| 0.75 | `Human.Heal` | `public void Heal(bool crowd)` |
| 0.73 | `GameController.NotifyCityUpgrade` | `public void NotifyCityUpgrade(string cityName, UnityEngine.Color32 cityNameColor, Deisim.Enums.TechLevel techLevel)` |
| 0.73 | `TextDisplay.NotifyCityUpgrade` | `public void NotifyCityUpgrade(string cityName, UnityEngine.Color32 cityNameColor, Deisim.Enums.TechLevel techLevel)` |
| 0.70 | `Creatures.Creature.Heal` | `public void Heal(bool crowd)` |
| 0.69 | `GameController.CollectBelief` | `private void CollectBelief()` |
| 0.64 | `HumanModelManager.Equip` | `private void Equip(Humans.Equipments.EquipmentItem equipmentItem)` |
| 0.64 | `HumanModelManager.EquipInHand` | `private void EquipInHand(UnityEngine.GameObject prefab, bool rightHand)` |
| 0.64 | `Mock.HumanMockModelManager.Equip` | `private void Equip(Humans.Equipments.EquipmentItem equipmentItem)` |
| 0.64 | `Mock.HumanMockModelManager.EquipInHand` | `private void EquipInHand(UnityEngine.GameObject prefab, bool rightHand)` |
| 0.64 | `Resource.Consume` | `private void Consume()` |
| 0.60 | `Creatures.CreatureManager.DropAnimal` | `public bool DropAnimal(Creatures.AnimalSpawnPoint spawnPoint, UnityEngine.Vector3 dropPosition)` |
| 0.60 | `Spatial.SpaceConstructionSite.Upgrade` | `public bool Upgrade()` |
| 0.59 | `Human.DropResource` | `private void DropResource()` |
| 0.59 | `Town.UpgradeAddons` | `private void UpgradeAddons()` |
| 0.55 | `Creatures.CreatureDescriptor.HasResourceDrop` | `public bool HasResourceDrop(Deisim.Enums.ResourceType resourceType)` |

## movement (19)

| score | id | signature |
|---|---|---|
| 0.83 | `HumanSoundManager.PlayFootstep` | `public void PlayFootstep()` |
| 0.83 | `Mock.HumanMockSoundManager.PlayFootstep` | `public void PlayFootstep()` |
| 0.82 | `NewMainUIController.BtnSettingsStickTeleport` | `public void BtnSettingsStickTeleport(bool value)` |
| 0.78 | `MyronVR.ActionManager.DoTeleport` | `public void DoTeleport(MyronVR.Enums.ControllerEnum controllerEnum)` |
| 0.73 | `HumanSoundManager.PlaySwimLeft` | `public void PlaySwimLeft()` |
| 0.73 | `HumanSoundManager.PlaySwimRight` | `public void PlaySwimRight()` |
| 0.70 | `GameController.TeleportRequested` | `public void TeleportRequested()` |
| 0.70 | `MyronVR.ActionManager.StartTeleport` | `public void StartTeleport(MyronVR.Enums.ControllerEnum controllerEnum)` |
| 0.70 | `MyronVR.Locomotion.LocomotionManager.Teleport(Transform)` | `public void Teleport(UnityEngine.Transform destination)` |
| 0.70 | `MyronVR.Locomotion.LocomotionManager.Teleport(Vector3)` | `public void Teleport(UnityEngine.Vector3 destinationPosition)` |
| 0.69 | `Creatures.CreatureAnimationEventReceiver.Footstep` | `private void Footstep()` |
| 0.69 | `Creatures.CreatureAnimationEventReceiver.FootstepSecondary` | `private void FootstepSecondary()` |
| 0.65 | `ControllerActionReceiver.SelectTeleportDestination` | `public UnityEngine.Transform SelectTeleportDestination()` |
| 0.65 | `ControllerActionReceiver.StartTeleport` | `public bool StartTeleport()` |
| 0.65 | `HumanAnimationEvenReceiver.SwimLeft` | `public void SwimLeft()` |
| 0.65 | `HumanAnimationEvenReceiver.SwimRight` | `public void SwimRight()` |
| 0.62 | `HumanAnimationEvenReceiver.FootStep` | `public void FootStep()` |
| 0.62 | `Mock.HumanMockAnimationEventReceiver.FootStep` | `public void FootStep()` |
| 0.56 | `Creatures.CreatureAnimationEventReceiver.FootStep` | `private void FootStep()` |

## progression (50)

| score | id | signature |
|---|---|---|
| 0.97 | `GameController.UnlockLevelAchievement` | `public void UnlockLevelAchievement(Deisim.Enums.TechLevel currentLevel)` |
| 0.85 | `GameController.UnlockAchievement` | `public void UnlockAchievement(Deisim.Enums.Achievement achievement)` |
| 0.85 | `Platforms.PlatformController.ReallyUnlockAchievement(Achievement)` | `public void ReallyUnlockAchievement(Deisim.Enums.Achievement achievement)` |
| 0.79 | `Platforms.PlatformController.ReallyUnlockAchievement(string)` | `protected virtual void ReallyUnlockAchievement(string achievementKey)` |
| 0.78 | `Army.OnObjectiveCaptured` | `public void OnObjectiveCaptured()` |
| 0.78 | `Creatures.CreatureArmy.OnObjectiveCaptured` | `public void OnObjectiveCaptured()` |
| 0.78 | `TextDisplay.NotifyAlienWave` | `public void NotifyAlienWave(Town city)` |
| 0.75 | `Creatures.CreatureManager.CancelPendingRespawn` | `public void CancelPendingRespawn(Deisim.Map.Position anchor)` |
| 0.74 | `Platforms.SteamPlatformController.ReallyUnlockAchievement` | `protected override void ReallyUnlockAchievement(string achievementKey)` |
| 0.72 | `AlienTower.NotifyAlienWaveSent` | `private void NotifyAlienWaveSent(Town targetTown)` |
| 0.70 | `AlienTower.SendAlienWave` | `public void SendAlienWave()` |
| 0.70 | `Human.CaptureObjective` | `public void CaptureObjective(Realms.MilitaryObjective objective)` |
| 0.69 | `Creatures.CreatureManager.ProcessRespawnQueue` | `private void ProcessRespawnQueue(float currentFrameTime)` |
| 0.65 | `Creatures.CreatureManager.RegisterAnimalSpawnPoint` | `public void RegisterAnimalSpawnPoint(Creatures.AnimalSpawnPoint spawnPoint)` |
| 0.65 | `Creatures.CreatureManager.SpawnAnimalCreature` | `public void SpawnAnimalCreature(Deisim.Map.Position anchor, Deisim.Enums.AnimalType animalType)` |
| 0.65 | `Creatures.CreatureManager.UnregisterAnimalSpawnPoint` | `public void UnregisterAnimalSpawnPoint(Creatures.AnimalSpawnPoint spawnPoint)` |
| 0.65 | `GameController.UnlockMilestone` | `public void UnlockMilestone(Deisim.Enums.GameMilestone condition, bool save)` |
| 0.65 | `Naval.TradeHub.ResetSpawnTimer` | `public void ResetSpawnTimer()` |
| 0.64 | `Army.ChangeObjective` | `private void ChangeObjective(Realms.MilitaryObjective newObjective)` |
| 0.64 | `Creatures.CreatureArmy.ChangeObjective` | `private void ChangeObjective(Realms.MilitaryObjective newObjective)` |
| 0.62 | `GameController.RefreshMaxTechLevel` | `public void RefreshMaxTechLevel(Deisim.Enums.TechLevel techLevel)` |
| 0.62 | `GameController.SwitchQualityLevel` | `public void SwitchQualityLevel()` |
| 0.62 | `Town.ForceLevelUp` | `public void ForceLevelUp()` |
| 0.62 | `Town.SeedStockForLevel` | `public void SeedStockForLevel()` |
| 0.60 | `Realms.CastleMilitaryObjective.IsFinalObjective` | `public override bool IsFinalObjective(out Realms.MilitaryObjective nextObjective)` |
| 0.60 | `Realms.CityMilitaryObjective.IsFinalObjective` | `public override bool IsFinalObjective(out Realms.MilitaryObjective nextObjective)` |
| 0.59 | `CFX_InspectorHelp.Unlock` | `private void Unlock()` |
| 0.59 | `Creatures.CreatureArmy.Spawn` | `private void Spawn()` |
| 0.56 | `Town.CheckLevelUp` | `private void CheckLevelUp()` |
| 0.56 | `Town.DisplayCurrentLevelAssets` | `private void DisplayCurrentLevelAssets()` |
| 0.56 | `Town.LevelUp` | `private void LevelUp()` |
| 0.55 | `Spatial.SpaceConstructionSite.RefreshStage` | `public bool RefreshStage()` |
| 0.54 | `Creatures.CreatureSpawner.SpawnCreatures` | `private System.Collections.IEnumerator SpawnCreatures(int count)` |
| 0.54 | `Creatures.CreatureSpawner.SpawnLoop` | `private System.Collections.IEnumerator SpawnLoop()` |
| 0.54 | `InteractableSpell.Unlock` | `private void Unlock()` |
| 0.54 | `Naval.TradeHub.SpawnSecondaryVehicle` | `private bool SpawnSecondaryVehicle(out Vehicles.AbstractVehicle vehicle)` |
| 0.54 | `Naval.TradeHub.SpawnVehicle` | `private bool SpawnVehicle(out Vehicles.AbstractVehicle vehicle)` |
| 0.54 | `Spatial.CrashedSpaceCruiser.SpawnHumans` | `private System.Collections.IEnumerator SpawnHumans(int count)` |
| 0.54 | `Spatial.CrashedSpaceCruiser.SpawnLoop` | `private System.Collections.IEnumerator SpawnLoop()` |
| 0.52 | `Deisim.Map.Map.IsTerrainBuiltAndOverTechLevel` | `public bool IsTerrainBuiltAndOverTechLevel(Deisim.Map.Position position, Deisim.Enums.TechLevel techLevel)` |
| 0.49 | `Aerial.AirShip.IsDockingComplete` | `protected override bool IsDockingComplete()` |
| 0.49 | `Aerial.MilitaryAirShip.IsDockingComplete` | `protected override bool IsDockingComplete()` |
| 0.49 | `Aerial.PirateAirShip.IsDockingComplete` | `protected override bool IsDockingComplete()` |
| 0.49 | `Creatures.CreatureManager.CanSpawnAt` | `private static bool CanSpawnAt(Deisim.Map.Map map, Deisim.Map.Position anchor, Creatures.CreatureDescriptor descriptor)` |
| 0.49 | `MilitaryShip.IsDockingComplete` | `protected override bool IsDockingComplete()` |
| 0.49 | `Miracles.MiracleDescriptor.AreUnlockConditionsMet` | `private bool AreUnlockConditionsMet()` |
| 0.49 | `Naval.Ship.IsDockingComplete` | `protected override bool IsDockingComplete()` |
| 0.49 | `PirateShip.IsDockingComplete` | `protected override bool IsDockingComplete()` |
| 0.49 | `Spatial.SpaceShuttle.IsDockingComplete` | `protected override bool IsDockingComplete()` |
| 0.49 | `Tank.IsDockingComplete` | `protected override bool IsDockingComplete()` |

## signal (28)

| score | id | signature |
|---|---|---|
| 0.45 | `AnimationStateHelper.OnDisableEvent` | (UnityEvent field) |
| 0.45 | `AnimationStateHelper.OnEnableEvent` | (UnityEvent field) |
| 0.45 | `ConfirmWindow.OnCloseSelf` | (UnityEvent field) |
| 0.45 | `ConfirmWindow.OnOpenSelf` | (UnityEvent field) |
| 0.45 | `InputWindow.OnCloseSelf` | (UnityEvent field) |
| 0.45 | `InputWindow.OnOpenSelf` | (UnityEvent field) |
| 0.45 | `MyronVR.Interactions.InteractableObject.OnGrab` | (UnityEvent field) |
| 0.45 | `MyronVR.Interactions.InteractableObject.OnSqueeze` | (UnityEvent field) |
| 0.45 | `MyronVR.Interactions.InteractableObject.OnThrow` | (UnityEvent field) |
| 0.45 | `MyronVR.Interactions.InteractableObject.OnTouch` | (UnityEvent field) |
| 0.45 | `MyronVR.Interactions.InteractableObject.OnUntouch` | (UnityEvent field) |
| 0.45 | `MyronVR.Interactions.InteractableObject.OnUse` | (UnityEvent field) |
| 0.45 | `NewMainUIController.OnClose` | (UnityEvent field) |
| 0.45 | `NewMainUIController.OnOpen` | (UnityEvent field) |
| 0.45 | `NewMainUIController.OnStateHome` | (UnityEvent field) |
| 0.45 | `NewMainUIController.OnStateLoad` | (UnityEvent field) |
| 0.45 | `NewMainUIController.OnStateMultiplayer` | (UnityEvent field) |
| 0.45 | `NewMainUIController.OnStateSave` | (UnityEvent field) |
| 0.45 | `NewMainUIController.OnStateSettings` | (UnityEvent field) |
| 0.45 | `OnBoolEvent.OnFalse` | (UnityEvent field) |
| 0.45 | `OnBoolEvent.OnTrue` | (UnityEvent field) |
| 0.45 | `PoolableObject.OnGetFromPool` | (UnityEvent field) |
| 0.45 | `PoolableObject.OnPool` | (UnityEvent field) |
| 0.45 | `SaveSlotList.OnListUpdate` | (UnityEvent field) |
| 0.45 | `StatisticsListUI.OnListUpdate` | (UnityEvent field) |
| 0.45 | `Town.faithChangeEvent` | (UnityEvent field) |
| 0.45 | `Town.happinessChangeEvent` | (UnityEvent field) |
| 0.45 | `Town.teamColorChangeEvent` | (UnityEvent field) |

## status (18)

| score | id | signature |
|---|---|---|
| 0.72 | `Disasters.Alien.AlienCapsule.Electrocute` | `public void Electrocute()` |
| 0.72 | `Human.Electrocute` | `public void Electrocute()` |
| 0.72 | `Vehicles.AbstractVehicle.Electrocute` | `public void Electrocute()` |
| 0.67 | `Creatures.Creature.Electrocute` | `public void Electrocute()` |
| 0.67 | `UFO.Electrocute` | `public void Electrocute()` |
| 0.66 | `Addon.Burn` | `public void Burn()` |
| 0.66 | `BurnableResource.Burn` | `public void Burn()` |
| 0.66 | `Human.Burn` | `public void Burn()` |
| 0.66 | `HumanModelManager.Burn` | `public void Burn()` |
| 0.66 | `Naval.VehicleModelManager.Burn` | `public void Burn()` |
| 0.66 | `Resource.Burn` | `public void Burn()` |
| 0.66 | `Town.Burn` | `public void Burn()` |
| 0.66 | `Vehicles.AbstractVehicle.Burn` | `public void Burn()` |
| 0.62 | `Volcano.Sleep` | `public void Sleep()` |
| 0.61 | `Creatures.Creature.Burn` | `public void Burn()` |
| 0.61 | `UFO.Burn` | `public void Burn()` |
| 0.59 | `Human.Fear` | `private void Fear(UnityEngine.Vector3 position)` |
| 0.55 | `SpreadFire.BurnSurroundingsCoroutine` | `private System.Collections.IEnumerator BurnSurroundingsCoroutine()` |

## ui (75)

| score | id | signature |
|---|---|---|
| 0.90 | `TextFader.PauseFadeForMenu` | `public void PauseFadeForMenu()` |
| 0.78 | `UI.AbstractSelectorButton.OnClick` | `public void OnClick()` |
| 0.78 | `UIController.OnButtonClick` | `public void OnButtonClick()` |
| 0.73 | `Deisim.UI.KeyboardKeyButton.OnPointerClick` | `public override void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.73 | `SaveSlotRowButton.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.73 | `UIController.OnButtonHover` | `public void OnButtonHover()` |
| 0.72 | `LocalizedSaveSlot.SelectSaveSlot` | `public void SelectSaveSlot(bool value)` |
| 0.70 | `ControllerActionReceiver.ToggleMenu` | `public void ToggleMenu()` |
| 0.70 | `ControllerActionReceiver.ToggleMiracleMenu` | `public void ToggleMiracleMenu()` |
| 0.70 | `CurvedUI.CurvedUISettings.Click` | `public void Click()` |
| 0.70 | `GameController.MainMenuOpened` | `public void MainMenuOpened()` |
| 0.70 | `GameController.MiracleMenuOpened` | `public void MiracleMenuOpened()` |
| 0.70 | `GameController.PauseGame` | `public void PauseGame()` |
| 0.70 | `MyronVR.ActionManager.ToggleMenu` | `public void ToggleMenu(MyronVR.Enums.ControllerEnum controllerEnum)` |
| 0.70 | `MyronVR.ActionManager.ToggleMiracleMenu` | `public void ToggleMiracleMenu(MyronVR.Enums.ControllerEnum controllerEnum)` |
| 0.70 | `TextFader.RefreshAfterMenu` | `public void RefreshAfterMenu()` |
| 0.68 | `ConfirmDialog.InitConfirmDialog` | `public void InitConfirmDialog(string message, string detailMessage, ConfirmDialog.ConfirmDialogCallback callback)` |
| 0.68 | `CurvedUI.CurvedUIInputFieldCaret.OnSelect` | `public void OnSelect(UnityEngine.EventSystems.BaseEventData eventData)` |
| 0.68 | `CurvedUI.CurvedUITMPInputFieldCaret.OnSelect` | `public void OnSelect(UnityEngine.EventSystems.BaseEventData eventData)` |
| 0.65 | `Crafter.Craft` | `public void Craft(float currentFrameTime)` |
| 0.65 | `CurvedUI.CurvedUIRaycaster.Click` | `public void Click()` |
| 0.65 | `DayNightCycle.DayNightCycleManager.Resume` | `public void Resume(bool restart, DayNightCycle.DayNightCycleManager.Phase restartPhase, float restartPhaseT)` |
| 0.65 | `GameController.ResumeGame` | `public void ResumeGame()` |
| 0.65 | `MyronVR.Vendors.BaseVendorSdk.HasMenuButton` | `public virtual bool HasMenuButton()` |
| 0.65 | `MyronVR.Vendors.BaseVendorSdk.IsForcedPause` | `public bool IsForcedPause()` |
| 0.65 | `UI.BrushSizeButton.Click` | `public override void Click()` |
| 0.65 | `UI.MiracleCategoryButton.Click` | `public override void Click()` |
| 0.65 | `UI.MiracleSelectorButton.Click` | `public override void Click()` |
| 0.64 | `Bhaptics.SDK2.BhapticsDeviceUI.RenderConnectMenu` | `private void RenderConnectMenu()` |
| 0.64 | `Bhaptics.SDK2.BhapticsDeviceUI.RenderDisconnectMenu` | `private void RenderDisconnectMenu()` |
| 0.64 | `InputController.Click` | `private void Click()` |
| 0.64 | `MyronVR.MyronVr.CheckMenuButton` | `private void CheckMenuButton()` |
| 0.62 | `Audio.VariableAudioSetSelector.Select` | `public Audio.AudioSet Select(float value)` |
| 0.60 | `GameController.Select` | `public void Select(UnityEngine.GameObject selectedGameObject)` |
| 0.60 | `Miracles.MiracleMenuCategorySlot.SelectCategory` | `public void SelectCategory()` |
| 0.60 | `NewMainUIController.BtnSelectNextCity` | `public void BtnSelectNextCity()` |
| 0.60 | `NewMainUIController.BtnSelectNextKingdom` | `public void BtnSelectNextKingdom()` |
| 0.60 | `NewMainUIController.BtnSelectPrevCity` | `public void BtnSelectPrevCity()` |
| 0.60 | `NewMainUIController.BtnSelectPrevKingdom` | `public void BtnSelectPrevKingdom()` |
| 0.60 | `NewMainUIController.SelectSaveSlot` | `public void SelectSaveSlot(int i)` |
| 0.60 | `PlanetSelector.SelectPlanet` | `public void SelectPlanet()` |
| 0.60 | `UIController.SelectMiracle` | `public void SelectMiracle(Miracles.MiracleDescriptor descriptor)` |
| 0.60 | `MyronVR.Vendors.OpenXrSdk.HasMenuButton` | `public override bool HasMenuButton()` |
| 0.59 | `CurvedUI.CurvedUIRaycaster.ProcessGazeTimedClick` | `private void ProcessGazeTimedClick()` |
| 0.59 | `CurvedUI.CurvedUIRaycaster.ResetGazeTimedClick` | `private void ResetGazeTimedClick()` |
| 0.59 | `GameController.ResumeTutorial` | `private void ResumeTutorial()` |
| 0.59 | `InputController.ClearVolcanoHover` | `private void ClearVolcanoHover()` |
| 0.59 | `InputController.ReleaseLeftClick` | `private static void ReleaseLeftClick()` |
| 0.59 | `InputController.UpdateVolcanoHover` | `private void UpdateVolcanoHover(bool blocked)` |
| 0.59 | `MyronVR.Vendors.BaseVendorSdk.PauseTimeAndSound` | `protected static void PauseTimeAndSound()` |
| 0.59 | `Vehicles.AbstractVehicle.TryResumeState` | `protected virtual void TryResumeState()` |
| 0.59 | `Window.RunPopupDestroy` | `private System.Collections.IEnumerator RunPopupDestroy()` |
| 0.55 | `MyronVR.TeleportDestinationPointer.Select` | `public UnityEngine.Transform Select()` |
| 0.55 | `Terrains.MountainMapper.SelectMountain` | `public void SelectMountain(System.Collections.Generic.HashSet<Deisim.Enums.TerrainType> surroundingTerrainTypes, out Terrains.MountainDescriptor mountainDescriptor)` |
| 0.55 | `UI.BrushSizeButton.Select` | `public void Select()` |
| 0.55 | `UI.MiracleCategoryButton.Select` | `public void Select()` |
| 0.54 | `Aerial.AirShip.TryResumeState` | `protected override void TryResumeState()` |
| 0.54 | `Aerial.MilitaryAirShip.TryResumeState` | `protected override void TryResumeState()` |
| 0.54 | `Aerial.PirateAirShip.TryResumeState` | `protected override void TryResumeState()` |
| 0.54 | `Miracles.MiracleMenu.SelectCategory` | `private void SelectCategory(UI.MiracleCategory category, bool playSound)` |
| ... | 15 more | |

