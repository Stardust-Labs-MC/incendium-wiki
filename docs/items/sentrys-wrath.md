


!!! tip inline end "Sentry's Wrath"

    === "Base Sprite"
        ![Sentry's Wrath](../assets/items/sentrys_wrath_base.png){.center}

    === "Loaded Sprite"
        ![Sentry's Wrath](../assets/items/sentrys_wrath_arrow.png){.center}    
    

    __Base Item:__     Crossbow  
    __Durability:__  465  
    __Projectile Damage:__  24 (![Full](../assets/sprites/full.png){width="9"} x 12)  
    __Charge Time:__  2s  
    __Cooldown:__  4s  
    > ``` mcf title="Give Item Command"
      function incendium:admin/give/sentrys_wrath
      ```


## Description

The Sentry's wrath is a special crossbow that shoots out a slow moving bolt of lightning which shoots out arcing lightning streams in random directions until it strikes something. Once it does, that bolt of lightning explodes.

The explosion does 12 ![Full](../assets/sprites/full.png){width="9"}'s of lightning based damage in a 4.5 block radius. While those struck by the arcing lightning from the Sentrys Wrath shot will take 3.5 ![Full](../assets/sprites/full.png){width="9"}'s of lightning based damage.

Sentry's Wrath has a 4 second cooldown beofore it can be fired again and if the user attempts to shoot the Sentry's Wrath before the cooldown is over(indicated by the red particle around the user) then then a explosion will occur on the user.

Depending on the ammo used the resulting shot will have different extra effects. Normal arrows have no extra effects, Spectral Arrows cause hit entities to glow, while tipped arrows causes those hit by the arcing lightning from the Sentrys Wrath shot to be given the effect from the arrow and also spawns an area of effect cloud at the area of the exposion.

This item is immune to burning in lava/explosions and most other means of destroying items

## Synergy

Sentry's Wrath has synergy with the two items [Ragnarok](../items/ragnarok.md) and [Voltaic Trident](../items/voltaic-trident.md). 
If [Ragnarok](../items/ragnarok.md) strikes the shot created by Sentry's Wrath then the shot will do three things: 

- It will have it's timer before exploding reset
- It will be redirected in the direction of the Ragnarok Shot
- The Sentry's Wrath shot will become faster

If the shot created by Sentry's Wrath hits the Voltaic Crystal then the shot will instantly explode the Voltaic Crystal and power up the Sentry's Wrath shot increasing the rate of random lightning branches and create a new Voltaic Crystal where the Sentry's Wrath shot explodes.



## Obtaining

The Sentry's wrath can be found in a special room with a copper mechanism and captured [Pipeline Sentries](../mobs/pipeline-sentry.md) which has a chance to be found in the [Forbidden castle](../structures/forbidden-castle.md).


## Modifications

This item can be renamed without losing its effect, but it will lose its font color. This can be restored by reseting it's name at an anvil. It can also be grindstoned safely

The Sentry's wrath works with some crossbow enchantments except piercing, multishot, and [Alchemist's Touch](../enchants/alchemist-touch.md) and can not be enchanted directly, you must combine enchant books in order to add any enchants
