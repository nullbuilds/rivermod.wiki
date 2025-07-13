## Playing Riverworld on modern computers

Running Riverworld on a modern version of Windows is possible but requires a disc drive and additional steps to install and run due to various compatibility issues.

While Riverworld can be made to run on a modern version of Windows, the installer will not nor is it possible to simply copy game files from the disc to your computer. To run Riverworld on a modern Windows computer, you must first install the game into a Windows XP virtual machine then copy the game's installation to the computer you wish to play it on. Next, you must download and configure [DXWnd] to act as a launcher and compatibility layer for the game. Finally, you will need to insert the game disc into a drive each time you play to avoid triggering the game's DRM.

## Manual

The games French, English, and German manual is available on [the Internet Archive][manual].

## Installation steps

### Step 1: Hardware and software

1. Obtain an external CD drive if your computer does not have one
1. Obtain an original Riverworld CD (the game requires the CD to play)
1. Obtain a legitimate Windows XP installer ISO (other versions like 98 or 7 may work but have not been tested)
1. Download and install [VirtualBox]
1. Download and unzip the latest version of [DXWnd][dxwnd-download] somewhere on your computer

### Step 2: Create a Windows XP virtual machine

1. Create a directory somewhere on your device to share with the VM to make transferring game files to the host PC easier
1. Using VirtualBox, create a new VM with the following settings:
   * The Windows ISO set as the boot image
   * The directory created in step 1 set as a shared folder
   * Access to your disc drive
   * It is not necessary to enable 3D acceleration as we will not be playing the game in the VM
1. Launch the VM and install Windows XP
1. Restart the VM and install the [VirtualBox Guest Additions][virtualbox-guest-additions]
1. Restart the VM
1. Ensure the drive letter of your disc drive matches on your host PC and inside the VM; change the letter on one of the machines to match the other if it does not
   * The game will not work later if the disc drive letter it was installed from does not match the disc drive letter it is run from

### Step 3: Install Riverworld

1. With the VM running, insert your Riverworld CD into the disc drive
1. Install the game following the on-screen prompts
1. Locate the game's install folder (typically `C:\Program Files (x86)\Cryo\RiverWorld`)
1. Copy the entire game install folder to the shared directory you configured in VirtualBox
1. Shut-down the VM as it is no longer needed

### Step 4: Configure DXWnd

1. Copy the game's files from the shared directory to wherever you want to run the game (it does not matter where)
1. Launch DXWnd
1. Click **Edit**->**Add**
1. In the **Name** box, enter `Riverworld`
1. In the **Path** box, navigate to the game's `XWORLD.EXE` file
1. Ensure the **Early hook** and **No banner** options are selected and that position is set to **Desktop center**; no other boxes should be checked on this tab
1. Switch to the **Timing** tab, check **Limit**, and enter `33` for the delay

### Step 5: Patching

1. Open the `phrasel4.txt` file in the game's install directory
1. Search for `#0214"`
1. If this text exists, add a colon between the `4` and the quote like so `#0214:"` and save the file

### Step 6: Playing

1. Insert the game disc into the CD drive
1. Launch DXWnd
1. Double-click `Riverwold` from the game list

## Troubleshooting

### The game launches but graphics are corrupted

Riverworld makes use of a peculiar DRM check which scrambles the game's 3D models and textures when an original copy of the game is not detected in the disc drive. Additionally, this check will fail if the drive letter of your disc drive does not match the drive letter of the disc drive the game's installer was run from. You may encounter similar corruption attempting to launch the game without DXWnd.

Ensure your copy of the game is original, that your host PC's disc drive letter matches the VM's disc drive letter, and that you are launching the game using DXWnd.

[dxwnd]: https://sourceforge.net/projects/dxwnd/
[dxwnd-download]: https://sourceforge.net/projects/dxwnd/files/Latest%20build/
[manual]: https://archive.org/embed/riverworld_1998_pc_manual
[virtualbox]: https://www.virtualbox.org/
[virtualbox-guest-additions]: https://docs.oracle.com/cd/E36500_01/E36502/html/qs-guest-additions.html
