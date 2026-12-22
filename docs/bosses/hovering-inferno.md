
# Description

!!! tip inline end "Hovering Inferno"

    
    === "Hovering Inferno"
        ![Hovering Inferno](../assets/bosses/hovering_inferno.png){.center}


        

    __Base Mob:__     Blaze  
    __Health:__  700 (350 ![Full](../assets/sprites/full.png){width="9"})  
    __Health Bonus:__  + 200 (100 ![Full](../assets/sprites/full.png){width="9"}) per additional player  
    __Attack Damage:__  [INSERT] (![Full](../assets/sprites/full.png){width="9"} x 3) - 7 (![Full](../assets/sprites/full.png){width="9"} x 3.5)  
    __Loot:__  [Infernal Key](https://stardust-labs-mc.github.io/incendium-wiki/items/infernal-key/)  
    __Death XP:__  1000 XP
    > ``` mcf title="Summon Command"
      function incendium:admin/summon/hovering_inferno
      ```

The **Hovering Inferno** is the challenging, flagship boss of Incendium, summoned by sacrificing an [Infernal Charm](https://stardust-labs-mc.github.io/incendium-wiki/items/infernal-charm/) at an [Infernal Altar](https://stardust-labs-mc.github.io/incendium-wiki/structures/infernal-altar/). The boss is multiphase, containing 2 primary attacking phases of both randomized, sequenced, and player responsive patterns.

![alt text](../assets/screenshots/inferno1.png){width="680"}

# Attributes
The Inferno derives its basic movement and attack behavior from a blaze, with modified attributes and movement that buff several stats.

| Attribute | Inferno | Percent Change | Vanilla Blaze |
| :--- | :--- | :--- | :--- |
| `attack_damage` | `18` | `200.00%` | `6` |
| `gravity` | `0.06` | `-25.00%` | `0.08` |
| `movement_speed` | `0.3` | `30.43%` | `0.23` |
| `knockback_resistance` | `0.6` | `+0.6` | `0` |
| `attack_knockback` | `5 (vanilla max)` | `+5` | `0` |

# Attacking

The Inferno fight occurs in phases, maintaining core behavior, but progressing difficulty and complexity of attacks as health is lost

## Phase 1

Immediately after being summoned, the Inferno immediately begins the fight with a **Quad Laser**. 

- This first one spins 25% slower than the rest to cushion difficulty for players new to the attack, while still establishing the fights fast pace. 

It proceeds to its core attacking consisting of shooting, dashing, quad lasers, fire bombs, and ground pounding, listed below.

## Dash
Its movement is most significantly defined by its **dash**, a short movement which can be used anytime while its not attacking.

- Every tick, a **random dash** has a 1% chance of occuring.
    - Randomly selects either a forward dash (4/6), a dash towards the altar center (1/6) or a dash backwards away from the player (1/6)
- When hurt, a **random dash** has a 10% chance of occuring.
- If further than 16 blocks from the altar center, it will perform a **dash angled towards the altar center**
- Dashes occur in initation or throughout various other sequenced attacks, though none of the above occurences are allowed while those attacks are occuring


## Quad Laser

The Inferno shoots a set of 4 lasers from its spinning shield, dealing 20 (10 ![Full](../assets/sprites/full.png)) of damage if hit. 

- The attack spins clockwise

- The attack lasts 1.75 seconds

- If a player is found above the Inferno during the attack, the Inferno will adjust and levitate the spinning lasers upwards to damage flying players.

- In phase 2, it has a 75% chance of ending with a **Firestorm** attack

![Full](../assets/screenshots/inferno-quad-laser.png){width="680"}

## Fire Bombs

The Inferno dashes backwards from the player, and shoots 5 bombs consecutively in a ±40 degree spread in front of itself. Each bomb deals 16 (8 ![Full](../assets/sprites/full.png)) damage, exploding on impact with the player or with a thick wall. 

- Each bomb is thrown 22 ticks after the previous, with this time decreasing to a more rapid 18 ticks in phase 2

![Full](../assets/screenshots/inferno-bombs.png){width="680"}