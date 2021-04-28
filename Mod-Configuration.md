## NPCs Have Random Partners
* **If false (default):**
NPCs pairs are generated using the vanilla "Love Interest" pairing. Any NPCs without a valid love interest (all custom NPCs and any edited vanilla NPCs) will be paired with the opposite sex at random.
* **If true:**
NPCs are paired with the opposite sex at random.

## Allow Tourist Dancers
* **If false (default):**
NPCs that do not live in the valley will be excluded from the dancer pools. This is calculated using the NPC's "homeRegion" value.
* **If true:**
Valid NPCs living anywhere are eligible to participate in the dance.

## Use Custom FDF Sprites (WIP)
* **If false (default):**
NPCs will use their standard flower dance sprites found on their character sprite sheet- female dancers will use frames 40-47, and male dancers will use frames 44-47.
* **If true:**
NPCs will use custom flower dance sprite provided by FDF- dancers in the female line will use frames 0-7, and dancers in the male line will use frames 8-11.

## Allow Mixed-Gendered Dance Lines (WIP)
* **If false (default):**
NPCs will dance in the line corresponding to their gender- female dancers will dance in the top line, and male dancers will dance in the bottom line. If non-binary dancers are valid (such that Allow Non-Binary Dancers = true, and FDF sprites exist for them), they will be assigned a dancer line at random.
* **If true:**

## Allow Non-Binary Dancers (WIP)
* **If false (default):**
Non-binary NPCs will not be eligible for selection for a dancer line.
**If true:**

## Maximum Dance Pairs (WIP)
The maximum number of dancer that can be seen dancing.

## NPC Blacklist (WIP)
A list of NPCs to be excluded from selection for a dancer line.

## Use Custom FDF Crowd Animations (WIP)
* **If false (default):**
"Spectator" NPCs will stand still and watch the flower dance in the coordinates specified by the map data.
* **If true:**
"Spectator" NPCs with custom FDF sprites (frames 12+) and event data describing their animations will perform animations while they watch the dance. This may shuffle NPCs around the event.