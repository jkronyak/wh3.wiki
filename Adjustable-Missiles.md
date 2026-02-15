Jar's Adjustable Missiles - Configurable Accuracy and Reload for Ranged Units

Accuracy and reload time effects will be applied via script with an effect bundle

This will provide a configurable method for applying bonuses/maluses to units' accuracy and reload time stats, will separate settings for different unit groups. Groupings will be based on vanilla unit sets, classes, castes, or categories.

**Notably, some units do not seem to fall into the intuitive category. Example:
Caste, Category, Class:
War Wagon: chariot, war machine, chariot


Noted Unit Sets:
all_land_units
all_land_artillery

all_units
artillery_units

characters (caste: lord, hero)
heroes (caste: hero)
lords


cavalry_chartios (cavalary and chariots together)
cavalry_monstrous
cavalry_units (caste: melee_cavalry, missile_cavalry, monstrous_cavalry)
chariots

dlc14_monsters_monstrous_infantry_caste (caste: monster, monstrous_infantry) -- also a duplicate with dlc15 instead

elephants (category: warbeasts)

flying_units (all flying units added individually)
infantry_units_missile (caste: missile_infantry)
infantry_units (caste: melee_infantry, missile_infantry, monstrous_infantry)

melee_units (caste: melee_cavalry, melee_infantry, monster, monstrous_cavalry, monstrous_infantry, war_beast)
missile_units (caste: missile_cavalry, missile_infantry, warmachine, and individual units ex. war waggon, skeleton archer chariot, war wagon)

wh3_dlc27_monsters_lords_heroes (caste: lord, hero, monster, monstrous_cavalry, monstrous_infantry)


all_units, all_land_units, all_units_excluding_artillery, dlc14_all_units_excluding_characters


Quick Notes:
Don't need unit_set_special_ability_phase_junctions_tables (probably)
Can share 1 phase per number

Dreadquake Mortar:
* Caste:       warhmachine
* Category:    war_machine
* Class:       chariot

Little Grom:
* Caste:       chariot
* Category:    war_machine
* Class:       chariot

Medusa:
* Caste:       monster
* Category:    inf_melee
* Class:       inf_mel




## Included Unit Sets
1. All Units - all_units OR all_land_units
2. Characters - characters
3. Missile Infantry - infantry_units_missile
4. Artillery - artillery_units OR all_land_artillery
5. War Machines - war_machines
6. Cavalry - cavalry_units
7. Chariots - 



1. Global - all_units - (class: ALL)
2. Characters - characters - (caste: lord, hero)
3. Infantry - infantry_units - (caste: melee_infantry, missile_infantry, monstrous_infantry)
4. Artillery/War Machines - artillery_units, war_machines - (class: art_fix, art_fld, art_siege, ship_art, individual + caste: warmachine)
5. Cavalry and Chariots
6. Monsters - war_beasts - (caste: monster, war_beast)