The MK Spawner system is a JSON-configurable mob spawning system that is inspired by the way spawns behave in most MMORPGs. Each spawner will produce one mob and when that mob dies, a new mob will be chosen from the spawn list and placed at the same spot after the spawn timer has elapsed. The JSON configuration system allows you to change everything: attributes, equipment, ai tasks, and even to give the mobs new abilities similar to the ones players use in MK Ultra. The system is also extendable in order to support the production of integration mods that make use of unique attributes and behaviors implemented by modded entities. 

# Introduction

If you just want to see what the files look like, check out the starter set we maintain here: https://github.com/ChaosBuffalo/MKSpawnConfig

The spawner system is entirely data driven. JSON files can be placed either in mod assets if you are a developer looking to use the system to provide built in spawns or in the config folder if you are a content creator looking to provide unique mobs for your server.

A mob definition looks like:

```json
{
  "type": "minecraft:skeleton",
  "name": "Skeletal Mage",
  "attributes": [
    "mkultra:captain_health",
    "mkultra:ranged_aggro",
    "mkultra:follow_range"
  ],
  "item_options": [
    "mkultra:mage_helm",
    "mkultra:mage_chest",
    "mkultra:iron_1h_weapons"
  ],
  "abilities": [
    "mkultra:mob_ability.fireball",
    "mkultra:mob_ability.flamewave"
  ],
  "ai_modifiers": [
    "mkultra:remove_skeleton_ai",
    "mkultra:add_standard_ai"
  ]
}
```

### Top Level Fields
Let's unpack this file a little, line by line. Starting out we have `type`, this is the registry name of the entity we want to create. Next, if you provide the `name` field, the mob's name will be set to this. If you want to add custom loot to the mob you can also add a `additional_loot` field with the name of the loot table you want it to use. Following that a mob definition is made up of a variety of lists of resource locations pointing to other json-specified objects.

### Attributes
Attributes are very simple json objects, the definition of the mkultrax:captain_health attribute range is:
```json
{
  "setter": "mkultra:max_health",
  "min_value": 50.0,
  "max_value": 120.0
}
```
Attribute ranges are always specified by a 'setter', which is a resource location pointing to a attribute setter that must be defined by a mod developer. MK Ultra has built in ones for all of the basic stats found on mobs in minecraft, as well as some of our own custom ones.

These are the currently available attribute setters:

 * **mkultra:max_health** : sets SharedMonsterAttributes.MAX_HEALTH base value
 * **mkultra:follow_range** : sets SharedMonsterAttributes.FOLLOW_RANGE base value
 * **mkultra:attack_speed** : sets SharedMonsterAttributes.ATTACK_SPEED base value
 * **mkultra:armor** : sets SharedMonsterAttributes.ARMOR base value
 * **mkultra:armor_tougness** : sets SharedMonsterAttributes.ARMOR_TOUGHNESS base value
 * **mkultra:attack_damage** : sets SharedMonsterAttributes.ATTACK_DAMAGE base value
 * **mkultra:knockback_resistance** : sets SharedMonsterAttributes.KNOCKBACK_RESISTANCE base value
 * **mkultra:movement_speed** : sets SharedMonsterAttributes.MOVEMENT_SPEED base value
 * **mkultra:aggro_range** : sets the MKUltra MobData Aggro Range, used in certain AI behaviors

Additionally if you are playing with Lycanites Mobs and the MKX Compat Mod, you will have access to:
 * **mkultrax:lycanites_level** : sets the level of the lycanites mob and then applies the stat scaling as configured with lycanites configs.
 * **mkultrax:lycanites_aggro_range** : equivalent to the mkultra:aggro_range but for lycanites mobs.
 * **mkultrax:lycanites_size_scale** : scales the size of the lycanites mob.

When attributes are applied, the value will be scaled between the provided `min_value` and `max_value` based on the level the spawner has chosen to spawn this particular mob at.

### Item Options
Let's take a look at an ItemOption example:
```json
{
  "slot": "MAINHAND",
  "choices": [
    {
      "item": "minecraft:iron_sword",
      "weight": 5,
      "min_level": 0
    },
    {
      "item": "minecraft:iron_axe",
      "weight": 5,
      "min_level": 0
    },
    {
      "item": "spartanweaponry:rapier_iron",
      "weight": 5,
      "min_level": 0
    },
    {
      "item": "spartanweaponry:saber_iron",
      "weight": 5,
      "min_level": 0
    },
    {
      "item": "spartanweaponry:spear_iron",
      "weight": 5,
      "min_level": 0
    }
  ]
}
```
An ItemOption equips a randomly chosen item from the list of weighted choices to the specified slot.

Valid slot names are:
* **MAINHAND**
* **OFFHAND**
* **FEET**
* **LEGS**
* **CHEST**
* **HEAD**

The options themselves are defined by providing an `item`, which is the resource location for that item, a `weight`, and the `min_level` that the mob should spawn at before it has a chance to choose that option. You can also provide a `drop_chance`, which should be a value between 0 and 1.0. The default is 0, which means the mob will never drop the item.

### Abilities
The abilities list is just a list of resource location ids for mob abilities. Mob abilities must be implemented in code and registered by mods. At the moment, MK Ultra has the following abilities built in:

* **mkultra:mob_ability.natures_remedy** : A heal over time.
* **mkultra:mob_ability.shadow_dash** : Teleports the mob behind its target, dealing damage and withering the target.
* **mkultra:mob_ability.fireball** : Shoots a fireball projectile.
* **mkultra:mob_ability.fire_arrow** : Shoots a flaming arrow.
* **mkultra:mob_ability.flame_blade** : Enchants the mob and its allies weapons dealing fire damage with every hit.
* **mkultra:mob_ability.heal** : Heals the mob or one of its allies
* **mkultra:mob_ability.grasping_roots** : Projectile that roots and dots the target.
* **mkultra:mob_ability.mana_burn** : Dot that deals damage and drains mana.
* **mkultra:mob_ability.triple_fireball** : Three fireballs at one time, not very accurate.
* **mkultra:mob_ability.flamewave** : Point Blank Fire Damage AOE
* **mkultra:mob_ability.full_heal** : Fully heals the target.
* **mkultra:mob_ability.drown** : A magic DoT projectile.
* **mkultra:mob_ability.repulse** : Knocks enemies away from the caster.
* **mkultra:mob_ability.poison_arrow** : Shoots a poison arrow. 
* **mkultra:mob_ability.warp_dash** : A dash attack.
* **mkultra:mob_ability.whirlpool** : Casts an aoe that damages and tosses enemies around.
* **mkultra:mob_ability.power_word_summon** : Summons the target in front of the caster and slows them.

If you want to learn more about creating your own abilities [insert link here]

### AI Modifiers

A very simple AI Modifier looks like:
```json
{
  "type": "REMOVE_AI",
  "choices": [
    {
      "min_level": 0,
      "task_type": "TASK",
      "task_class": "com.lycanitesmobs.core.entity.ai.EntityAIWander"
    }
  ]
}
```

The value of type should be one of the following 4 values:

* **ADD_TASKS** : Adds new AI tasks to the entity.
* **REMOVE_AI** : Removes the specified tasks from the entity if they are present.
* **REMOVE_ALL_TASKS** : Clears the Entity's Task list.
* **REMOVE_ALL_TARGET_TASKS** : Clears the Entity's Target Task list.

`ADD_TASKS` and `REMOVE_AI` should both have a list of choices objects. For remove tasks it should look like:

```json
{
   "min_level": 0,
   "task_type": "TASK",
   "task_class": "net.minecraft.entity.ai.EntityAIWatchClosest"
}
```

Tasks will only be added to mobs that have a level above the `min_level` specified.

`task_type` should be one of 2 values: 'TASK' or 'TARGET_TASK'. They should correspond to whether the task you want to remove appears in target tasks or tasks.

`task_class` needs to be full java classpath for the AI task you would like to remove.

For add tasks the choices look like:

```
{
  "type": "ADD_TASKS",
  "choices": [
    {
      "min_level": 0,
      "priority": 4,
      "task_type": "TASK",
      "generator": "mkultra:no_strafe_buffs"
    },
    {
      "min_level": 0,
      "priority": 2,
      "task_type": "TARGET_TASK",
      "generator": "mkultra:aggro_target"
    },
    {
      "min_level": 0,
      "priority": 4,
      "task_type": "TASK",
      "generator": "mkultra:no_strafe_spells"
    },
    {
      "min_level": 0,
      "priority": 6,
      "task_type": "TASK",
      "generator": "mkultra:long_range_watch_closest"
    },
    {
      "min_level": 0,
      "priority": 1,
      "task_type": "TASK",
      "generator": "mkultra:leash_range"
    },
    {
      "min_level": 0,
      "priority": 1,
      "task_type": "TARGET_TASK",
      "generator": "mkultra:hurt_target"
    },
    {
      "min_level": 0,
      "priority": 5,
      "task_type": "TASK",
      "generator": "mkultra:attack_target"
    }
  ]
}
```

`min_level` and `task_type` are the same as for the remove task, the other 2 fields are unique for the adding task functionality.

First you must provide `generator` a resource location corresponding to an AI task generator. These generators are made by modders who want to expose some of their unique functionality to the MK Spawner config system. MK Ultra itself comes with quite a few:

* **mkultra:long_range_watch_closest** : A replacement for the original watch closest AI that separates the distance at which the mob starts watching from the distance at which it starts following. This way mobs can 'see' a player before they actually begin attacking and thus give warning that they are about to aggro.
* **mkultra:beneficial_spells** : A behavior that allows the mob to cast beneficial spells on itself and nearby allies.
* **mkultra:no_strafe_buffs** : A variation on the beneficial spells behavior that does not perform strafing while casting. Useful for melee oriented mobs.
* **mkultra:aggro_target** : An alternate target acquisition AI that separates follow distance from aggro distance. This way mobs will chase for longer than they aggro. Mobs will respect their `mkultra:aggro_range` attribute using this behavior.
* **mkultra:offensive_spells** : A behavior that allows the mob to cast hostile spells on its targets.
* **mkultra:no_strafe_spells** : A variation on the offensive spells behavior that does not perform strafing while casting. Useful for melee oriented mobs.
* **mkultra:leash_range** : A behavior that adds a leash range to the mobs, after their target exits the leash range they will return to their spawner instead of continuing to pursue.
* **mkultra:hurt_target** : A behavior that changes the call for help AI to use the relevant TargetingAPI calls which means it will respect a whole lot of targeting details not found in vanilla.
* **mkultra:attack_target** : A replacement melee attack target that respects the attack speed of the mobs equipped weapon if available. 

Additionally if you are playing with Lycanites Mobs and the MKX Compat Mod, you will have access to:
* **mkultrax:lycanites_leash_range** : The equivalent of mkultra:leash_range but for Lycanites mobs.

The `priority` field controls the order of precedence for AI behaviors. A lower number makes it more important.

### Custom Modifiers
The MK Spawner system has built in support for extensions that allow mods to make their custom features available for json configuration. In the future perhaps other mods will build support for the spawning system into their own mods, but we will also be exposing functionality using the MKX compatibility mod. At the moment there are 2 custom modifiers available. Both of these are only available if you have both MKX and Lycanite's Mobs.

* **mkultrax:set_subspecies** : This lets you control the subspecies of a lycanite's mob. It takes one argument: `subspecies_index` which is an integer.
* **mkultrax:ai_overide** : This feature is only available on a branch of lycanites at the moment so don't use it just yet, but we're working with Lycanite to make his mobs more in line with our AI behaviors. This allows you to completely override the targeting behavior of lycanites mobs. It takes one argument: `do_override`, which should be set to 'true'.

Here is an example of spawning a Beholder.
```
{
  "type": "mountainmobs:beholder",
  "name": "Test Beholder",
  "custom_modifiers": [
    {
      "setter": "mkultrax:set_subspecies",
      "subspecies_index": 1
    },
    {
      "setter": "mkultrax:ai_override",
      "do_override": true
    }
  ],
  "attributes": [
    "mkultra:lycanites_level",
    "mkultra:lycanites_aggro_range",
    "mkultra:lycanites_tiny_size"
  ],
  "ai_modifiers": [
    "mkultra:remove_lycanites_ai",
    "mkultra:add_lycanites_ai"
  ]
}
```

Custom modifiers always take a `setter` field which corresponds to the type of custom modifier. These will be exposed by various mods. In addition they can take any other valid json field and you will have to consult with the specific modifiers implementation to know for sure how to format it. The current 2 we have implemented are detailed above.

## Spawn Lists

MKSpawners use spawn lists somewhat similar to how vanilla spawners work, however these are also specced out in json, they look like:

```
{
  "options": [
    {
      "definition": "mkultra:skeletal_fire_knight",
      "weight": 10.0
    },
    {
      "definition": "mkultra:skeletal_cleric",
      "weight": 10.0
    }
  ]
}
```

The `options` field should contain an array of objects contained both a `definition` field that corresponds to the resource location for your mob definition, and the `weight` which will determine how likely that mob is to spawn (higher is more likely). 

## Mob Factions

The final organization unit is the `Mob Faction`. These organize mobs into intelligent groups like 'ranged mobs', 'healing mobs', 'melee mobs', 'bosses', or whatever, the groups themselves are entirely up to the creator of the faction. Factions server 2 purposes: 

* All mobs spawned from the same faction will consider each other allies and work together.
* This allows content creators to easily build out an intelligently organized content template that can still be randomized at generation time, built for use in tools like Recurrent Complex. 

A faction looks like:

```
{
  "groups": {
    "melee_grunts": [
      {
        "spawn_list": "mkultra:skeletal_grunts",
        "weight": 1.0
      }
    ],
    "melee_captains": [
      {
        "spawn_list": "mkultra:skeletal_skulkers",
        "weight": 1.0
      }
    ],
    "ranged_grunts": [
      {
        "spawn_list": "mkultra:skeletal_acolytes",
        "weight": 1.0
      },
      {
        "spawn_list": "mkultra:skeletal_archers",
        "weight": 1.0
      }
    ],
    "ranged_captain": [
      {
        "spawn_list": "mkultra:skeletal_mages",
        "weight": 1.0
      }
    ],
    "support_grunts": [
      {
        "spawn_list": "mkultra:skeletal_novices",
        "weight": 1.0
      }
    ],
    "support_captains": [
      {
        "spawn_list": "mkultra:skeletal_clerics",
        "weight": 1.0
      }
    ],
    "bosses": [
      {
        "spawn_list": "mkultra:skeletal_fire_knights",
        "weight": 1.0
      },
      {
        "spawn_list": "mkultra:skeletal_archons",
        "weight": 1.0
      }
    ]
  }
```

Like before, each individual object has a `weight` which corresponds to the chance that this option will be picked and now a `spawn_list` which corresponds to the resource location for that spawn list.

The top level field of `groups` should contain an object with keys of your choice corresponding to the mob groups you want to have show up on your spawners in-game gui. For instance in the above example a spawner with the `bosses` group would have an equal chance to pick either the `mkultra:skeletal_fire_knights` spawn list or the `mkultra:skeletal_archons` spawn list as its final list. When first placed down in creative mode the spawner would just know it was going to have a spawn list from the `bosses` group, it won't be until a player approaches it in survival mode that it locks into the final spawn. Mobs from only that spawn list will then spawn when players are in range.


# File Locations
You can either define your spawn configs inside the `config/mkultra/spawn` folder, in which case all of your definitions will have the `mkultra` Resource Location domain, or mods can actually define spawns as part of their static resources using `resources/assets/modid/spawn` in which case they will have the `modid` of the mod they are loaded under.