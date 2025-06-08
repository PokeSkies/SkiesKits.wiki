This guide explains creating and editing Kits

# Kits Options
These options are used to define the kit and its uses
> ```json
> {
>   "display_name": "Example Kit",
>   "permission": "skieskits.kit.example_kit",
>   "cooldown": 30,
>   "max_uses": 1,
>   "on_join": true,
>   "notifications": true,
>   "items": [],
>   "requirements": {},
>   "actions": {}
> }
> ```

### Display Name
The text used when referring to this kit in a displaying context. Defaults to the ID of the kit if not provided.
> ```json
> "display_name": "Example Kit"
> ```
### Permission
Set the permission required to claim this kit. Not defined or empty string will disable the permission requirement.
> ```json
> "permission": "skieskits.kit.example_kit"
> ```
### Cooldown
The time in seconds that the kit should be on cooldown after claiming. Not defined or a value of 0 or less will disable the cooldown requirement.
> ```json
> "cooldown": 30
> ```
### Max Uses
The maximum amount of times that this kit can be used per player. Not defined or a value of 0 or less will disable the uses requirement.
> ```json
> "max_uses": 1
> ```
### On Join
If enabled, an attempt to claim the kit for the user will happen on join, though the player must pass cooldown, permission, etc. requirements to receive the kit. Defaults to false if not defined.
> ```json
> "on_join": true
> ```
### Notifications
If disabled, the claim and requirement-related messages will not be displayed. It is most useful if you want to define custom actions. Defaults to true if not defined.
> ```json
> "notifications": true
> ```
### Items
Define the items that the kit gives when claimed successfully. See [Item](#item) for more information.
> ```json
> "items": [
>   {
>     "item": "minecraft:emerald",
>     "amount": 10,
>     "name": "<green>Special Emerald",
>     "lore": [
>       "<gray><italic>Useful!"
>     ]
>   },
>   {
>     "item": "minecraft:wood_sword",
>     "name": "<red>Starter Sword"
>   }
> ]
### Claim Requirements
Define requirements that must be met before a kit can be claimed. Optionally, [Actions](#actions) can be defined to execute when the requirements have failed or succeeded. See [Requirements](#requirements) for more information on requirements.
> ```json
> "requirements": {
>   "requirements": {
>     "click_requirement_1": {
>       "type": "PERMISSION",
>       "permission": "test.permission"
>     }
>   },
>   "deny_actions": {
>     "deny_action_1": {
>       "type": "MESSAGE",
>       "message": ["<red>You do not have permission!"]
>     }
>   },
>   "success_actions": {
>     "success_action_1": {
>       "type": "MESSAGE",
>       "message": ["<green>You do have permission!"]
>     }
>   }
> },
> ```
### Claim Actions
Define sets of actions that are executed depending on the claiming context. Each action can have [Requirements](#requirement) defined that must also succeed before each action is executed. See [Actions](#actions) for more information.
> ```json
> "actions": {
>   "claimed": {
>     "sound_1": {
>       "type": "PLAYSOUND",
>       "sound": "minecraft:entity.player.levelup"
>     }
>   },
>   "on_cooldown": {
>     "sound_1": {
>       "type": "PLAYSOUND",
>       "sound": "minecraft:block.lava.extinguish"
>     }
>   },
>   "no_permission": {
>     "sound_1": {
>       "type": "PLAYSOUND",
>       "sound": "minecraft:block.lava.extinguish"
>     }
>   },
>   "max_uses": {
>     "sound_1": {
>       "type": "PLAYSOUND",
>       "sound": "minecraft:block.lava.extinguish"
>     }
>   },
>   "failed_requirements": {
>     "sound_1": {
>       "type": "PLAYSOUND",
>       "sound": "minecraft:block.lava.extinguish"
>     }
>   }
> }

# Items
Items define what the kit contains.
> ```json
> "items": [
>   {
>     "item": "minecraft:emerald",
>     "amount": 10,
>     "name": "<green>Special Emerald",
>     "lore": [
>       "<gray>Example Line 1",
>       "<gray>Example Line 2"
>     ]
>   },
>   {
>     "item": "minecraft:wood_sword",
>     "name": "<red>Starter Sword"
>   }
> ]
> ```
### Item (required)
An item identifier (combination of `modid:itemid`). This can be any item, vanilla or modded. Unknown item stacks will default to `minecraft:air`.
> ```json
> "item": "minecraft:emerald"
> ```
### Amount
The amount of this item that should be displayed in each slot. Defaults to 1 if not provided.
> ```json
> "amount": 10
> ```
### Name
The name to override the item with. Defaults to the item's normal name if not provided. Uses [MiniMessage formatting](https://docs.advntr.dev/minimessage/format.html)!
> ```json
> "name": "<green>Special Emerald"
> ```
### Lore
A list of lore to override the item with. Defaults to an empty list if not provided. Uses [MiniMessage formatting](https://docs.advntr.dev/minimessage/format.html)!
> ```json
> "lore": [
>   "<gray>Example Line 1",
>   "<gray>Example Line 2"
> ]
> ```
### NBT
An NBT Compound that is set onto the item. This follows the same formatting as applying NBT to an item via `/give`. No additional NBT is applied if not provided.
> ```json
> "nbt": {
>   "minecraft:enchantments": {
>     "levels": {
>       "minecraft:sharpness": 3
>     }
>   },
>   "minecraft:hide_additional_tooltip": {}
> }
> ```

# Actions
Actions are a list of.. actions.. that are executed either when a kit claim is attempted (the action set used changes, see [Claim Actions](#claim-actions)), or if a Requirement has failed/succeeded, depending on where the actions are defined. A list of requirements can be defined that will be checked before the action can be ran. Each entry in each actions section must have a unique string identifier. See [Action Types](#action-types) for the types and additonal options. 
> ```json
> "<use_type>": {
>   "action_1": {
>     "type": "COMMAND_CONSOLE",
>     "click": "ANY",
>     "commands": ["give %player% diamond_sword 1"]
>   },
>   "action_2": {
>     "type": "MESSAGE",
>     "click": "ANY",
>     "message": ["<blue>You have received the Example Sword!"]
>   },
>   "action_3": {
>     "type": "COMMAND_CONSOLE",
>     "click": "ANY",
>     "commands": ["give %player% diamond 1"],
>     "requirements": {
>       "requirements": {
>         "type": "PERMISSION",
>         "permission": "test.permission"
>       }
>     }
>   }
> }
> ```
### Type (required)
The type of action that this entry is. Must be in full capitalization. A list of types can be found in [Action Types](#action-types).
> ```json
> "type": "MESSAGE"
> ```
### Requirements
Define when an action is allowed to execute using conditionals. All listed requirements must be met in order for the action to be ran. Optionally, [Actions](#actions) can be defined to execute when the requirements have failed or succeeded. See [Requirements](#requirements) for more information on requirements.
> ```json
> "requirements": {
>   "requirements": {
>     "click_requirement_1": {
>       "type": "PERMISSION",
>       "permission": "test.permission"
>     },
>   },
>   "deny_actions": {
>     "deny_action_1": {
>       "type": "MESSAGE",
>       "message": ["<red>You do not have permission!"]
>     }
>   },
>   "success_actions": {
>     "success_action_1": {
>       "type": "MESSAGE",
>       "message": ["<green>You do have permission!"]
>     }
>   }
> },
> ```
### Additional Options
Additional options are available depending on the type of action used. See [Action Types](#action-types) for each type's additional options.

## Action Types
| Identifier        | Description                               | Options                                                                      |
|-------------------|-------------------------------------------|------------------------------------------------------------------------------|
| MESSAGE           | Send a message to the player              | <pre>"message": [<br>  "\<message here\>"<br>]</pre><tr></tr>                |
| COMMAND_CONSOLE   | Run a command as the console              | <pre>"commands": [<br>  "\<command\>"<br>]</pre><tr></tr>                    |
| COMMAND_PLAYER    | Run a command as the player               | <pre>"commands": [<br>  "\<command\>"<br>]</pre><tr></tr>                    |
| BROADCAST         | Broadcast a message to all players        | <pre>"message": [<br>  "\<message here\>"<br>]</pre><tr></tr>                |
| PLAYSOUND         | Play a sound to the player                | <pre>"sound": "\<sound identifier\>",<br>"volume": "\<float 0.0-1.0\>",<br>"pitch": "\<float 0.0-1.0\>"</pre><tr></tr> |
| GIVE_XP           | Give XP to the player                     | <pre>"amount": "\<int\>",<br>"level": "\<true/false\>"</pre><tr></tr>        |
| CURRENCY_DEPOSIT  | Deposit currency from a player's account  | <pre>"amount": "\<amount\>",<br>"currency": "\<currency_id\>"</pre><tr></tr> |
| CURRENCY_WITHDRAW | Withdraw currency from a player's account | <pre>"amount": "\<amount\>",<br>"currency": "\<currency_id\>"</pre><tr></tr> |
| CURRENCY_SET      | Set the balance of a player's account     | <pre>"amount": "\<amount\>",<br>"currency": "\<currency_id\>"</pre><tr></tr> |
| ITEM_GIVE         | Give the player an item                   | <pre>"item": "\<item identifier\>",<br>"amount": "\<amount\>",<br>"nbt": {}</pre><tr></tr> |
| ITEM_TAKE         | Take an item from the player if possible. Strict will define if NBT needs to be exact | <pre>"item": "\<item identifier\>",<br>"amount": "\<amount\>",<br>"nbt": {},<br>"strict": false</pre><tr></tr> |


# Requirements
Requirements are a list of checks that must succeed for kit to be claimed or an Action to activate, depending on where it's used. A MAP of requirements must be listed that are checked when activated. A list of deny and success actions can then be defined that will activate when any requirement has failed or all have succeeded, respectively. Each entry in the requirements section must have a unique string identifier. See [Requirement Types](#requirement-types) for the types and additonal options. 
> ```json
> "requirements": {
>   "requirements": {
>     "click_requirement_1": {
>       "type": "PERMISSION",
>       "permission": "test.permission"
>     },
>   },
>   "deny_actions": {
>     "deny_action_1": {
>       "type": "MESSAGE",
>       "message": ["<red>You do not have permission!"]
>     }
>   },
>   "success_actions": {
>     "success_action_1": {
>       "type": "MESSAGE",
>       "message": ["<green>You do have permission!"]
>     }
>   }
> },
> ```
### Requirements
#### Type (required)
The type of action that this entry is. A list of types can be found in [Action Types](#action-types).
> ```json
> "type": "MESSAGE"
> ```
#### Comparison
The type of comparison that this requirement should do. The usage changes depending on the requirement used. See [Comparison Types](#comparison-types) for more information. Defaults to == (equals) if not provided.
> ```json
> "comparison": "=="
> ```
#### Additional Options
Additional options are available depending on the type of action used. See [Action Types](#action-types) for each type's additional options.

### Deny Actions
A MAP of actions that are performed when any requirement has failed. Each entry needs its unique string identifier. See [Actions](#actions) for more information.
> ```json
> "deny_actions": {
>   "deny_action_1": {
>     "type": "MESSAGE",
>     "message": ["<red>You do not have permission!"]
>   }
> },
> ```
### Success Actions
A MAP of actions that are performed when all requirements has succeeded. Each entry needs its unique string identifier. See [Actions](#actions) for more information.
> ```json
> "success_actions": {
>   "success_action_1": {
>     "type": "MESSAGE",
>     "message": ["<green>You do have permission!"]
>   }
> },
> ```

## Requirement Types
| Identifier      | Description                                   | Options                                                                                    |
|-----------------|-----------------------------------------------|--------------------------------------------------------------------------------------------|
| PERMISSION      | Check if the player has a permission          | <pre>"permission": "\<permission.node\>"</pre><tr></tr> |
| ITEM            | Check if the player has an item. Strict will define if NBT needs to be exact | <pre>"item": "\<item identifier\>",<br>"amount": "\<amount\>",<br>"nbt": {},<br>"strict": false</pre><tr></tr> |
| CURRENCY        | Check if the player has an amount of currency | <pre>"amount": "\<amount\>",<br>"currency": "\<currency_id\>"</pre><tr></tr> |
| PLACEHOLDER     | An input string will be parsed and checked against an output string. Strict will define if capitalization needs to be exact | <pre>"input": "\<string\>",<br>"output": "\<string\>",<br>"strict": false</pre><tr></tr> |
| JAVASCRIPT      | An expression string will be parsed and then evaluated by the GraalVM JavaScript engine. The expression should return a boolean value | <pre>"expression": "\<string\>"</pre><tr></tr> |
| DIMENSION       | Check if the player is in a dimension | <pre>"id": "\<mod:id\>"</pre><tr></tr> |
| PLAN_PLAYTIME   | Check the player's playtime. Requires the Plan mod. | <pre>"time": "\<seconds\>"</pre><tr></tr> |

## Comparison Types
| Identifier | PERMISSION                  | ITEM/CURRENCY                           |
|------------|-----------------------------|-----------------------------------------|
| ==         | Has the Permission          | Has exactly `"amount"`                  |
| !=         | Doesn't have the Permission | Does not have exactly `"amount"`        |
| >          |                             | Has greater than `"amount"`             |
| <          |                             | Has less than `"amount"`                |
| >=         |                             | Has greater than or equal to `"amount"` |
| <=         |                             | Has less than or equal to `"amount"`    |