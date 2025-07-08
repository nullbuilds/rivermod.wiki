## Overview

This page provides help documentation for Rivermod's various features.

## Editor configuration

### Initial setup

When launching Rivermod for the first time, you will be prompted to set the directory where your copy of Riverworld is installed. Assuming the default installation options, this will typically be `C:\Program Files (x86)\Cryo\RiverWorld`. The game directory can be changed at any time later (see [Changing the game directory](#changing-the-game-directory).

> [!TIP]
> See [[Installing Riverworld|Installing-Riverworld]] for help installing Riverworld on modern hardware.

### Changing the game directory

You can change the directory Rivermod searches for game files at any time by completing the following steps:
1. From the **menu bar**, select **Editor**
1. Select **Set Game Directory**
1. Choose the new directory
1. Press **Select Folder**

## Save game manager

By default, Rivermod will automatically backup your game saves every few seconds even while the game is running. Using the save game manager in Rivermod's main window, you can then assign these archived saves to any of the game's 10 save slots. You can also manually backup your saves, clear a save slot, or delete a save.

### Manually sync save games

To manually sync your save games, complete the following steps:
1. In the main window, locate the **Save Manager** widget
1. Locate the **Saves* column and press the **sync button**
1. Check the status message next to the sync button to confirm the sync was successful

> [!NOTE]  
> It is not typically necessary to manually sync saves. Rivermod will automatically sync your save games every few seconds by default.

### Assigning a save to a slot

Complete the following steps to assign an archived save to one of the game's save slots:
1. In the main window, locate the **Save Manager** widget
1. Locate the **Saves* column and find the save you wish to assign in it
1. Press the **menu button (aka meatball button)** for the save you wish to assign
1. Select the **Assign to slot x** option for desired slot

> [!NOTE]  
> It is perfectly safe to assign a save to an occupied slot. The save previously occupying the slot will be archived and can be reassigned to another slot later if desired.

### Clearing a save slot

Complete the following steps to unassign a save from a save slot:
1. In the main window, locate the **Save Manager** widget
1. Locate the **Slots* column and find the slot you wish to clear
1. Press the **menu button (aka meatball button)** for the slot you wish to clear
1. Select the **Clear slot** option

> [!NOTE]  
> Clearing a save slot is non-destructive. The save assigned to the slot will still be present in your saves list and can be reassigned to a slot later if desired.

### Deleting a save game

> [!CAUTION]
> Deleting a save will **PERMANENTLY** delete the save from both your game and Rivermod's backups. This cannot be undone.

Complete the following steps to permanently delete a save game:
1. In the main window, locate the **Save Manager** widget
1. Locate the save you wish to delete either from the **Slots** list or the **Saves** list
1. Press the **menu button (aka meatball button)** on the save you wish to delete
1. Press the **Delete save** button
1. In the confirmation dialog, press **Delete** to confirm
