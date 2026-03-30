Scripted effects will likely need to be applied from one of several sources.

1. campaign_bonus_value_ids_unit_sets_tables
    * Used for all stats except for accuracy in Adjustable Missiles
    * Effect is applied to a specific unit set
    * Does not include everything; ex. spell_mastery_percentage_mod
    * Junction: effect_bonus_value_ids_unit_sets_tables

2. campaign_bonus_value_ids_basic_tables
    * Not used for anything in Adjustable Missiles currently.
    * Effect is applied to all units MAYBE UPDATE GLOBAL SETTINGS TO USE THESE?
    * May not include everything; does include spell_mastery_percentage_mod
    * Junction: effect_bonus_value_basic_junction_tables

3. army_special_abilities

3. Abilities
    * Several tables involved
    * Currently used for accuracy in Adjustable Missiles
    * May include things not possible with BV

4. effects_tables
    * Not researched much yet
    * Effect would be applied to all units. 

Progress and Notes:

* spell_mastery_percentage_mod
    * Adds a flat +n% to the spell mastery attribute. Ex. Value: 25 => 100 + 25 = 125%
    * May only work if the unit already has this attribute; do all wizards/casters have it by default? What about units that gain bound spells?
    * Might be other effects to enable this. Also need to check ability implementation

* scalar_spell_mastery via ability
    * mult 0.75; reflected in spell mastery attribute, but spell intensity was still 100%
    * mult 1.25; reflected in both 
    * add -0.25; shows as 0 on new ability (rounded?); intensity still 100%
    * this example may work with army_special_ability: https://discord.com/channels/373745291289034763/1468263564111384732/1468703177560821884
    * test without hecleas

* unit_damage_resistance_physical_mod
   * Adds a flat +n% to the physical resistance. Ex. 0 + 25% => 25%
   * Unit does not need to have resistance beforehand

