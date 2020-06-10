## Table of Contents
* [Home - What is Eldritch? What is a MUSH?](https://github.com/spencermcghin/mush_test/wiki/Home/)
* [Tools Needed, Connecting, and Logging In](https://github.com/spencermcghin/mush_test/wiki/Tools-Needed,-Connecting,-and-Logging-In/)
* [MUSHing 101](https://github.com/spencermcghin/mush_test/wiki/MUSHing-101/)
* [Character Creation (Chargen)](https://github.com/spencermcghin/mush_test/wiki/Character-Creation/) **(You are here)**
* [The World Beyond Chargen](https://github.com/spencermcghin/mush_test/wiki/The-World-Beyond-Chargen/)
* [MUSH Combat](https://github.com/spencermcghin/mush_test/wiki/MUSH-Combat/)
* [Command Dictionary](https://github.com/spencermcghin/mush_test/wiki/Command-Dictionary/)
* [Building Guide](https://github.com/spencermcghin/mush_test/wiki/Building-Guide/)
* [FAQ](https://github.com/spencermcghin/mush_test/wiki/FAQ/)

***

### In this section you will find:
* Setting Your Stats
  * General Stats
  * Profession Stats
  * Combat Stats
* Character Sheet
* Character Status
* Character Description

***

The next step is to start creating your character. Two basic things are required to bring your character to life and to make them ready for roleplaying on the grid. **Please be aware that you should not be playing in-character on the MUSH without both of these steps already completed!**

First, you need to enter the **Chargen** Room from Limbo. You can do this by typing **C** and hitting enter on your keyboard.

> ![Mudlet Enter Chargen](images/MudletEnterChargen.png)

## Setting your Character's Stats
First, be aware that not every stat in Eldritch is available on the MUSH. This is by design because we were restricted on build time and we only want to put stats on that were useful and supported by the MUSH experience. For some of you that means you’ll be setting very few stats.

**Note: You must be in the Chargen room to set your stats! These commands are not available to you in any other rooms on the MUSH.**

The basic syntax for most commands in Chargen is:

**_\<command\> \<value\>_**

For example, **_settracking 3_** will set your tracking to level 3. If you made a mistake, you can always use the command again and give it a different value. Use **_settracking 2_** to set your tracking to level 2. You can also remove tracking entirely from your character by using **_settracking 0_**. By default, all skills are set to 0 when you create your character, so there is no need to set the skills explicitly to 0.

**Note: Any stats which exceed 3 take into account additional skills which give more uses or levels.**

### General Stats
**settracking**
* Possible values: 0, 1, 2, 3
* Sets your Tracking score between 0 and 3.

**setperception**
* Possible values: 0, 1, 2, 3
* Sets your Perception score between 0 and 3.

**setmasterofarms**
* Possible values: 0, 1, 2, 3
* Sets your Master of Arms score between 0 and 3.

**setarmorspecialist**
* Possible values: 0, 1
* Sets your Armor Specialist score to 0 or 1.

**setresist**
* Possible values: 0, 1, 2, 3, 4, 5
* Sets your Resist score between 0 and 5.

**setdisarm**
* Possible values: 0, 1, 2, 3, 4, 5: 
* Sets your Disarm score between 0 and 5.

**setcleave**
* Possible values: 0, 1, 2, 3, 4, 5: 
* Sets your Cleave score between 0 and 5.

**setstun**
* Possible values: 0, 1, 2, 3, 4, 5: 
* Sets your Stun score between 0 and 5.

**setstagger**
* Possible values: 0, 1, 2, 3, 4, 5: 
* Sets your Stagger score between 0 and 5.

**setmedicine**
* Possible values: 0, 1, 2, 3: 
* Sets your Medicine score between 0 and 3.

### Profession Stats
**setwyldinghand**
* Possible values: 0, 1, 2, 3: 
* Sets your Wylding Hand score between 0 and 3.

**setstabilize**
* Possible values: 0, 1, 2, 3: 
* Sets your Stabilize score between 0 and 3.

**setbattlefieldmedicine**
* Possible values: 0, 1: 
* Sets your Battlefield Medicine score between 0 and 1.

**setbattlefieldcommander**
* Possible values: 0, 1, 2, 3: 
* Sets your Battlefield Commander score between 0 and 3.

**setrally**
* Possible values: 0, 1, 2, 3: 
* Sets your Rally score between 0 and 3.

### Combat Stats
**setweaponvalue**
* Possible Values: 0, 1, 2, 3, 4
* Sets your Weapon Quality score between 0 and 4 (See the MUSH Combat section of this Wiki for more details)
  * setweaponvalue 0 - No weapon; fists only
  * setweaponvalue 1 - Iron Weapons
  * setweaponvalue 2 - Hardened Iron Weapons
  * setweaponvalue 3 - Steel Weapons
  * setweaponvalue 4 - Masterwork Weapons

setarmorvalue: Sets your Armor score. This varies on the quality of your armor.

***

### Pro-Tip
One of the more useful advanced commands in Mudlet is the ability to recall past commands that you executed. You can cycle through them by hitting the up and down arrow keys on your keyboard.

***

### Previous Section
* [MUSHing 101](https://github.com/spencermcghin/mush_test/wiki/MUSHing-101/)

### Next Section
* [The World Beyond Chargen](https://github.com/spencermcghin/mush_test/wiki/The-World-Beyond-Chargen/)