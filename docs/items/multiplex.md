


!!! tip inline end "Multiplex"

    === "Base Sprite"
        ![Multiplex](../assets/items/multiplex.png){.center}

    === "Loaded Sprite"
        ![Multiplex](../assets/items/multiplex_loaded.png){.center}    
    

    __Base Item:__     Crossbow  
    __Durability:__  465  
    __Projectile Damage:__  11 (![Full](../assets/sprites/full.png){width="9"} x 5.5)  
    __Charge Time:__  2s  
    > ``` mcf title="Give Item Command"
      function incendium:admin/give/multiplex
      ```


## Description

The Multiplex crossbow is a crossbow with the ability to launch a short-range, high spread blast of fiery arrows.

Any arrow shot by this crossbow will have their range greaty decreased for the trade of multiplying them similar to multishot, 4-11 extra arrows (80% to summon an arrow after 4 up to 11) will be summoned for every shot and their direction will vary slightly off from the the main arrow in random directions. These arrows damage will also fall off with range after shooting starting at 5.5 (![Full](../assets/sprites/full.png){width="9"} x 3)'s, dropping to 3.5 (![Full](../assets/sprites/full.png){width="9"} x 3)'s, then to 2 (![Full](../assets/sprites/full.png){width="9"} x 3)'s before then disappearing if they don't hit anything.

This item is immune to burning in lava/explosions and most other means of destroying items

## Obtaining

The Multiplex can be found at the top of an archery themed tower in the [Forbidden castle](../structures/forbidden-castle.md).
![Picture](../assets/multiplex_location.png){width="320"}

## Modifications

This item can be renamed without losing its effect, but it will lose its font color. This can be restored by reseting it's name at an anvil. It can also be grindstoned safely

The Multiplex works with most crossbow enchantments except multishot and can not be enchanted directly, you must combine enchant books in order to add any enchants
