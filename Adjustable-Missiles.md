Jar's Adjustable Missiles - Configurable Accuracy and Reload for Ranged Units

Accuracy and reload time effects will be applied via script with an effect bundle

This will provide a configurable method for applying bonuses/maluses to units' accuracy and reload time stats, will separate settings for different unit groups. Groupings will be based on vanilla unit sets, classes, castes, or categories.

**Notably, some units do not seem to fall into the intuitive category. Example:
Caste, Category, Class:
War Wagon: chariot, war machine, chariot



Unit Sets:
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


Quick Notes:
Don't need unit_set_special_ability_phase_junctions_tables (probably)
Can share 1 phase per number