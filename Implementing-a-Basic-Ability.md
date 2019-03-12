# Naming Your Ability
First, give your ability a name following this format: `modid:ability.name`

If you don't stick to this convention you will need to override some of the default implementations.

# Required Methods
When you create an ability your IDE will prompt you to implement a few abstract methods that govern your abilities behavior and requirements.

## getCooldown(int currentRank)
This function should return in ticks the amount of time you want the cooldown for this ability to be. Typically you will want to be thinking in seconds so use GameConstants.TICKS_PER_SECOND to make this more human readable.

## getManaCost(int currentRank)
How much mana the ability will consume in order to activate. Should return an integer value.

## getRequiredLevel(int currentRank)
The level the player must be at in order to learn the ability. Typically returns are one of
 * 0 + currentRank * 2
 * 4 + currentRank * 2
 * 6 + currentRank * 2

For the 3 tiers of abilities, but this is only convention any values you want are possible.

## getTargetType()
This tells the ability what type of targeting to use. Options are:
 * ALL - All living entities.
 * ENEMY - Only enemies
 * FRIENDLY - Only friendly (teammates and friendly npcs)
 * PLAYERS - Only players
 * SELF - Just yourself

You should just return the appropriate type.

# Setting the Client Side Appearance for Your Ability
All abilities need to setup names, descriptions, and an icon.

## Localization
When looking up your ability in the localization it should include the full name.
The name of the ability is keyed as `modid:ability.name.name`.
The description of the ability is keyed as `modid:ability.name.description`.

## Icon
The icon of the ability should be a 16 x 16 PNG stored at: `assets/[modid]/textures/class/abilities/[name].png`
The file name for your icon should not including the 'ability.' prefix found in the resource location. If you want to change where your ability fetches its texture from, override: `PlayerAbility::getAbilityIcon`


