## Table of Contents
* [Home - What is Eldritch? What is a MUSH?](https://github.com/spencermcghin/mush_test/wiki/Home/)
* [Tools Needed, Connecting, and Logging In](https://github.com/spencermcghin/mush_test/wiki/Tools-Needed,-Connecting,-and-Logging-In/)
* [MUSHing 101](https://github.com/spencermcghin/mush_test/wiki/MUSHing-101/)
* [Character Creation (Chargen)](https://github.com/spencermcghin/mush_test/wiki/Character-Creation/)
* [The World Beyond Chargen](https://github.com/spencermcghin/mush_test/wiki/The-World-Beyond-Chargen/)
* [MUSH Combat](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat/) **(You are here)**
* [Command Dictionary](https://github.com/spencermcghin/mush_test/wiki/Command-Dictionary/)
* [Building Guide (Coming Soon)](https://github.com/spencermcghin/mush_test/wiki/Building-Guide/)
* [FAQ](https://github.com/spencermcghin/mush_test/wiki/FAQ/)

***

## NOTE: This page is now largely outdated, due to an upgrade we did to the combat system. The system now runs automatically, without the need for the DM to organize rounds. Basically, combat still works the same, but is automated. You should still read this page, but take note of the changes below. We did not have time to update this page before the 8/15/2020 event, so here is the TLDR of what changed.

* The following commands are now obsolete and will no longer be used:
  * **setmelee**
  * **setweaponvalue**
  * **setarmorvalue**
  * **setshield**
  * **settwohanded**
* Note that **setbow** is still valid and should be used if your character uses a bow.
* Items are now available to be used in game. In order to equip armor or weapons to your character, you use the following command:
  * **equip \<item\>**
  * The item must be in your character's inventory.
  * Your armor and weapon values will be automatically calculated based on what you have equipped.

### In this section you will find:
* [Combat Basics](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#combat-basics)
  * [Armor Value (AV)](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#armor-value-av)
  * [Weapons and How Attacking Works](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#weapons-and-how-attacking-works)
  * [Determining a Hit](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#determining-a-hit)
  * [Basic Attack Commands](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#basic-attack-commands)
  * [Special Attack Commands](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#special-attack-commands)
  * [Defensive Commands](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#defensive-commands)
* [Taking Damage](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#taking-damage)
  * [Bleeding](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#bleeding)
  * [Dying](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#dying)
  * [Death](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#death)
  * [Attacking Bleeding and Dying Characters](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#attacking-bleeding-and-dying-characters)
  * [Wounded State](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#wounded-state)
* [Healing Wounds](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#healing-wounds)
* [Skill Resets](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#skill-resets)
* [Rolling Dice](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat#rolling-dice)

***

## Combat Basics

### Armor Value (AV)
The Eldritch MUSH uses Armor Value, or AV, just like the live LARP.  AV consists of your Armor, Tough, Armor Specialist, and Shield values. These values will fluctuate in combat as you are hit by threats.

In Chargen you will set your Armor, your Armor Specialist, your Shield Value, and your Tough. The following is an example of how a character might be set up in the MUSH.

A character has Hardened Iron Plate Mail, a Hardened Iron Shield, Tough 2, and Armor Specialist.

In Chargen, you would type:

> setarmorvalue 6

> settough 2

> setshieldvalue 2

> setarmorspecialist 1

The character's total AV, undamaged, is 6+2+2+1, or 11. 

In the MUSH, you don’t have to worry about manipulating any of those values or even calculating them yourself. As you are struck in combat, the system will remove your AV, and as you are healed the system will restore your AV. 

That being said, all of the following commands are available to players to use **outside** of Chargen:

**setweaponvalue** - Sets your Weapon level score between 0 and 4.

**setarmorvalue** - Sets your Armor score. This varies on the quality of your armor.

**settough** - Sets your Tough score between 0 and 5. 

**setshieldvalue** - Sets your Shield score. This varies on the quality of your shield.

To read about these commands in more detail, visit the [Character Creation (Chargen)](https://github.com/spencermcghin/mush_test/wiki/Character-Creation/) section or the [Command Dictionary](https://github.com/spencermcghin/mush_test/wiki/Command-Dictionary/).

An example of when you might setarmorvalue or setshieldvalue outside of combat is if a blacksmith mends your armor or shield. You may use setweaponvalue if you change weapons; for instance, changing from an iron weapon to a hardened iron weapon.

### Weapons and How Attacking Works
In order to use a weapon, you must first pick up or "equip" your weapon or bow. Similarly, in order to have a shield count towards your AV, you must also equip it. Those commands are easy and you can toggle back and forth as much as you’d like in the game. A value of 1 means you have the item equipped, 0 means you do not.

**setshield**
* Possible Values: 0, 1
* Equips or unequips your shield.

**setmelee**
* Possible Values: 0, 1
* Equips or unequips a one-handed melee weapon **_OR_** equips or unequips your fists, if your weapon value is set to 0. 

**settwohanded**
* Possible Values: 0, 1
* Equips or unequips a two-handed melee weapon.

**setbow**
* Possible Values: 0, 1
* Equips or unequips a bow.

**A couple of basic combat rules:**
* You cannot wield a melee weapon and a bow at the same time. 
* You cannot wield a shield and a two handed weapon at the same time.
* Two handed weapons do 2 AV damage. All other weapons do 1.
* Only two handed weapons can use cleave and sunder.
* You can setmelee, setbow, or setshield but it takes your action for the round.

**Combat on Eldritch MUSH works in rounds. During a round, a character can:**

* Equip or unequip a weapon or their fists.
* Disengage from combat and attempt to flee.
* Attack one target with any valid attack once with either a two handed or one handed weapon.
* Attack one target with a basic strike twice, if they wield two, one-handed weapons and no shield. 
  * Note: Double wielding two one-handed weapons is indicated by roleplay only. There is no command to indicate that your character is double-wielding; if you say they are, then they are.
* Shoot one target with a bow once.

### Determining a Hit
When you attack a target, a dice roll is made on your behalf based on your Master of Arms skill. You further augment your chances to hit by having a better weapon. The weapon bonus from your weapon value is added to the roll per the chart below.

**Master of Arms**
* Level 0: 1d6
* Level 1: 1d10
* Level 2: 2d6
* Level 3: 2d8

**Weapon Bonus**
* Fists or No Weapon: 0
* Iron Weapon: +2
* Hardened Iron Weapon: +4
* Steel Weapon: +6
* Masterwork Weapon: +8

When you roll your attack you do so against the target’s current AV. As they take hits, that AV is reduced and the target becomes easier to hit. An example of a combat strike is below:

> Ser Targus wields his Hardened Iron Longsword at his hated foe, the Black Knight, who has an AV of 10. Targus has Level 2 Master of Arms, so he rolls 2d6 and then adds +2 to his roll because he has a hardened iron sword. He rolls a 10 and strikes the Black Knight reducing his AV by 1. The next time Targus rolls to attack, he rolls dice against AV 9 instead of 10.

Again, all of these dice rolls are automatically calculated for you, based on the values you set during Chargen.

### Basic Attack Commands
The syntax on all basic attacks is the following.

**_\<command\> \<target\>_**

**strike \<target\>**
* Executes a basic strike, or hit, on the target. 
* This can deal 1 or 2 damage depending on the weapon (one-handed or two-handed). 

**shoot \<target\>**
* Fires a bow at the target. 
* All "shoot" rolls take a -2 penalty and do 1 damage. This damage, however, bypasses all AV values and is directly applied to a character’s body.

### Special Attack Commands

The syntax on all special attacks is the following.

**_\<command\> \<target\>_**

**Note:** All special attacks can only be used a number of times equal to your skill. Once you attack with the special attack, the skill is reduced, regardless of a hit or miss with the attack.

**cleave \<target\>**
* Cleave can only be used by two-handed weapons.
* If it hits, it deals 2 damage directly to the target’s body, bypassing all of their AV score.

**disarm \<target\>**
* Disarm sets your target’s melee to 0. 
* This means during the next round they will have to spend an action performing a setmelee command to re-equip it. 
* This attack will fail on targets with no weapon equipped. 
* This attack will not work on bows or shields but will work on one- and two-handed weapons.

**stun \<target\>**
* A successful stun will make it so that the target is unable to take any actions next turn. 
* A stun must be performed from a rear position on the target or coming out of stealth. There are no commands to indicate positioning or stealth, so this is roleplay only. If you say your character is coming out of stealth or attacking from the rear, then they are.

**stagger \<target\>**
* A stagger roll takes a -2 penalty to hit with your attack dice, but deals 2 damage if successful.

**sunder \<target\>**
* A stun attack subtracts your Master of Arms skill from the target’s current AV score and deals 2 damage to them. 
* This attack can only be used with a two-handed weapon.

### Defensive Commands
**resist**
* Resist will either:
  * Restore 1 point to your Body score, if you have recently taken body damage 
  * Or, if you have taken no body damage, will add one to your Tough score. 
* This can only be used once per round.

**battlefieldcommander**
* This command will emote for all players who can see it to add 1 to their tough score. They will need to know what their current tough score is, then set it directly. For example, if they currently have Tough 2, they will use the command **_settough 3_**.

**rally**
* Rally is just an emote that indicates the power has been used. 
* All players within earshot of the emote will have their fear broken that round. 
* Players affected by fear still cannot act that round but they stop the process of fleeing from combat.

**disengage**
* Disengage is an emote a player can use to break free from combat and flee. 
* A player can disengage as their action and then take no action the next round. 
* They can still be attacked in both rounds but if they do not attack again the character can flee the combat.

## Taking Damage
Characters start taking AV damage whenever they are hit. As they take AV damage, they become easier to hit. AV takes into account all of a character’s Armor, Tough, and Shield defenses. This includes any Armor Specialist stats. During this time, the character suffers no ill effects.

Once a character has reached 0 AV, they start taking body damage. Every character has 3 body damage. For each body damage taken, the character takes a cumulative -1 to their attack roll. In addition, anytime a character takes body damage, a hit location is randomly determined in the attack. Hit locations are both arms, both legs, and torso. If a character takes damage to any hit location, they are expected to roleplay the appropriate action. For instance if both legs are taken out the character can’t walk. If a sword arm is taken out they can’t wield a sword.

If a character is struck in the torso, even if the character has body points remaining, they are instantly dropped into the bleeding state.

### Bleeding 

Once a character has reached 0 body, they are now in the bleeding state. Each round the character will lose 1 additional body point until they reach -3 body, at which point they will be dying.

A bleeding character falls to the ground and cannot move beyond their immediate area. They also cannot use any active martial skills and can only hobble about - not being able to run.

### Dying

Once a character is below -3 body, they are dying. They will continue to lose -1 body per round until they reach -6, at which point, if they are not healed, the character will die on the next round.

Characters who are dying can take no actions and must lie there, relying on their allies to help.

### Death

Once a character has gone below -6 body, that character is considered to be dead. Only powers which may restore a character to life are capable of being used on them at this point in the game.

### Attacking Bleeding and Dying Characters
Characters who are bleeding and dying can continue to be attacked, which, if they sustain damage, will push them down the death track a lot faster. Bleeding characters can defend themselves (suffering all penalties to attack) for as long as they are bleeding. Characters in bleeding suffer -1 to attack for every point of damage below 3. So a character at -2 body would have a -5 penalty to attack. 

### Wounded State
Any character who has been in the bleeding or dying state, but been restored, returns with the wounded effect, which means they can only walk (not run) and can use no active martial skills. If their body is below 3, remember they may also still be suffering from some attack penalties as well.

## Healing Wounds
Healing wounds consumes an action, just like attacking. General rules for healing are:

* Healing takes a character’s full action to perform.
* The character can only heal while they are not being actively attacked by something.
* Healing takes no uses or charges, but does take "time" in rounds.
* Battlefield Medicine, Stabilize, and Medicine can all be used in combat.
* Chirurgery can only be used out of combat and requires a scene of roleplaying the healing.
* Characters who are healing can only attend one character with their skills at time.
* While a character is being healed, they no longer lose -1 body per round.
* If the healing is interrupted, the body loss begins again if the character is 0 body or less.
* Once a character is at 1 body, they cannot be healed further except with battlefield medicine.
* Medicine and Stabilize can only bring a character to 1 body, maximum.

Most healing commands take the form of the following.

**_\<command\> \<target\>_**

**medicine \<target\>**
* This skill can be applied to anyone who is in the bleeding state and heals 1 body per level per round of the attending physician. 
* This skill will not work on anyone who is dying. This skill will place a character at 1 body maximum but will heal no more damage and will not remove the Wounded state.

**stabilize \<target\>**
* This skill can be applied to anyone in the bleeding or dying state and heals 1 body per level per round of the attending physician. 
* This skill will place a character at 1 body maximum but will heal no more damage and will not remove the Wounded state.

**medic \<target\>**
* This is the Battlefield Medicine skill and will allow the healer to heal 1 point of body per round. This can heal characters who are at 0 - 2 body and reduces the roll penalty but does not heal the Wounded state.

**heal \<target\>**
* This is the chirurgery skill and will heal all of a player’s body damage, plus remove the Wounded condition from them. 
* This is the only skill which can remove a player’s Wounded condition.

## Skill Resets
Because the Eldritch MUSH event is taking place over a shorter time period than the normal, live LARP events, there will be no skill refreshes during the event. This means that once your active marshal skills and tough levels are depleted, they cannot be regained during the game period. The following skills can be regained by various means while in play:
* Tough can be regained through the use of the Resist or Battlefield Commander skills.
* Body can be regained by Resist or by being healed.
* Shield value can be regained by roleplaying with a blacksmith that they are repairing your shield.
* Armor value can be regained by roleplaying with a blacksmith that they are repairing your armor.

## Rolling Dice
While most of the dice rolling for combat happens automatically, if you ever need to roll a dice, the MUSH has a command for that. The following is the basic dice rolling command.

**_dice \<Dice you wish to roll\>_**

Examples:
* _dice 1d6_
* _dice 1d6+4_

***

### Previous Section
* [The World Beyond Chargen](https://github.com/spencermcghin/mush_test/wiki/The-World-Beyond-Chargen/)

### Next Section
* [Command Dictionary](https://github.com/spencermcghin/mush_test/wiki/Command-Dictionary/)