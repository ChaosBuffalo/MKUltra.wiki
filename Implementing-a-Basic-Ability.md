# Naming Your Ability
First, give your ability a name following this format: `modid:ability.name`

If you don't stick to this convention you will need to override some of the default implementations.

# Required Methods
When you create an ability your IDE will prompt you to implement a few abstract methods that govern your abilities behavior and requirements.

## getCooldown(int currentRank)
This function should return in seconds the amount of time you want the cooldown for this ability to be.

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

## execute(EntityPlayer entity, IPlayerData data, World theWorld)
This is the function where the actual logic of your ability should occur in. You will need to determine the targets of the ability and then apply the effects to them here. For instance let us take a look at the implementation of the cleric Heal spell:

```java
    @Override
    public void execute(EntityPlayer entity, IPlayerData pData, World theWorld) {

        int level = pData.getAbilityRank(getAbilityId());
        EntityLivingBase targetEntity = getSingleLivingTargetOrSelf(entity, getDistance(level), true);

        pData.startAbility(this);

        SpellCast heal = ClericHealPotion.Create(entity, BASE_VALUE, VALUE_SCALE).setTarget(targetEntity);
        targetEntity.addPotionEffect(heal.toPotionEffect(level));

        Vec3d lookVec = entity.getLookVec();
        MKUltra.packetHandler.sendToAllAround(
                new ParticleEffectSpawnPacket(
                        EnumParticleTypes.VILLAGER_HAPPY.getParticleID(),
                        ParticleEffects.SPHERE_MOTION, 50, 10,
                        targetEntity.posX, targetEntity.posY + 1.0f,
                        targetEntity.posZ, 1.0, 1.0, 1.0, 1.5,
                        lookVec),
                entity.dimension, targetEntity.posX,
                targetEntity.posY, targetEntity.posZ, 50.0f);

    }
```

You will typically want to lookup the ability's rank and call `startAbility`, which performs the basic logic to make sure the player has enough mana, to adjust their mana total, and to start the abilities cooldown. After that its up to you to determine the target of the ability and apply the effects. You should usually accompany those effects with some type of particle effect in order to give some visual feedback for the cast.

If you want to see how to do something you can find all the built in abilities here: https://github.com/ChaosBuffalo/MKUltra/tree/master/src/main/java/com/chaosbuffalo/mkultra/core/abilities

# Setting the Client Side Appearance for Your Ability
All abilities need to setup names, descriptions, and an icon.

## Localization
When looking up your ability in the localization it should include the full name.
The name of the ability is keyed as `modid:ability.name.name`.
The description of the ability is keyed as `modid:ability.name.description`.

## Icon
The icon of the ability should be a 16 x 16 PNG stored at: `assets/[modid]/textures/class/abilities/[name].png`
The file name for your icon should not including the 'ability.' prefix found in the resource location. If you want to change where your ability fetches its texture from, override: `PlayerAbility::getAbilityIcon`


