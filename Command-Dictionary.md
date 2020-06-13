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

* **diagnose \<target\>** - This allows the character the diagnose the current state of their body or another character's body. The Medicine skill is not a prerequisite to diagnose themselves, but it is a prerequisite to diagnose another character.
  * Aliases: **dia**, **check**, **diagnose me**, **diagnose self**, **diagnose**
  * The logic of the response is as follows:
    * Body Value = 3 - Character requires no healing and is just fine.
    * 1 <= Body Value <= 2 - Character is a bit bruised and could use some tending.
    * -3 <= Body Value <= 0 - Character is bleeding and needs medicine immediately.
    * -6 <= Body Value <= -4 - Character is dying and needs to be stabilized immediately.
    * Body Value < -6 - Character is dead.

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

* **setdesc = \<Text you want to describe your character\>** - Describe your character so that whenever another character takes a closer look at yours, they receive the text you set as your description.

* **smile** or **smile \<target\>** - Emote to the room that your character is smiling, or smiling at someone in particular.
  * Aliases: **smile at**, **grin**, **grin at**

* **pose \<Action that you want to perform\>** - Pose or "emote" something to the room that your character would do or is doing. Can be combined with saying something by describing an action and using quotes to describe what your character is saying during the action.

* **whisper \<target\> = \<Message you want to say\>** - Whispers a private message to another character or characters in the same location (room) as you.
  * To send the same message to multiple characters: **whisper \<target 1\>, \<target 2\>, ... = \<Message\>**

### Skill or Value Setters
These commands are available both in and out of Chargen. You may need to manually set these values during roleplay or combat. Each command details when you might need to use them.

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

* **setshield \<value\>** - You must equip a shield before you are able to defend with one. This command allows you to equip or unequip a shield.
  * Possible Values:
    * 0 - Unequips your character's shield.
    * 1 - Equips your character's shield.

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

* **settwohanded \<value\>** - You must equip a two-handed weapon before you are able to attack with one. This command allows you to equip or unequip a two-handed weapon. You will not be able to equip a bow if this is set to 1. **setmelee must also be set to 1 in order to use a two-handed weapon.**
  * Possible Values:
    * 0 - Unequips your character's two-handed weapon.
    * 1 - Equips your character's two-handed weapon.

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

* **setcleave \<target\>** - Sets level of the Cleave skill. You will be limited to this number during the course of play, or for the day.
  * Possible Values: 0, 1, 2, 3, 4, 5
  * When used, cleave deals 2 damage directly to the target's body, bypassing all of their AV score.
  * Can only be used with a two-handed weapon.

* **setdisarm \<level\>** - Sets level of the Disarm skill. You will be limited to this number during the course of play, or for the day.
  * Possible Values: 0, 1, 2, 3, 4, 5
  * When used, disarm sets your target's melee to 0, which means they will have to spend an action re-equipping their weapon.
  * Fails on targets with no weapon and on targets wielding bows or shields.

* **setmasterofarms \<value\>** - Sets your level of Master of Arms. This score is used in determining your attack roll in combat.
  * Possible Values:
    * 0 - A 1d6 is used for your attack roll
    * 1 - A 1d10 is used for your attack roll
    * 2 - 2d6 is used for your attack roll
    * 3 - 2d8 is used for your attack roll

* **setmedicine \<value\>** - Sets your level of Medicine.
  * Possible Values: 0, 1, 2, 3
  * Your level of medicine is equivalent to how many points of body you can restore during one round of combat.
  * Medicine can only be applied to characters who are in the Bleeding state (their body value is between 0 and -3).
  * Medicine can only heal a character up to body value 1.
  * Medicine does not heal the wounded state.

* **setperception \<value\>** - Sets your level of perception. This will automatically reveal secret information to you in rooms and on objects.
  * Possible Values: 0, 1, 2, 3

* **setresist \<value\>** - Sets level of the Resist skill. You will be limited to this number during the course of play, or for the day.
  * Possible Values: 0, 1, 2, 3, 4, 5
  * When used, resist adds one point to your total body value if you recently took damage to your body, or adds one point to your tough if you did not recently take damage to your body.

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
  * Stabilize can be applied to characters who are in the Bleeding **OR** Dying state (their body value is between 0 and -6).
  * Stabilize can only heal a character up to body value 1.
  * Stabilize does not heal the wounded state.

* **setwyldinghand \<level\>** - Sets your level of the wylding hand skill. This score is used in determining your attack roll in combat. This works the same as Master of Arms, but allows the character to use their fists, instead of a weapon.
  * Possible Values:
    * 0 - A 1d6 is used for your attack roll
    * 1 - A 1d10 is used for your attack roll
    * 2 - 2d6 is used for your attack roll
    * 3 - 2d8 is used for your attack roll

## Combat Commands

### Offensive Commands
* **cleave \<target\>** - If successful, deal 2 damage directly to the target's body, bypassing all of their AV score.
  * Can only be used when equipped with a two-handed weapon.

* **disarm \<target\>** - Set's your target's melee to 0. This means that they will need to spend one round re-equipping their weapon.
  * Fails on targets with no weapon.
  * Fails on targets with a bow or shield equipped.

* **shoot \<target\>** - If your character is equipped with a bow (see **setbow**), they can shoot another character or NPC. If successful, damage will be applied to the object that was struck.
  * Penalty to attack roll: -2
  * Damage: 1
  * Damage is applied directly to the body of the target, if the attack was successful.

* **stun \<target\>** - Prevents the target from taking any action during the next round.
  * Must be performed from the rear position of the target or coming out of stealth.
  * Attacking from the rear or stealthing are purely roleplay; there is no command to indicate you are doing one of these two things.

* **stagger \<target\>** - Applies a penalty of -2 to your attack, but if successful, deals 2 damage instead of 1.

* **strike \<target\>** - When your character is ready for combat (see **setmelee**), they can strike another character or NPC with a melee weapon or fists. If successful, damage will be applied to the target that was struck.
  * Aliases: **hit**, **slash**, **bash**, **punch**
  * Damage:
    * 1 if one-handed or using fists
    * 2 if two-handed
  * Damage is applied to the target first to their shield (if they have one equipped), then armor, then tough, then body.

* **sunder \<target\>** - Substracts your Master of Arms skill from the target's current AV score, and deals 2 damage to them.
  * Can only be used with a two-handed weapon.

### Defensive Commands
* **battlefieldcommander** - Emotes to the room that every character in the room can add 1 tough to their tough value.

* **disengage** - Emotes that your character is stepping away from combat and attempting to flee. A player can disengage as their action in combat, and then take no action on the next round.
  * They can still be attacked in both rounds, but if the character does not attack again, they can then flee the combat.

* **rally** - Emotes to the room that the characters in the room can ignore the fear effect.
  * Players that were affected by the fear can not take an action that round, but they can stop actively attempting to flee combat.

* **resist** - Resist either restores 1 point of body if you have recently taken body damage, or it adds 1 to your tough score if you have not recently taken body damage.

## Healing Commands
* **diagnose \<target\>** - This allows the character the diagnose the current state of their body or another character's body. The Medicine skill is not a prerequisite to diagnose themselves, but it is a prerequisite to diagnose another character.
  * Aliases: **dia**, **check**, **diagnose me**, **diagnose self**, **diagnose**
  * The logic of the response is as follows:
    * Body Value = 3 - Character requires no healing and is just fine.
    * 1 <= Body Value <= 2 - Character is a bit bruised and could use some tending.
    * -3 <= Body Value <= 0 - Character is bleeding and needs medicine immediately.
    * -6 <= Body Value <= -4 - Character is dying and needs to be stabilized immediately.
    * Body Value < -6 - Character is dead.

* **heal \<target\>** - This is the Chirurgeon ability. Target of the skill will have all of their body restored back to 3 and removes the wounded state.
  * Cannot be used during combat and requires roleplay.

* **medic \<target\>** - This is the Battlefield Medicine ability. Target of the skill gains one body point per use (or round) until they are at 3 body.
  * Can be applied to any character with a body value between 0 and 2.
  * Does not heal the wounded state.

* **medicine \<target\>** - Target of the skill gains one body point per use (or round) until they are at 1 body. 
  * Can be applied to any character in the Bleeding state (body value between -3 and 0), but not the dying state (body value between -6 and -4).
  * This ability will not allow the target to go over 1 body point. 
  * Does not heal the wounded state.

* **stabilize \<target\>** - Target of the skill gains one body point per use (or round) until they are at 1 body. 
  * Can be applied to any character in the Bleeding or Dying state (body value between -6 and 0).
  * This ability will not allow the target to go over 1 body point. 
  * Does not heal the wounded state.

***

### Previous Section
* [MUSH Combat](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat/)

### Next Section
* [Building Guide (Coming Soon)](https://github.com/spencermcghin/mush_test/wiki/Building-Guide/)