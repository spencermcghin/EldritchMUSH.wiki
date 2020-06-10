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

### Pro-Tip
Before you start typing in the game, we recommend that you navigate to your **Profile Preferences** in Mudlet and set your options for **Input** to look like the following. Otherwise, your text is going to repeat in the display and linger in the typing area. It can get annoying.

## Speaking
If you wish to speak on the game, you'll type the following.

**_say \<Text you'd like to say here\>_**

> ![Mudlet Say Command](images/MudletSayCommand.png)

> ![Mudlet Say Command Success](images/MudletSayCommandSuccess.png)

### Posing
To emit an action you would like your character to do, you'll type the following.

**_pose \<Action your would like to take\>_**

> ![Mudlet Pose Command](images/MudletPoseCommand.png)

> ![Mudlet Pose Command Success](images/MudletPoseCommandSuccess.png)

You can also combine posing and speaking with the pose command.

> ![Mudlet Pose And Say Command](images/MudletPoseAndSayCommand.png)

> ![Mudlet Pose And Say Command Success](images/MudletPoseAndSayCommandSuccess.png)

## WHO
The WHO command will tell you WHO's online currently. It will also tell you how idle they are since their last command, as well as how long they've been connected to the game. This is generally used to find your friends online.

> ![Mudlet WHO Command](images/MudletWHOCommand.png)

## Paging
Paging is used to send a private message to someone. That person does not have to be in the room with you or even logged in. If they are offline, the player will get the message when they log back in. You can use one of two commands to send private messages to other players.

**_page \<Message you'd like to send\>_**

**_tell \<Message you'd like to send\>_**

> ![Mudlet Page Command](images/MudletPageCommand.png)

***

### Pro-Tip
One of the more useful advanced commands in Mudlet is the ability to recall past commands that you executed. You can cycle through them by hitting the up and down arrow keys on your keyboard.

***

### Previous Section
* [Tools Needed, Connecting, and Logging In](https://github.com/spencermcghin/mush_test/wiki/Tools-Needed,-Connecting,-and-Logging-In/)

### Next Section
* [Character Creation (Chargen)](https://github.com/spencermcghin/mush_test/wiki/Character-Creation/)