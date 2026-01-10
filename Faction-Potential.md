Faction potential (FP) is a numeric value assigned to each faction at the start of the campaign that grants bonuses based on the value. 

Functions related to faction potential:
* `cm:faction_set_total_potential_override_value(faction, true, override_amount)`
    * Changes the total potential to the supplied value
* `cm:faction_set_potential_modifier(faction, increase_amount)`
    * Adds the supplied value to the current potential. Works with negatives.

# Potential Basics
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

By default, the total faction potential has the following range: [-175, 500].

Note: On turn 35, the game grants the top 10 strongest factions by region count an additional +150 potential. 

This can be found in `script\campaign\main_warhammer\wh_start.lua`

## Difficulty
Each difficulty level provides an additive modifier to every faction's potential.
* Easy: -75
* Normal: 0
* Hard: 75
* Very Hard: 150
* Legendary: 200

## Bonuses
Potential grants each faction some bonuses or debuffs depending on the value. By default, there are four ranges of values, and the bonuses scale linearly within each range. 

Using the values listed below, we can calculate a rough estimate of the bonuses the AI receives on each difficulty:

Average Base FP: 175

* Easy: 175 + (-75) = 100 potential => (100 / 400) = **0.25**
* Normal: 175 + 0 = 175 potential => (175 / 400) = **0.4375**
* Hard: 175 + 75 = 250 potential => (250 / 400) = **0.625**
* VHard: 175 + 150 = 325 potential => (325 / 400) = **0.8125**
* Legendary: 175 + 200 = 375 potential => (375 / 400) = **0.9375**

# Faction Bonuses by Difficulty

| Difficulty   | Total FP | Construction Cost | Recruitment Cost | Replenishment Rate | Army Upkeep | Growth | Unit XP Gain | Character XP Gain |
|-------------|----------|-----------------:|----------------:|-----------------:|------------:|-------:|-------------:|-----------------:|
| Easy (E)    | 100      | -27.5%           | -15%            | +3%               | -12.5%      | 25     | 25%          | 25%              |
| Normal (N)  | 175      | -40.63%          | -26.25%         | +5.25%            | -21.88%     | 43.75  | 43.75%       | 43.75%           |
| Hard (H)    | 250      | -53.75%          | -37.5%          | +7.5%             | -31.25%     | 62.5   | 62.5%        | 62.5%            |
| Very Hard (VH)| 325    | -66.88%          | -48.75%         | +9.75%            | -40.63%     | 81.25  | 81.25%       | 81.25%           |
| Legendary (L)| 375     | -75.63%          | -56.25%         | +11.25%           | -46.88%     | 93.75  | 93.75%       | 93.75%           |


## Potential Effects Table

### Potential Range: **-999 → -76**

| Effect Key | Min | Max |
|-----------|-----:|----:|
| wh_main_effect_building_construction_cost_mod | 0 | 0 |
| wh_main_effect_force_all_campaign_recruitment_cost_all | 0 | 0 |
| wh_main_effect_force_all_campaign_replenishment_rate | 0 | 0 |
| wh_main_effect_force_all_campaign_upkeep | 30 | 30 |
| wh_main_effect_province_growth_building | 0 | 0 |
| wh3_dlc20_effect_xp_gain_all_units | 0 | 0 |
| wh3_main_effect_character_campaign_experience_mod | 0 | 0 |

---

### Potential Range: **-75 → -1**

| Effect Key | Min | Max |
|-----------|-----:|----:|
| wh_main_effect_building_construction_cost_mod | 0 | 0 |
| wh_main_effect_force_all_campaign_recruitment_cost_all | 0 | 0 |
| wh_main_effect_force_all_campaign_replenishment_rate | 0 | 0 |
| wh_main_effect_force_all_campaign_upkeep | 0 | 30 |
| wh_main_effect_province_growth_building | 0 | 0 |
| wh3_dlc20_effect_xp_gain_all_units | 0 | 0 |
| wh3_main_effect_character_campaign_experience_mod | 0 | 0 |

---

### Potential Range: **0 → 400**

| Effect Key | Min | Max |
|-----------|-----:|----:|
| wh_main_effect_building_construction_cost_mod | -10 | -80 |
| wh_main_effect_force_all_campaign_recruitment_cost_all | 0 | -60 |
| wh_main_effect_force_all_campaign_replenishment_rate | 0 | 12 |
| wh_main_effect_force_all_campaign_upkeep | 0 | -50 |
| wh_main_effect_province_growth_building | 0 | 100 |
| wh3_dlc20_effect_xp_gain_all_units | 0 | 100 |
| wh3_main_effect_character_campaign_experience_mod | 0 | 100 |

---

### Potential Range: **0 → 999 (Capped Maximum)**

| Effect Key | Min | Max |
|-----------|-----:|----:|
| wh_main_effect_building_construction_cost_mod | -80 | -80 |
| wh_main_effect_force_all_campaign_recruitment_cost_all | -60 | -60 |
| wh_main_effect_force_all_campaign_replenishment_rate | 12 | 12 |
| wh_main_effect_force_all_campaign_upkeep | -50 | -50 |
| wh_main_effect_province_growth_building | 100 | 100 |
| wh3_dlc20_effect_xp_gain_all_units | 100 | 100 |
| wh3_main_effect_character_campaign_experience_mod | 100 | 100 |


