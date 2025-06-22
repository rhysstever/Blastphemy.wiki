1. Add ability name to AbilityType enum in `AbilityManager.cs`
2. Create a new MonoBehavior script named [ABILITY_NAME]Ability.cs  
  a. Inherit the BaseAbility class from this new ability class
  b. Override Start() and Update()  
  c. Call `base.Start()` and `base.Update()` in both overrides
  d. In Start(), define `abilityType`, `abilityName`, `abilityDescription`, `flavorText`, `damage`, and `cooldown` variables
3. TODO