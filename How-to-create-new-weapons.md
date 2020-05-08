1. Go to 'zombieplague/gamemode/weapons' folder
2. Create a new .lua file (Example: mynewweapon.lua)
3. Inside the .lua override the 'Weapon' variable with a new  [Weapon Object](https://github.com/Nicholas-Fuchs/zombieplague/wiki/Weapon-Object) and change as your will

Example (mynewweapon.lua content):
Weapon.PrettyName = "M416"
Weapon.WeaponID = "m9k_m416"
Weapon.DamageMultiplier = 0.7
Weapon.WeaponType = WEAPON_PRIMARY