


!!! tip inline end "Ragnarok"

    === "Base Sprite"
        ![Ragnarok](../assets/items/ragnarok.png){.center}

    === "Charging Sprite"
        ![Ragnarok](../assets/items/ragnarok_animated.gif){.center}    
    

    __Base Item:__  Bow  
    __Durability:__  384  
    __Projectile Damage:__  Up to 18 (![Full](../assets/sprites/full.png){width="9"} x 9)  
    __Charge Time:__  Up to 5s  
    > ``` mcf title="Give Item Command"
      function incendium:admin/give/ragnarok
      ```


## Description

Ragnarok fires a short to mid range single peircing shot with with arcing lightning branches which grows depending on how much you charge it. The more you charge the shot before firing the longer and stronger the shot becomes. The max charge takes 5 seconds to reach. The max shot reaches roughly 32 blocks and does 9 ![Full](../assets/sprites/full.png){width="9"}'s of lightning based damage. This minimum this attack can do is 2 ![Full](../assets/sprites/full.png){width="9"}'s of lightning based damage on lower charges. On top of this damage if Ragnarok is enchanted with Power then it will add 1 ![Half](../assets/sprites/half.png){width="9"} of damage per level of Power. 

Raganrok can work with any arrow type but if the arrow is spectral then the hit enemies will glow

At max charge Raganrok will summon lightning at and block it strikes

If Raganrok hits a Creeper then the Creeper will become powered

If Raganrok hits a mob while it's storming then the mob will be struck by lightning 

This item is immune to burning in lava/explosions and most other means of destroying items

## Synergy

Ragnarok has synergy with the two items [Sentry's Wrath](../items/sentrys-wrath.md) and [Voltaic Trident](../items/voltaic-trident.md). 
If Raganrok strikes the shot created by [Sentry's Wrath](../items/sentrys-wrath.md) then the shot will do three things: 

- It will have it's timer before exploding reset
- It will be redirected in the direction of the Ragnarok Shot
- The [Sentry's Wrath](../items/sentrys-wrath.md) shot will become faster

If Raganrok strikes the Crystal created by [Voltaic Trident](../items/voltaic-trident.md) then the Voltaic Crystal will explode instantly and power up the Ragnarok Shot causing its max range to be boosted and it will create another Voltaic Crystal at the end of the shot.



## Obtaining

The Raganrok can be found in the basement of the [Sanctum](../structures/sanctum.md) at dropped from a [Sanctum Illusionist](../mobs/sanctum-illusionist.md) who is holding it.


## Modifications
This item can be renamed without losing its effect, but it will lose its font color. This can be restored by reseting it's name at an anvil. It can also be grindstoned safely

The Ragnarok works with some bow enchantments except Infinity, Punch, Flame, and [Alchemist's Touch](../enchants/alchemist-touch.md) and can not be enchanted directly, you must combine enchant books in order to add any enchants
