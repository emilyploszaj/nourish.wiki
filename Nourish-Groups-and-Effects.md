Nourish's food groups and effects are completely customizable using its config file. An example of the default config can be found [here](https://github.com/emilyalexandra/nourish/blob/master/src/main/resources/config.json). This file should be a great starting point if you're used to using json configuration. The values will be explained below.

### Groups
Nourish groups are stored in the `groups` field of the root object. This is an array of objects that define the attributes of a group.

| Field | Description |
| --- | --- |
| `name` | The internal name to use for the group, it is also the name used for its tag file. Every group should have a unique name, display name is registered in the lang file |
| `default_value` | The default value, from `0.0` to `1.0` that a nutrient starts at when a player spawns |
| `decay` | How fast the nutrient decays. `0.1` is about "normal" based on the default configuration |
| `multiplier` | The multiplier that gets applied to food values before it is added to a nutrient, a value of `2.0` will double the amount this nutrient fills up when a player eats a food with it |
| `color` | A six digit hexadecimal color code (note: without the `#`) that is used to display the nutrient's bar in the Nourish GUI |
| `secondary` | A non-required value that defaults to `false`. Secondary groups are displayed under the "Secondary" header in the Nourish GUI, and the default config uses this to signify that the `sweets` group should not be kept high like the other groups, though this usage is arbitrary and can be used to signify an arbitrary meaning. The secondary header's display text can even be modified in the lang file as `nourish.gui.secondary` |
| `description` | A non-required value that defaults to `false`. Setting this to `true` will enable showing a description when the group's bar is hovered in the Nourish GUI. A description is pulled from the lang tag `nourish.group.description.[name]` |

Here is the default group configuration for the `carbohydrates` group as an example:
```json
{
    "name": "carbohydrates",
    "default_value": 0.8,
    "decay": 0.12,
    "multiplier": 1.0,
    "color": "d9b05f"
}
```

Display name for a group is registered in lang files, the default ones are listed [here](https://github.com/emilyalexandra/nourish/blob/master/src/main/resources/assets/nourish/lang/en_us.json).

The format is `nourish.group.[name]`

### Effects
Nourish effects are stored in the `effects` field of the root object. An effect contains two fields: a list of `conditions`, a list of `status_effects`, and a list of `attributes`.

Conditions provide a list of nutrients whose values are averaged and compared against a provided range of valid values. All conditions of an effect must pass for an effect to apply. A condition's values are below:

| Name | Description |
| --- | --- |
| `groups` | A list of nutrients to average for this condition |
| `above` | A value `0.0` to `1.0` to test for being above or equal to, not required if `below` is present |
| `below` | A value `0.0` to `1.0` to test for being below, not required if `above` is present |

Status effects provide a type of "potion" effect to apply if all of the conditions of the object are met. A status effect's values are below:

| Name | Description |
| --- | --- |
| `status` | The name of the status effect |
| `level` | The level of the effect to apply (note: `0` is used for level 1 of a status effect in Minecraft, so passing `"level": 1` for a status would result in it being level 2 in game |

Attributes provide a player entity attributes if all of the conditions of the object are met. An attribute's values are below:

| Name | Description |
| --- | --- |
| `name` | An id of the attribute, such as `minecraft:generic.max_health` |
| `operation` | The operation to apply, either `addition`, `multiply_base`, or `multiply_total` |
| `amount` | The value to apply with the operation |

Here is an example using the default config of an effect that triggers when the average of the 5 main food groups falls below 40% full, giving the player weakness 1 and mining fatigue 1, and removing a single heart from their max health:
```json
{
    "conditions": [
        {
            "groups": [
                "carbohydrates",
                "fruit",
                "vegetables",
                "protein",
                "fats"
            ],
            "below": 0.4
        }
    ],
    "status_effects": [
        {
            "status": "weakness",
            "level": 0
        },
        {
            "status": "mining_fatigue",
            "level": 0
        }
    ],
    "attributes": [
        {
            "name": "generic.max_health",
            "operation": "addition",
            "amount": -2.0
        }
    ]
}
```

### Profiles
As of 1.3.0, Nourish supports alternate nutrient profiles for more complex modpacks. In the root `nourish.json` config file, profiles are read from the array `profiles`. Each object is the same as the base file, with a `groups` and `effects` array, as well as an additional `name` field, which will be used as the profile's identifier. A player can switch profiles by running `/nourish profile [name]`, or, but having the command run *on* them, such as `/execute as @a run nourish profile [name]`.