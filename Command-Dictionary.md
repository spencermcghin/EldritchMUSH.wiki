## Table of Contents
* [Home - What is Eldritch? What is a MUSH?](https://github.com/spencermcghin/mush_test/wiki/Home/)
* [Tools Needed, Connecting, and Logging In](https://github.com/spencermcghin/mush_test/wiki/Tools-Needed,-Connecting,-and-Logging-In)
* [MUSHing 101](https://github.com/spencermcghin/mush_test/wiki/MUSHing-101/)
* [Character Creation (Chargen)](https://github.com/spencermcghin/mush_test/wiki/Character-Creation/)
* [The World Beyond Chargen](https://github.com/spencermcghin/mush_test/wiki/The-World-Beyond-Chargen/)
* [MUSH Combat](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat/)
* [Command Dictionary](https://github.com/spencermcghin/mush_test/wiki/Command-Dictionary/) **(You are here)**
* [Building Guide (Coming Soon)](https://github.com/spencermcghin/mush_test/wiki/Building-Guide/)
* [FAQ](https://github.com/spencermcghin/mush_test/wiki/FAQ/)

## How to use this guide
Below, you will find a list of commands available to you during your adventures in the Eldritch MUSH.

Commands are denoted by the name of the command followed by the command options inside brackets **<>**. You should **not** type the brackets in the command line of the MUSH, only type the option you wish to apply to the command. 

For example, if you wish to equip your melee weapon, you would type `equip iron large weapon`. You would **not** type "equip <iron large weapon>".

Sometimes, a command has aliases. This means you can use any of the aliases to perform the same command. These aliases will be denoted as part of the command definition.

For example, a user can type "hit \<target\>", "punch \<target\>", "bash \<target\>", "strike \<target\>", or "slash \<target\>", and these will all perform the same exact action.

***

### In this section you will find:
* [General Character Commands](#general-character-commands)
  * [General Actions](#general-actions)
  * [Skill or Value Setters](#skill-or-value-setters)
* [Character Generation Commands](#character-generation-commands)
  * [Generalist Skills](#generalist-skills)
  * [Professions Skills](#professions-skills)
* [Combat Commands](#combat-commands)
  * [Equipment](#equipment)
  * [Offensive Commands](#offensive-commands)
  * [Defensive Commands](#defensive-commands)
* [Healing Commands](#healing-commands)

***

## General Character Commands
The following commands can be used by characters at any time, in any location.

### General Actions
* **charsheet** - View your character's full skill and status list.
  * Aliases: **sheet**, **char sheet**, **character sheet**, **view sheet**

* **charstatus** - View a brief summary of your character's combat status, including the status of your equipped weapons and armor.
  * Aliases: **status**, **char status**, **character status**, **view status**

* **diagnose \<target\>** - This allows the character the diagnose the current state of their body or another character's body. The Medicine skill is not a prerequisite to diagnose themselves, but it is a prerequisite to diagnose another character.
  * Aliases: **dia**, **check**, **diagnose me**, **diagnose self**, **diagnose**
  * The logic of the response is as follows:
    * Body Value = 3 - Character requires no healing and is just fine.
    * 1 <= Body Value <= 2 - Character is a bit bruised and could use some tending.
    * Body Value <= 0 - Character is bleeding and needs medicine immediately. Characters with the Resilience skill will be able to take 1 extra damage per level.
   
* **dice \<dice to roll\>** - Roll a dice of your choosing. 
  * Examples:
    * _dice 1d6_
    * _dice 1d6+4_

* **drop \<target\>** - Drop an object, if it is in your inventory.

* **equip\unequip \<item>\** - Equip or unequip an item. Note that many items such as weapons and armor, only give their benefit when equipped.

* **follow \<target\>** - Follow another character or NPC. Where this character moves, your character will immediately follow.
  * Aliases: **chase**
  * If you are following another character and move to another room away from that character, you will no longer be following them.
  * If you are in combat, you cannot follow another character.
  * If your body value is 0 or less, you cannot follow another character.

* **followstatus** - Prints out who you are following and/or who you are leading, if any.
  * Aliases: **follow status**, **followstat**, **follow stat**, **folstat**, **fol stat**

* **get (optional: \<qty\>) \<object\> from \<target\> or get \<object\>** - Pick up an object, if possible. Qty is used for resources or currency.
  * Chest and containers - Get items from chests and containers by specifying the container as the target.
  * Ex: `get 5 gold from chest`

* **give (optional: \<qty\>) \<object\> to <target\>** - Give an object to another character. Qty is used for resources or currency.
  * Ex: `give 5 gold to chest` `give 20 wood to Wil`

* **inv** - View your inventory, if you have picked up objects. Equipped items will be noted.

* **look** or **look \<target\>** - Look at a room, object, or character and receive a description about them.

* **page \<target\> = \<Message you want to say\>** - Sends a private message to another user, even if you are not in the same location as them.
  * Aliases: **tell**

* **say \<Text you want to say\>** - Speak to the room you are currently located in; say something that your character would say.

* **setdesc = \<Text you want to describe your character\>** - Describe your character so that whenever another character takes a closer look at yours, they receive the text you set as your description.

* **smile** or **smile \<target\>** - Emote to the room that your character is smiling, or smiling at someone in particular.
  * Aliases: **smile at**, **grin**, **grin at**

* **pose \<Action that you want to perform\>** - Pose or "emote" something to the room that your character would do or is doing. Can be combined with saying something by describing an action and using quotes to describe what your character is saying during the action.

* **unfollow \<target\>** - Unfollows another character or NPC, if you were following them.
  * Aliases: **stop following**, **stopfollowing**, **stop chasing**, **stopchasing**

* **unfollowforce \<target\>** - If you believe there is an error in the follow settings on your character, you can force unfollow another character. This essentially skips all the logic checks of the unfollow command. Please only use it as a last resort as needed.
  * Aliases: **unfollow force**, **unfollowhard**, **unfollow hard**, **unfollowreset**, **unfollow reset**

* **whisper \<target\> = \<Message you want to say\>** - Whispers a private message to another character or characters in the same location (room) as you.
  * To send the same message to multiple characters: **whisper \<target 1\>, \<target 2\>, ... = \<Message\>**

### Skill or Value Setters
These commands are available both in and out of Chargen. Each command details when you might need to use them.

* **setblacksmith \<value\>** - Sets the blacksmith level of your character. Used as a requirement in crafting blacksmith items. Referenced when using the `forge` command.
  * Possible Values: 0, 1, 2, 3, 4, 5

* **setartificer \<value\>** - Sets the artificer level of your character. Used as a requirement in crafting artificer items. Referenced when using the `craft` command.
  * Possible Values: 0, 1, 2, 3, 4, 5

* **setbowyer \<value\>** - Sets the bowyer level of your character. Used as a requirement in crafting bowyer items. Referenced when using the `craft` command.
  * Possible Values: 0, 1, 2, 3

* **setgunsmith \<value\>** - Sets the gunsmith level of your character. Used as a requirement in crafting gunsmith items. Referenced when using the `craft` command.
  * Possible Values: 0, 1, 2, 3

* **settough \<value\>** - Sets the tough level of your character. Used as a variable in determining total Armor Value.
  * Possible Values: 0, 1, 2, 3, 4, 5
  * Once lost, Tough can only be recovered by via the appropriate healing mechanism, or on a 12 hour cycle.

## Character Generation Commands
In addition to the general character commands seen above, the following commands can only be used in the character generation room, **Chargen**. Once the character has entered the game from this room, they can no longer use these commands.

### Generalist Skills
* **setarcher \<value\>** - Sets the archer skill for your character. This is a prerequisite to equipping a bow.
  * Possible Values: 0, 1

* **setarmorproficiency \<value\>** - Sets the armor proficiency attribute for your character. This is a prerequisite to equipping armor.

* **setarmorspecialist \<value\>** - Sets your Armor Specialist value.
  * Possible Values:
    * 0 - No additional point added to your AV total.
    * 1 - An additional point is added when calculating your AV total.

* **setcleave \<target\>** - Sets level of the Cleave skill. You will be limited to this number during the course of play, or for the day.
  * Possible Values: 0, 1, 2, 3, 4, 5
  * When used, cleave deals 2 damage directly to the target's body, bypassing all of their AV score.
  * Can only be used with a two-handed weapon.

* **setdisarm \<level\>** - Sets level of the Disarm skill. You will be limited to this number during the course of play, or for the day.
  * Possible Values: 0, 1, 2, 3, 4, 5
  * When used, disarm deals damage to your opponent based on your equipped weapon and their next turn will be skipped.
  * Will not succeed on a two-handed weapon, and your turn will be passed, so always be sure to `look` at your opponent before choosing your next attack!

* **setgunner \<level\>** - Sets the gunner attribute of your character. This is a prerequisite to equipping firearms.
  * Possible Values: 0, 1
  * Allows the use of firearms.

* **setmasterofarms \<value\>** - Sets your level of Master of Arms. This score is used in determining your attack roll in combat.
  * Possible Values:
    * 0 - 1d6 is used for your attack roll
    * 1 - 1d10 is used for your attack roll
    * 2 - 2d6 are used for your attack roll
    * 3 - 2d8 are used for your attack roll

* **setmedicine \<value\>** - Sets your level of Medicine.
  * Possible Values: 0, 1, 2, 3
  * Your level of medicine is equivalent to how many points of body you can restore during one round of combat.
  * Medicine can only be applied to characters who are in the Bleeding state (their body value is between 0 and -3 + resilience).
  * Medicine can only heal a character up to body value 1.
  * Medicine does not heal the Wounded state.

* **setmeleeweapons \value\>** - Sets the Melee Weapons attribute for your character. This is a prerequisite to equipping a melee weapon.
  * Possible Values: 0, 1

* **setperception \<value\>** - Sets your level of perception. This will automatically reveal secret information to you in rooms and on objects.
  * Possible Values: 0, 1, 2, 3

* **setresist \<value\>** - Sets level of the Resist skill. You will be limited to this number during the course of play, or for the day.
  * Possible Values: 0, 1, 2, 3, 4, 5
  * When used, resist adds one point to your total body value if you recently took damage to your body, or adds one point to your tough if you did not recently take damage to your body.

* **setresilience \<value\>** - Sets the level of your Resilience skill. You will be able to receive an extra hit point's worth of damage for every level of this skill, up to a maximum of 3.
  * Possible Values: 0, 1, 2, 3

* **setshields \value\>** - Sets the Shields attribute for your character.
  * Possible Values: 0, 1

* **setsniper \value\>** - Sets the Sniper attribute for your character.
  * Possible Values: 0, 1

* **setstagger \<value\>** - Sets level of the Stagger skill. You will be limited to this number during the course of play, or for the day.
  * Possible Values: 0, 1, 2, 3, 4, 5
  * When used, stagger applies a -2 penalty to your attack, but if the attack is successful, it deals 2 damage.

* **setstun \<value\>** - Sets level of the Stun skill. You will be limited to this number during the course of play, or for the day.
  * Possible Values: 0, 1, 2, 3, 4, 5
  * When used, stun makes the target unable to take any actions during the next round.
  * Stun must be performed from a rear position or when coming out of stealth. This is purely roleplay, as there is no command to indicate attacking from the rear or stealthing.

* **setsunder \<value\>** - Sets level of the Sunder skill. You will be limited to this number during the course of play, or for the day.
  * Possible Values: 0, 1, 2, 3, 4, 5
  * When used, sunder subtracts your master of arms skill from the target's current AV, and deals 2 damage to them.
  * Can only be used with a two-handed weapon.

* **settracking \<value\>** - Sets your level of Tracking. This will automatically reveal secret information to you in rooms and on objects.
  * Possible Values: 0, 1, 2, 3

### Professions Skills
* **setbattlefieldcommander \<value\>** - Sets your level of Battlefield Commander.
  * Possible Values: 0, 1, 2, 3
  * Battlefield Commander emotes that the power has been used and allows all characters in the room to add 1 tough to their current tough value.

* **setbattlefieldmedicine \<value\>** - Sets your level of Battlefield Medicine.
  * Possible Values: 0, 1
  * Battlefield Medicine can be used to heal a character 1 point of body per round of combat.
  * Can only be used on characters whose body level is between 0 and 2.
  * Battlefield Medicine does not heal the wounded state.

* **setchirurgeon \<value\>** - Sets your level of Chirurgeon.
  * Possible Values: 0, 1
  * Chirurgeon can be used to heal all of a character's body damage and remove the wounded state.
  * Cannot be used in combat and requires roleplay.

* **setrally \<value\>** - Sets your level of Rally.
  * Possible Values: 0, 1, 2, 3
  * Rally emotes that the power has been used and allows all characters in the room that they may ignore the fear effect.
  * Characters still cannot act during that round, but they may stop the process of fleeing from combat.

* **setstabilize \<value\>** - Sets your level of stabilize.
  * Possible Values: 0, 1, 2, 3
  * Your level of stabilize is equivalent to how many points of body you can restore during one round of combat.
  * Stabilize can be applied to characters who are in the Bleeding **OR** Dying state.
  * Stabilize can only heal a character up to body value 1.
  * Stabilize does not heal the wounded state.

* **setwyldinghand \<level\>** - Sets your level of the wylding hand skill. This score is used in determining your attack roll in combat. This works the same as Master of Arms, but allows the character to use their fists, instead of a weapon.
  * Possible Values:
    * 0 - A 1d6 is used for your attack roll
    * 1 - A 1d10 is used for your attack roll
    * 2 - 2d6 is used for your attack roll
    * 3 - 2d8 is used for your attack roll

## Combat Commands

### Equipment
* **equip \<item\> or unequip \<item\>** - Equips or unequips any number of weapon or armor items to your character. The item must be in the character's inventory in order to equip it. 
  * Equipped armor and weapons automatically add value to your Armor Value and Weapon Value, respectively. 
  * Shields - Grant a random chance to block.
  * Arrows - Equip a quiver with at least one arrow when shooting a bow.
  * Kits - Equip a kit in order to craft an item of the corresponding type.
  * Items - Grant their benefit as denoted on its corresponding card. Any item attributes that contribute resists or other daily skills, reset automatically, on a 12 hour cycle.

### Offensive Commands

* **cleave \<target\>** - If successful, deal 2 damage directly to the target's body, bypassing all of their AV score.
  * Can only be used when equipped with a two-handed weapon.

* **disarm \<target\>** - if successful, this attack deals damage according to your weapon type and the target's next turn will be skipped.
  * Fails on targets with no weapon.
  * Fails on targets with a two-handed weapon
 
* **shoot \<target\>** - If your character is equipped with a bow (`equip bow`), they can shoot another character or NPC. If successful, damage will be applied to the object that was struck.
  * Penalty to attack roll: -2
  * Damage: 1
  * Damage is applied directly to the body of the target, if the attack was successful.

* **stun \<target\>** - Prevents the target from taking any action during the next round.

* **stagger \<target\>** - Applies a penalty of -2 to your attack, but if successful, deals 2 damage instead of 1.

* **strike \<target\>** - When your character equips arms and armor, and is ready for combat, they can strike another character or NPC with a melee weapon or fists. If successful, damage will be applied to the target that was struck.
  * Aliases: **hit**, **slash**, **bash**, **punch**
  * Damage:
    * 1 if one-handed or using fists
    * 2 if two-handed
  * Damage is applied to the target first to their shield (if they have one equipped), then armor, then tough, then body.

* **sunder \<target\>** - Decrements one from a character's weapon or shield material value, as in the live system.
  * Can only be used with a two-handed weapon.

### Defensive Commands
* **battlefieldcommander** - Emotes to the room and all characters in the room will receive 1 tough.

* **disengage** - Emotes that your character is stepping away from combat and attempting to flee. A player can disengage as their action in combat, and then take no action on the next round.
  * They can still be attacked in both rounds, but if the character does not attack again, they can then flee the combat.

* **rally** - Emotes to the room that the characters in the room can ignore the fear effect.
  * Players that were affected by the fear can not take an action that round, but they can stop actively attempting to flee combat.

* **resist** - Resist either restores 1 point of body if you have recently taken body damage, or it adds 1 to your tough score if you have not recently taken body damage.

* **skip** - Skips your turn when in combat.

## Healing Commands
* **diagnose \<target\>** - This allows the character the diagnose the current state of their body or another character's body. The Medicine skill is not a prerequisite to diagnose themselves, but it is a prerequisite to diagnose another character.
  * Aliases: **dia**, **check**, **diagnose me**, **diagnose self**, **diagnose**
  * The logic of the response is as follows:
    * Body Value = 3 - Character requires no healing and is just fine.
    * 1 <= Body Value <= 2 - Character is a bit bruised and could use some tending.

* **heal \<target\>** - This functions as both the Medicine and Chirurgeon ability. The higher level of the appropriate skill is applied. Note that this skill requires the equipping and use of a Chirurgeon's kit.
  * In combat, you will only be able to apply a limited amount of healing per turn.

* **medic \<target\>** - This is the Battlefield Medicine ability. Target of the skill gains one body point per use (or round) until they are at 3 body.
  * Can be applied to any character with a body value between 0 and 2.
  * Does not heal the wounded state.

* **restore \<target\>** - This is the Chirurgery ability. 

***

### Previous Section
* [MUSH Combat](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat/)

### Next Section
* [Building Guide (Coming Soon)](https://github.com/spencermcghin/mush_test/wiki/Building-Guide/)