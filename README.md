# UK-STATS19-2024-ROAD-COLLISION-SEVERITY-FEATURE-ATTRIBUTION-XAI
Game-theoretic feature attribtuion
## Dataset

This project uses the **UK Department for Transport STATS19 Road Safety Data – Collisions 2024** dataset. The experiment uses the collision-level file only, focusing on road, environmental, temporal, and spatial characteristics of reported road collisions.

The original target variable is `collision_severity`, coded as:

| Original code | Meaning |
|---:|---|
| 1 | Fatal |
| 2 | Serious |
| 3 | Slight |

For this experiment, the target was reformulated as a binary classification task:

| New target | Definition |
|---:|---|
| 1 | KSI: Fatal or Serious collision |
| 0 | Slight collision |

This binary target follows the road-safety objective of identifying conditions associated with killed or seriously injured outcomes.

## Features Used

Only collision-level variables were used. Outcome-leakage variables such as casualty counts were excluded from the modelling features.

| Feature | Type | Description |
|---|---|---|
| `longitude` | Numeric | Geographic longitude of the collision location |
| `latitude` | Numeric | Geographic latitude of the collision location |
| `police_force` | Categorical | Police force area responsible for recording the collision |
| `local_authority_district` | Categorical | Local authority district where the collision occurred |
| `day_of_week` | Categorical | Day of the week of the collision |
| `month` | Numeric / temporal | Month extracted from the collision date |
| `hour` | Numeric / temporal | Hour extracted from the collision time |
| `first_road_class` | Categorical | Class of the first road involved |
| `road_type` | Categorical | Type of road, such as single carriageway, dual carriageway, or roundabout |
| `speed_limit` | Numeric | Posted speed limit at the collision location |
| `junction_detail` | Categorical | Type of junction or junction geometry |
| `junction_control` | Categorical | Type of junction control, such as give way, stop sign, or signal control |
| `second_road_class` | Categorical | Class of the second road involved, where applicable |
| `pedestrian_crossing` | Categorical | Pedestrian crossing condition or facility information, where available |
| `pedestrian_crossing_human_control` | Categorical | Human control at pedestrian crossing, where available |
| `pedestrian_crossing_physical_facilities` | Categorical | Physical pedestrian crossing facilities, where available |
| `light_conditions` | Categorical | Lighting condition at the time of collision |
| `weather_conditions` | Categorical | Weather condition at the time of collision |
| `road_surface_conditions` | Categorical | Road surface condition, such as dry, wet, snow, or ice |
| `special_conditions_at_site` | Categorical | Special site conditions, such as roadworks or defective signals |
| `carriageway_hazards` | Categorical | Hazards present on the carriageway |
| `urban_or_rural_area` | Categorical | Whether the collision occurred in an urban or rural area |
| `trunk_road_flag` | Categorical | Whether the road is classified as a trunk road |
| `number_of_vehicles` | Numeric | Number of vehicles involved in the collision |

## Feature Engineering

Two temporal features were engineered from the original date and time fields:

| Engineered feature | Source column | Description |
|---|---|---|
| `month` | `date` | Month of collision |
| `hour` | `time` | Hour of collision |

## Preprocessing

Numeric features were converted to numeric format, missing values were imputed using the median, and values were stored as `float32` for memory efficiency.

Categorical variables were converted to string labels, missing values were encoded as `"Missing"`, and then mapped to integer category codes using a fixed vocabulary. This ensured consistent categorical encoding across cross-validation folds.

## Excluded Variables

The experiment avoided post-crash or outcome-leakage variables, such as casualty-related outcomes, because these variables may directly reveal or strongly proxy the target severity outcome. The focus was on pre-crash and collision-context variables that could support interpretable road-safety risk analysis.
