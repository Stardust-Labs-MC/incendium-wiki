


!!! tip inline end "Voltaic Trident"

    
    === "Held Sprite"
        ![Voltaic Trident](../assets/items/voltaic_holding.png){.center}

    === "GUI Sprite"
        ![Voltaic Trident](../assets/items/voltaic_trident_gui.png){.center}

    __Base Item:__     Trident  
    __Durability:__  250  
    __Attack Damage:__  8 (![Full](../assets/sprites/full.png){width="9"} x 4) - 9 (![Full](../assets/sprites/full.png){width="9"} x 4.5)  
    __Attack Speed:__  1.1  
    > ``` mcf title="Give Item Command"
      function incendium:admin/give/voltaic_trident
      ```


## Description

Voltaic Trident is mid range perma loyalty trident that creates delayed crystal explsions wherever thrown.

The crystal will spawn if the thrown trident hits a mob or a block. This crystal start small then grow large after a second. Upon growing they do 3 ![Full](../assets/sprites/full.png){width="9"}'s stalagmite damage and give slowness 2 for seconds. After growing large they will gather energy and after roughly 6 seconds lightnings to strike the crystal and will explode doing 9 ![Full](../assets/sprites/full.png){width="9"}'s of lightning based damage in a 4 block radius.

Damage from melee attacks from the Voltaic Trident are lightning based

Voltaic Trident has synergy with the two items [Sentry's Wrath](../items/sentrys-wrath.md) and [Ragnarok](../items/ragnarok.md). 
If the shot created by [Sentry's Wrath](../items/sentrys-wrath.md) hits the crystal then 2 things will happen: 

- The [Sentry's Wrath](../items/sentrys-wrath.md) shot will instantly explode the crystal and create a new one where the [Sentry's Wrath](../items/sentrys-wrath.md) shot explodes
- The random lightning branches created by the [Sentry's Wrath](../items/sentrys-wrath.md) shot will become more frequent

If [Ragnarok](../items/ragnarok.md) strikes the Crystal created by Voltaic Trident then the Voltaic Crystal will explode instantly and power up the Ragnarok Shot causing its max range to be boosted and it will create another Voltaic Crystal at the end of the shot.

This item is immune to burning in lava/explosions and most other means of destroying items

## Obtaining

The Voltaic Trident can be found on the top level of the tower in the [Voltaic Pylon](../structures/voltaic-pylon.md).  

When obtaining the item it will have a random attack value from a full number range of 8-9


## Modifications
This item can be renamed without losing its effect, but it will lose its font color. This can be restored by reseting it's name at an anvil. It can also be grindstoned safely

The Voltaic Trident works with some trident enchantments except Loyalty, Channeling, and Riptide and can not be enchanted directly, you must combine enchant books in order to add any enchants
