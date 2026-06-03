Add requirements for adjacency and/or distance between two factions to declare war.

Faction Adjacency:
* Check the owners of neighboring regions; cm:get_regions_adjacent_to_faction()\
* Configurable degrees
  * d = 1 => direct neighbors
  * d = 2 => direct neighbors + neighbors' neighbors
* For any neighboring vassal, also check their master

Shared Sea Regions:
* Check the neighboring sea regions of every faction and create a map; SEA_REGION_SCRIPT_MANAGER:faction_sea_region_list()
* If factions have a shared sea region, consider them adjacent.
* Has the limitation of d = 1 only; no easy way to get adjacent sea regions in script; maybe in table

Distance:
* Find the closest settlement for all pairs of factions, both ways; cm:get_closest_settlement_from_faction_to_faction()
* Use the coordinates to calculate the euclidean distance; cm:distance_squared
* More general solution