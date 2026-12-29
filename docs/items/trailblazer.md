


!!! tip inline end "Trailblazer"

    === "Base Sprite"
        ![Trailblazer](../assets/items/trailblazer.png){.center}

    === "Charging Sprite"
        ![Trailblazer](../assets/items/trailblazer_animated.gif){.center}    
    

    __Base Item:__  Bow  
    __Durability:__  384  
    __Projectile Damage:__  Up to 55 (![Full](../assets/sprites/full.png){width="9"} x 9)  
     __Ammo:__  Spectral Arrows  
    __Cooldown:__  2.5s  
    > ``` mcf title="Give Item Command"
      function incendium:admin/give/trailblazer
      ```


## Description

The Trailblazer is a long range weapon that launches blazing shots which create an explosion on impact that scale damage based on distance traveled.

Trailblazer requires a full draw to be used to it's full potential, weaker draws will result in simple weak explosion that don't scale, and attempting to use ammo other then spectral arrows will be burned up when fired. The explosions from Trailblazer's full shot will be created if they hit the ground or an entity. The distance to damage ratio is determined by the 3D block distance between the point it was fired and the point it explodes and translates to roughly 2 blocks per 1 point of damage. This damage will always do a minimum of 3 ![Full](../assets/sprites/full.png){width="9"}'s of explosion based damage no matter how close the explosion is and caps at 22.5 ![Full](../assets/sprites/full.png){width="9"}'s of explosion based damage no matter how far the explosion is. On top of the min and max damage if the Trailblazer has power then for each level of power it will add 1 point or 0.5 ![Full](../assets/sprites/full.png){width="9"}'s of extra damage to the final resulting damage.

Explosions from the Trialblazer cause massive knockback on impact to effected entities, this can be utilized by the one firing to creates explosions underfoot with weak damage because they don't travel far to launch themselves high in the air similar to using a wind charges.

This item is immune to burning in lava/explosions and most other means of destroying items


## Obtaining

The Trailblazer can be obtained from a vault in the [Infernal Altar](../structures/infernal-altar.md) using an [Infernal Key](infernal-key.md)


## Modifications
This item can be renamed without losing its effect, but it will lose its font color. This can be restored by reseting it's name at an anvil. It can also be grindstoned safely

The Trailblazer works with some bow enchantments except Infinity, Punch, Flame, and [Alchemist's Touch](../enchants/alchemist-touch.md) and can not be enchanted directly, you must combine enchant books in order to add any enchants
