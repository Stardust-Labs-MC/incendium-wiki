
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

# Attributes
The Inferno derives its basic behavior from a blaze, with modified attributes and movement that buff several stats.

| **Attribute** | **Inferno** | **Percent Change** | **Vanilla Blaze** |
|---|---|---|---|
| `attack_damage` | `18` | `200.00%` | `6` |
| `gravity` | `0.06` | `-25.00%` | `0.08` |
| `movement_speed` | `0.3` | `30.43%` | `0.23` |
| `knockback_resistance` | `0.6` | `+0.6` | `0` |
| `attack_knockback` | `5 (vanilla max)` | `+5` | `0` |

## Movement
The Inferno moves faster on ground than a blaze and maintains longer horizontal airtime. 

### Dash
Its movement is most significantly defined by its **dash**, a short movement which can be used anytime while its not attacking.

- Every tick, a **random dash** has a 1% chance of occuring.
    - Randomly selects either a forward dash (4/6), a dash towards the altar center (1/6) or a dash backwards away from the player (1/6)
- When hurt, a **random dash** has a 10% chance of occuring.
- If further than 16 blocks from the altar center, it will perform a **dash angled towards the altar center**
- Dashes occur in initation or throughout various other sequenced attacks, though none of the above occurences are allowed while those attacks are occuring

# Attacking

The Inferno fight occurs in phases, maintaining core behavior, but progressing difficulty and complexity of attacks as health is lost

## Phase 1

![alt text](image.png)

<div class="grid" markdown>

-   ![Hovering Inferno](image.png)

-   ![Infernal Altar](image.png)

-   ![Infernal Fortress](image.png)

</div>