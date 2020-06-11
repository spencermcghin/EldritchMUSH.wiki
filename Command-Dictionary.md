## Table of Contents
* [Home - What is Eldritch? What is a MUSH?](https://github.com/spencermcghin/mush_test/wiki/Home/)
* [Tools Needed, Connecting, and Logging In](https://github.com/spencermcghin/mush_test/wiki/Tools-Needed,-Connecting,-and-Logging-In)
* [MUSHing 101](https://github.com/spencermcghin/mush_test/wiki/MUSHing-101/)
* [Character Creation (Chargen)](https://github.com/spencermcghin/mush_test/wiki/Character-Creation/)
* [The World Beyond Chargen](https://github.com/spencermcghin/mush_test/wiki/The-World-Beyond-Chargen/)
* [MUSH Combat](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat/)
* [Command Dictionary (In Progress)](https://github.com/spencermcghin/mush_test/wiki/Command-Dictionary/) **(You are here)**
* [Building Guide (Coming Soon)](https://github.com/spencermcghin/mush_test/wiki/Building-Guide/)
* [FAQ](https://github.com/spencermcghin/mush_test/wiki/FAQ/)

## How to use this guide
Below, you will find a list of commands available to you during your adventures in the Eldritch MUSH.

Commands are denoted by the name of the command followed by the command options inside brackets **<>**. You should not type the brackets in the command line of the MUSH, only type the option you wish to apply to the command. 

For example, if you wish to equip your melee weapon, you would type "setmelee 1" and hit enter. You would **not** type "setmelee <1>".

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
  * [Offensive Commands](#offensive-commands)
  * [Defensive Commands](#defensive-commands)
* [Healing Commands](#healing-commands)

***

## General Character Commands
The following commands can be used by characters at any time, in any location.

### General Actions
* **charsheet** - View your character's full skill and status list.
  * Aliases: **sheet**, **char sheet**, **character sheet**, **view sheet**

* **charstatus** - View a brief summary of your character's combat status.
  * Aliases: **status**, **char status**, **character status**, **view status**

* **dice \<dice to roll\>** - Roll a dice of your choosing. 
  * Examples:
    * _dice 1d6_
    * _dice 1d6+4_

* **drop \<target\>** - Drop an object, if it is in your inventory.

* **get \<target\>** - Pick up an object, if possible.

* **give \<object\> \<target\>** - Give an object to another character.

* **inv** - View your inventory, if you have picked up objects.

* **look** or **look \<target\>** - Look at a room, object, or character and receive a description about them.

* **page \<target\> = \<Message you want to say\>** - Sends a private message to another user, even if you are not in the same location as them.
  * Aliases: **tell**

* **push button** - If you are in a room with an ornate wooden box, you can push the button on the box and something will happen.
  * Aliases: **push**, **button**, **press button**

* **say \<Text you want to say\>** - Speak to the room you are currently located in; say something that your character would say.

* **smile** or **smile \<target\>** - Emote to the room that your character is smiling, or smiling at someone in particular.
  * Aliases: **smile at**, **grin**, **grin at**

* **pose \<Action that you want to perform\>** - Pose or "emote" something to the room that your character would do or is doing. Can be combined with saying something by describing an action and using quotes to describe what your character is saying during the action.

* **whisper \<target\> = \<Message you want to say\>** - Whispers a private message to another character or characters in the same location (room) as you.
  * To send the same message to multiple characters: **whisper \<target 1\>, \<target 2\>, ... = \<Message\>**

### Skill or Value Setters

* **setarmorvalue \<value\>** - Sets level of the armor your character wears. This is used to determine how many points it adds to your total Armor Value.
  * Possible Values: 0 - 8, dependent on the type of armor your character wears.
  * If damaged, your armor can be taken to a blacksmith. Blacksmith repair is purely roleplay, but once complete, you may use this command to restore your armor value.

* **setbody \<value\>** - Sets the body value of your character. All characters start with body 3 by default.
  * Possible Values: Between -6 and 3
  * Note that bow and cleave attacks will be applied directly to your character's body.
  * Body value can be recovered by being healed.
  * In our round based combat, you may be asked by the DM to set your body value manually using this command. In other cases, such as being subject to a "strike", your body value will be automatically re-calculated.

* **setbow \<value\>** - You must equip a bow before you are able to use the shoot command. This command allows you to equip or unequip a bow. You will not be able to equip a melee weapon if this is set to 1.
  * Possible Values:  
    * 0 - Unequips your bow.
    * 1 - Equips your bow.

* **setmelee \<value\>** - You must equip a weapon/fists before you are able to attack. This command allows you to equip or unequip a melee weapon. You will not be able to equip a bow if this is set to 1.
  * Possible Values:
    * 0 - Unequips your character's weapon or lowers their fists.
    * 1 - Equips your character's weapon or raises their fists.

* **setshieldvalue \<value\>** - Sets the shield value of your shield. This is used to determine how many points it adds to your total Armor Value.
  * Possible Values:
    * 0 - Sets a shield value of 0 to your character. This equates to your character not having a shield to use.
    * 1 - Sets a shield value of 1 to your character. This equates to a level 0 (Iron) shield.
    * 2 - Sets a shield value of 2 to your character. This equates to a level 1 (Hardened Iron) shield.
    * 3 - Sets a shield value of 3 to your character. This equates to a level 2 (Steel) shield.
    * 4 - Sets a shield value of 4 to your character. This equates to a level 3 (Masterwork) shield.
  * If damaged, your shield can be taken to a blacksmith. Blacksmith repair is purely roleplay, but once complete, you may use this command to restore your shield value.

* **settough \<value\>** - Sets the tough level of your character. Used as a variable in determining total Armor Value.
  * Possible Values: 0, 1, 2, 3, 4, 5
  * Once lost, Tough can only be recovered by use of the Rally or Battlefield Commander skills. If you are in a room in which another character uses one of these two skills, you will be prompted to manually update your tough value using this command.

* **setweaponvalue \<value\>** - 
  * Possible Values:  
    * 0 - Sets a weapon value of 0 to your character. This equates to your character using their fists.
    * 1 - Sets a weapon value of 1 to your character. This equates to a level 0 (Iron) melee weapon (one-handed or two-handed) or a level 0 bow.
    * 2 - Sets a weapon value of 2 to your character. This equates to a level 1 (Hardened Iron) melee weapon (one-handed or two-handed) or a level 1 bow.
    * 3 - Sets a weapon value of 3 to your character. This equates to a level 2 (Steel) melee weapon (one-handed or two-handed) or a level 2 bow.
    * 4 - Sets a weapon value of 4 to your character. This equates to a level 3 (Masterwork) melee weapon (one-handed or two-handed) or a level 3 bow.

## Character Generation Commands
In addition to the general character commands seen above, the following commands can only be used in the character generation room, **Chargen**. Once the character has entered the game from this room, they can no longer use these commands.

### Generalist Skills
* **setarmorspecialist \<value\>** - Sets your Armor Specialist value.
  * Possible Values:
    * 0 - No additional point added to your AV total.
    * 1 - An additional point is added when calculating your AV total.

* **setmasterofarms \<value\>** - Sets your level of Master of Arms. This score is used in determining your attack roll in combat.
  * Possible Values:
    * 0 - A 1d6 is used for your attack roll
    * 1 - A 1d10 is used for your attack roll
    * 2 - 2d6 is used for your attack roll
    * 3 - 2d8 is used for your attack roll

* **setmedicine \<value\>** - Sets your level of Medicine.
  * Possible Values: 0, 1, 2, 3
  * Your level of medicine is equivalent to how many points of body you can restore during one round of combat.
  * Medicine can only be applied to characters who are in the Bleeding state (their body value is between 0 and -2).
  * Medicine can only heal a character up to body value 1.
  * Medicine does not heal the wounded state.

* **setperception \<value\>** - Sets your level of perception. This will automatically reveal secret information to you in rooms and on objects.
  * Possible Values: 0, 1, 2, 3

* **settracking \<value\>** - Sets your level of Tracking. This will automatically reveal secret information to you in rooms and on objects.
  * Possible Values: 0, 1, 2, 3

* **setresist \<value\>** - Sets level of the Resist skill. You will be limited to this number during the course of play, or for the day. Resist adds one point to your total body value and negates the effects of an active martial skill. Do not need to roll for hit success using this attack.
  * Possible Values: 0, 1, 2, 3, 4, 5

* **setdisarm \<level\>** - Sets level of the disarm skill. You will be limited to this number during the course of play, or for the day. Resist adds one point to your total body value and may make your opponent lose their turn next round.

### Professions Skills

* **setstabilize \<value\>** - Sets your level of stabilize.
  * Possible Values: 0, 1, 2, 3
  * Your level of stabilize is equivalent to how many points of body you can restore during one round of combat.
  * Stabilize can be applied to characters who are in the Bleeding **OR** Dying state (their body value is between 0 and -6).
  * Stabilize can only heal a character up to body value 1.
  * Stabilize does not heal the wounded state.

* **setwyldinghand \<level\>** - Sets level of the wylding hand skill. This score is used to determine your attack score in game when in combat.

## Combat Commands

### Offensive Commands
* **shoot \<target\>** - If your character is equipped with a bow (see **setbow**), they can shoot another characer or NPC. A die roll is performed to determine whether or not the shot was successful. If successful, damage will be applied to the object that was struck.
  * Penalty to attack roll: -2
  * Damage: 1
  * Damage is applied directly to the body of the target, if the attack was successful.

* **strike \<target\>** - When your character is ready for combat (see **setmelee**), they can strike another character or NPC with a melee weapon or fists. Striking is a basic hit and a die roll is performed to determine whether or not the hit was successful. If successful, damage will be applied to the target that was struck.
  * Aliases: **hit**, **slash**, **bash**, **punch**
  * Damage:
    * 1 if one-handed or using fists
    * 2 if two-handed
  * Damage is applied to the target first to their shield (if they have one equipped), then armor, then tough, then body.

### Defensive Commands

## Healing Commands

* **medicine <target>** - Target of the skill gains one body point per use until they are at 1 body. This ability will not allow the target to go over 1 body point. Note that using this effect will set the weakness condition on the target. Only works while target's body between -3 and 0.

* **stabilize <target>** - Target of the skill gains one body point per use until they are at 1 body. This ability will not allow the target to go over 1 body point. Note that using this effect will set the weakness condition on the target. Only works while target's body between -6 and 0. A character is considered dead after dropping below -6 body.

### 