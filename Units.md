# Unit Types

## Unit
- Name
- Stats
- Abilities
- Auras
- Name
- Position
- Orientation

## PU (Player Unit) -> extends Unit
- Inventory
- Class

## CU (Creature Unit) -> extends Unit
- Loot Table
- Faction
- AI

# Stats
 - Base HP
 - Base Energy?
 - Strength // phys power
 - Dexterity // phys power + dodge/speed
 - Constitution // health & armor
 - Perception // crit?
 - Intellect // magic power
 - Charisma; 

 - Physical Damage = Strength * 10 + Active Effects
 - Magical Damage = Intellect * 10 + Active Effects
 - Phys Defense % = Constitution * 10 + Dexterity * 10
 - Magical Def % = Active Effects
 - Luck %  = Active Effects
 - Crit Multiplier = 1.5 + Active Effects
 - Crit % = Dexterity * ?
 - Hit Chance % = 100%
 - Reflection % = ?
 - Multistrike % = ?
