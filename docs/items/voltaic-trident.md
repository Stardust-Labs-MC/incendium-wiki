


!!! tip inline end "Voltaic Trident"

    
    === "Held Sprite"
        ![Voltaic Trident](../assets/items/voltaic_holding.png){.center}

    === "GUI Sprite"
        ![Voltaic Trident](../assets/items/voltaic_trident_gui.png){.center}

    __Base Item:__     Trident  
    __Durability:__  250  
    __Attack Damage:__  8 (![Full](../assets/sprites/full.png){width="9"} x 4) - 9 (![Full](../assets/sprites/full.png){width="9"} x 4.5)  
    __Attack Speed:__  1.1  
    __Cooldown:__  2.5s  
    > ``` mcf title="Give Item Command"
      function incendium:admin/give/voltaic_trident
      ```


## Description

Voltaic Trident is mid range perma loyalty trident that creates Voltaic Crystals with a delayed explsion wherever thrown.

The Voltaic Crystal will spawn if the thrown trident hits a mob or a block. This Voltaic Crystal will start small then grow large after a second. Upon growing they do 3 ![Full](../assets/sprites/full.png){width="9"}'s of stalagmite damage and give slowness 2 for seconds. After growing large they will gather energy for roughly 6 seconds until lightning strikes the Voltaic Crystal and causing an explosion doing 9 ![Full](../assets/sprites/full.png){width="9"}'s of lightning based damage in a 4 block radius.

Damage from melee attacks from the Voltaic Trident are lightning based.

This item is immune to burning in lava/explosions and most other means of destroying items.

## Synergy

Voltaic Trident has synergy with the two items [Sentry's Wrath](../items/sentrys-wrath.md) and [Ragnarok](../items/ragnarok.md). If the shot created by [Sentry's Wrath](../items/sentrys-wrath.md) hits the Voltaic Crystal then the shot will instantly explode the Voltaic Crystal and power up the [Sentry's Wrath](../items/sentrys-wrath.md) shot increasing the rate of random lightning branches and create a new Voltaic Crystal where the [Sentry's Wrath](../items/sentrys-wrath.md) shot explodes. 

If [Ragnarok](../items/ragnarok.md) strikes the Crystal created by Voltaic Trident then the Voltaic Crystal will explode instantly and power up the Ragnarok Shot causing its max range to be boosted and it will create another Voltaic Crystal at the end of the shot.

## Obtaining

The Voltaic Trident can be found on the top level of the tower in the [Voltaic Pylon](../structures/voltaic-pylon.md).  

When obtaining the item it will have a random attack value from a full number range of 8-9


## Modifications
This item can be renamed without losing its effect, but it will lose its font color. This can be restored by reseting it's name at an anvil. It can also be grindstoned safely

The Voltaic Trident works with some trident enchantments except Loyalty, Channeling, and Riptide and can not be enchanted directly, you must combine enchant books in order to add any enchants
