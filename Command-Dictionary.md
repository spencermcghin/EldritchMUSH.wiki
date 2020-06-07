* **setmelee #**
  * 0 - Unequips your character's weapon or lowers their fists.
  * 1 - Equips your character's weapon or raises their fists.
* **setweaponvalue #** - Makes a weapon available to your character for equipping, or removes the weapon. This can be thought of as putting a weapon into your inventory or removing a weapon from your inventory. This can only be set to one value at a time, i.e., setweaponvalue cannot be 1 and 2, it can only be 1 or 2.
  * 0 - Removes the weapon from your inventory. This does not "drop" the weapon, it simply makes it go away, therefore leaving your character with only fists as weapons.
  * 1 - 
  * 2 - 
  * 3 - 
  * 4 -
* **strike user, npc, or thing** - When your character is ready for combat (see **setmelee**), they can strike another user, NPC, or thing. Striking is a basic hit and a die roll is performed to determine whether or not the hit was successful. If successful, damage will be applied to the object that was struck.
  * Aliases: **hit**, **slash**, **bash**, **punch**