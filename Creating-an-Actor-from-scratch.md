# Creating an Adventurer 
*or NPC, Monster or Ghost, etc*

A newly created actor contains very little, and tabs that have no corresponding items are not shown on the character sheet (making it look very empty). 
To make a player character please follow these steps. To see how an actor can look you can also have a peek at the 
"Demo Adventurer" and the companion "Demo Spirit".

### 1) Add Hitlocations
The compendium "Human Hitlocations" contain the normal humanoid hitlocations. Drag these to the actor. 
A tip here is to import the compendium to the world since you then can drag the entire folder to the actor 
at once instead of dragging each individual hitlocation by it's own. 

### 2) Add Runes
The compendium "Runes (Player Character)" contains all the runes from the RQG character sheet. Drag them 
to the actor in the same way as the hitlocations.

### 3) Learn Skills
The compendium "Skills | en" contain most skills. Drag all (or a subset) of those 
skills to the character. (see the tip above about importing the compendium to the world to be able to drag an entire folder of skills to the actor at once).

### 4) Join a cult
There is a set of cults predifined - just look in the compendium "Cults | en" and drag the cult of your choice to let the adventurer join a cult.

### 5) Learn a Rune Magic Spell
Again there is a compendium  with Rune Magic spells that you can drag to the actor.

### 6) Learn a Spirit Magic Spell
You might already guess how to do this... Look for the "Spirit Magic Spells" compendium and drag the ones you want to the actor.

### 7) Gain a passion
Create a Passion item - or use one of the provided Passions in the "Passions | en" compendium and drag it to the character sheet.

### 8) Wear Armor
Armor is it's own item type så create an item, choose what hit locations that armor should protect and drag the armor item
to the character sheet. To actually be protected you need to equip the armor on the gear tab. The equipped icon should look 
like this <img src="https://github.com/sun-dragon-cult/fvtt-system-rqg/blob/master/src/assets/images/equipped/equipped.svg" height="18">

### 9) Get a weapon
Creating a weapon involves deciding if it can be used one handed, two handed, or a as a missile weapon.

*TODO  expand documentation*

There are two (three) demo weapons provided - one sword, one bow and arrows that can be used as ammunition for the bow.
The weapons are linked to corresponding weapon skills that are automatically added to the character when you drag
the weapon the the character sheet.

To make the bow use the arrows you need to right click the bow on the character sheet (either on the combat tab or on
the gear tab) and edit the weapon. In the missile section you will find a dropdown where you can choose what projectile
the bow will shoot. The quantity on the projectile (arrow) will be decreased when you use the bow.

### 10) Get wealthy
There are three types of gear items in the Demo compendium, one "coins" item that will show up in the currency table on the
gear tab, and one food rations item that will show up in the consumable table. There is also a gear item that can contain other 
items. The that is handled is with the [location](location-system-(container-items)) system.