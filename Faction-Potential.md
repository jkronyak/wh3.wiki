Faction potential (FP) is a numeric value assigned to each faction at the start of the campaign that grants bonuses based on the value. 

By default, FP ranges from -175 to 500.

Each faction has four FP-related values associated with it which are predetermined, defined in db/faction_potential_categories_tables. 
* Base Value: 
    * The initial baseline potential of a faction.
    * Major factions range from 130 to 220, and average at 175.
    * There are four additional types, combi_minor_survivor (100), combi_minor_strong (50), combi_passive (40), combi_minor (20).
* Random Roll Lower Bound: 
    * The lower range from which to determine the random additional potential.
    * Always 0.
* Random Roll Upper Bound:
    * The upper range from which to determine the random additional potential.
    * Either 50 or 60 for major factions. 
    * combi_minor_survivor (30), combi_minor_strong (10), combi_passive (0), combi_minor (40).
* Random Roll Median: 
    * Used to weigh the random roll toward the upper or lower bound.
    * Typically at the center of the range, +/- 10.

Difficulty is also a major faction in determining faction potential.
* Easy: -75
* Normal: 0
* Hard: 75
* Very Hard: 150
* Legendary: 200

On turn 35, the top 10 factions by region count are granted an additional +150 potential, from script\campaign\main_warhammer\wh_start.lua