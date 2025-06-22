1. Add ability name to AbilityType enum in `AbilityManager.cs`
2. Create a new MonoBehavior script named [ABILITY_NAME]Ability.cs  
  a. Inherit the BaseAbility class from this new ability class  
  b. Override Start() and Update()  
  c. Call `base.Start()` and `base.Update()` in both overrides  
  d. In Start(), define `abilityType`, `abilityName`, `abilityDescription`, `flavorText`, `damage`, and `cooldown` variables
3. Attach the ability script to the Player object in the scene  
  a. Add the ability script component to the abilities list on the GameManager scene object 
4. If the ability shoots a projectile  
  a. Create a prefab object for the projectile  
  b. Create a MonoBehavior script for the projectile prefab that inherits from either `AbilityProjectile` or `DynamicAbilityProjectile` classes, depending on if it moves  
  c. If the projectile moves, give the prefab a Rigidbody2D and provide its script with a reference to the rigidbody  
  d. Set the collider of the prefab to be a trigger if it can pass through enemies  
  e. Add a reference to the projectile prefab to the ability script on the Player object in the scene  
  f. Override the `Cast()` method in the ability script and instantiate projectiles