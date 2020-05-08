1. Go to 'zombieplague/gamemode/weapons' folder
2. Create a new .lua file (Example: my_new_weapon.lua)
3. Inside the .lua override the 'Weapon' variable with a new  [Weapon Object](https://github.com/Nicholas-Fuchs/zombieplague/wiki/Weapon-Object) and change as your will

# Example (my_new_weapon.lua content):
***  
Weapon.PrettyName = "My new Weapon" --Weapon's name   
Weapon.WeaponID = "my_new_weapon" --Weapon's ID   
Weapon.DamageMultiplier = 0.7 -- Damage amplifier (Or reducer)   
Weapon.WeaponType = WEAPON_PRIMARY -- Weapon Type