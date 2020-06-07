### How to use this guide:
Below, you will find a list of commands available to you during your adventures in the Eldritch MUSH.

Commands are denoted by the name of the command followed by the command options inside brackets **<>**. You should not type the brackets in the command line of the MUSH, only type the option you wish to apply to the command. 

For example, if you wish to equip your melee weapon, you would type "setmelee 1" and hit enter. You would **not** type "setmelee <1>".

Sometimes, a command has aliases. This means you can use any of the aliases to perform the same command. These aliases will be denoted as part of the command definition.

For example, a user can type "hit Karen", "punch Karen", "bash Karen", "strike Karen", or "slash Karen", and these will all perform the same exact action.

* **setmelee <#>**
  * 0 - Unequips your character's weapon or lowers their fists.
  * 1 - Equips your character's weapon or raises their fists.
* **setweaponvalue <#>** - Makes a weapon available to your character for equipping, or removes the weapon. This can be thought of as putting a weapon into your inventory or removing a weapon from your inventory. This can only be set to one value at a time, i.e., setweaponvalue cannot be 1 and 2, it can only be 1 or 2.
  * 0 - Removes the weapon from your inventory. This does not "drop" the weapon, it simply makes it go away, therefore leaving your character with only fists as weapons.
  * 1 - 
  * 2 - 
  * 3 - 
  * 4 -
* **strike <user, npc, or thing>** - When your character is ready for combat (see **setmelee**), they can strike another user, NPC, or thing. Striking is a basic hit and a die roll is performed to determine whether or not the hit was successful. If successful, damage will be applied to the object that was struck.
  * Aliases: **hit**, **slash**, **bash**, **punch**