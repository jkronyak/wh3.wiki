Add new mechanics that make war declarations, peace treaties, and conquest more interesting and interactive.
* Goal is to add depth, decision making, less gamified/arcade-like systems.
* Encourage factions to declare nearby wars
* Encourage factions to make peace when it makes sense


* Casus Belli:
  * Soft requirement of justification before declaring a war
  * Apply penalties if no justification is given; EU4 gave negative stability, and more aggressive expansion
  * Obvious, built-in cases include historical rivalry or territorial claims; ex. Greenskins vs Dwarfs, or a non-Empire faction owning Altdorf
  * However, most factions would not have specific casus belli, so we would need generic ones, or ways to create them.
    * Imperialism; fabricate claim; local rival; cultural differences
  * Maybe rely on diplomatic attitude
    * Declaring war against a faction you are friendly with applies a penalty?
  * Would likely need to tie in with additional system for aggressive expansion/coalitions
  * Varying degrees of casus belli: imperialism, surprise attack, historical, etc.
    * Differences in war score based on casus belli?

* Coalitions
  * When a faction expands too far too quickly, they gain aggressive expansion; this could start with diplomatic penalties.
  * After reaching a threshold, neighboring factions will join together against the aggressor for a limited time.
  * Reference and inspiration:
    * Rome II DEI Submod - AI Uses Population and More
    * Reactive World: Alliance: https://steamcommunity.com/sharedfiles/filedetails/?id=3663273850
    * Reactive World: Confederations: https://steamcommunity.com/sharedfiles/filedetails/?id=3664775944

* War score and exhaustion
  * Factions accumulate exhaustion based on war
  * Reference and inspiration:
    * Bring the Boys Home: https://steamcommunity.com/sharedfiles/filedetails/?id=2850494354

* Adjacency requirement
  * https://steamcommunity.com/sharedfiles/filedetails/?id=2871924437
  * Maybe tie into Casus Belli
  * Two approaches:
    * Faction adjacency of n-degrees + shared sea regions
      * Early implementation successful
      * use cm:get_regions_adjacent_to_faction, BFS
      * iterate through sea regions, use sea_region_manager:faction_sea_region_list(), find shared
    * Euclidean distance
      * Use cm:get_closest_settlement_from_faction_to_faction both ways; feed coordinates to cm:distance_squared


* Occupying and annexing:
  * Similar to EU4, territory is occupied during war, with the peace treaty determining the final result
  * Probably very complicated to implement
  * Ties in with war score and exhaustion