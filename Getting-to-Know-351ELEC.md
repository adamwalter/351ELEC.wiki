# WIFI Based Online Updates

351ELEC now supports online and offline updates.  To perform an online update, follow the steps below from the main interface.
* Press Start
* Scroll to Updates & Downloads and press A
* Scroll to Check for Updates and press A

If you are connected to the internet, the handheld will check for new updates and prompt you to install them if they are available.

# Offline Updates

In addition to online updates, 351ELEC supports offline updates.  To perform an offline update, download the latest version of 351ELEC in .tar format.  You can place the .tar in your games partition in the "update" folder, creating it if necessary.  Check for updates using the same method as if you were online.

Alternately, you can scp a .tar of 351ELEC to ~/.update and reboot the handheld to perform an offline update as well.

# Update Channels

Starting with v1.0.8, 351ELEC supports update channels allowing users to remain on stable updates, or even install nightly updates as they're released.

| Channel | Use | Recommendation |
|----|----|----|
| Stable | Release Channel | Used by default, this channel offers the most stable version of 351ELEC from GitHub releases. |
| RC | Release Candidates | This channel allows users to install release candidates which tend to be stable but may still have bugs. |
| Nightly | Bleeding Edge Channel | This is the development build channel, fastest access to new features and new bugs. |

# Backups and Identity

Found in: ES Menu > System Settings > Danger Zone! > Backup Identity

What does it do?
It backs up your current EmulationStation settings for menu selections, network details and core configurations.

Specifically the following files: 
- /storage/.config/distribution/configs/distribution.conf
- core and game specific configs from /storage/.config/distribution/configs/emuoptions.conf
- EmulationStation config from - /storage/.config/emulationstation/es_settings.cfg
- root password from /storage/.cache/shadow
- user ssh keys from /storage/.ssh
global config from 
- host ssh keys from /storage/.cache/ssh
- network configuration from /storage/.cache/connman

What should it be used for?
If you are doing a reflash and want to retain your EmulationStation settings exactly as they are now you can use the file created from this to restore

Steps:
1) Before you start re-flash Open ES Menu > System Settings > Danger Zone! > Backup Identity
2) Press Yes
3) A file called identity.tar.gz will be created in /storage/roms/backup
4) Open the card on your computer and backup the Games partition
5) Reformat your SD card and reflash
6) Boot the device to create a new games partition
7) Turn off the device and connect the SD card to your computer
8) Copy your backed up Games Partition to the SD card
9) Insert your card and start the device
10) During reboot it will restore identity.tar.gz and your ES set up will be restored

# Hot Keys

By default there are no hotkeys in use while in the 351ELEC menu system, however a few are set while in-game to make life more convienent.

## Killing the Game Process

Game crashes are rare, but if you find that you cannot leave an emulator using the menu system, you can press **L2 + Select + Start** to kill the game process and return to EmulationStation.

## Brightness

While in-game you can adjust the system brightness by pressing L3 + L1 (Less Bright) or R1 (Bright). 

## RetroArch Default Hotkeys

| HotKey | Action |
|----|----|
| L3 + R3 | RetroArch menu |
| SELECT | Hotkey enable |
| SELECT + START (x2) | Quit RA |
| SELECT + X | RetroArch menu |
| SELECT + Y | FPS toggle |
| SELECT + A | Pause emulation |
| SELECT + B | Reset game |
| SELECT + L1 | Load save state |
| SELECT + R1 | Save state |
| SELECT + UP (d-pad) | Save state slot +1 |
| SELECT + DOWN (d-pad) | Save state slot -1 |
| SELECT + L2 | Rewind (If supported/enabled) |
| SELECT + R2 | Fast-forward |

# Using the Movie Player
351ELEC includes a movie player that can play a variety of file formats, and use the handheld controls to skip forward, skip backwards, pause, and exit.

## Movie Path
If the path is not created by default, it is ok to create it as below.  The directory name is case sensitive.
* /storage/roms/mplayer

## Supported Formats
* .mp4 .MP4 .mkv .MKV .avi .AVI .mov .MOV .wmv .WMV .m3u .M3U .mpg .MPG .ytb .YTB .twi .TWI

## Control Keys
| HotKey | Action |
|----|----|
| Play/Pause | A |
| Skip 5s | R1 |
| Skip 60s | Select + R1 |
| Back 5s | L1 |
| Back 60s | Select + L1 |
| Quit | Select + Start |

# Accessing the handheld over a network

When connected to a network, the handheld listens for connections on port 22 (SSH).  If your local network supports DHCP naming the host should appear on your network as '351ELEC'.

| Username | Password |
|----|----|
| root | 351elec |

It is recommended that you change the root password or disable ssh while not in use using the Network Settings menu.  To change the root password type 'passwd' while connected to the handheld over ssh.

# File Management

351ELEC includes a basic file manager called Dingux Commander.  This file manager allows you to manipulate files that are local or on a connected thumb drive.

## File Manager Button Configuration

| Button | Action |
|----|----|
| Y: | Open the system menu |
| X: | Open the action menu |
| B: | Action button |
| A: | Back button |
| L1: | Top of file selection |
| L2: | Bottom of file selection |

# Adding Games

Games may be added by copying them over the network (rsync, sftp), or by moving the microSD card to your PC. It is important to follow the existing directory structure or your games may not be discovered by 351ELEC.  Be sure to always properly eject the microSD or power off the handheld before removing it.

# Installing Drastic

Due to licensing concerns, the Drastic emulator must be installed separately. To do so, you will need to connect to WIFI or Ethernet.  Once connected follow the steps below.
* From the main interface, press Start.
* Scroll to Updates & Downloads, and press A.
* Scroll to Packages, and press A. 
* Scroll to the Drastic package, and press A.

Drastic will be downloaded and installed.  Restart EmulationStation when complete.

# Playstation Default Controls

PSX defaults to the dualshock controller which is not compatible with some early PSX games. To use the legacy PSX controller start a game and then use L3+R3 to open the menu. Select Options / Pad 1 Type / Standard. Note that this will disable rumble, as it is only supported in Dual Shock mode.

# Default Performance Settings

N64, PSP, and Dreamcast emulators default to the maximum performance option. This is the best mode for most games, but if you are experiencing issues you can change the setting back to on demand performance (auto) for the system or on a game-by-game basis.  All other emulators and ports default to on demand performance.

* Scroll to the emulator or port and press A to list your available games. If you are changing the setting for a game, scroll to the game.
* Press Select
* For system, select Advanced System Options, and press A
* For game, select Advanced Game Options, and press A
* Scroll to Enable Maximum Performance, and set to your preference
* Press B repeatedly to back out to the main menu

# ScummVM, Ports, and MS-DOS

ScummVM, Ports, and MS-DOS are hidden by default in the collections menu. To enable press Start at the main menu screen. Scroll to Game Collection Settings, and press A. Select Systems Displayed, and press A. Scroll to the system you wish to enable and press A. Press B repeatedly to back out to the main menu and EmulationStation will restart automatically.

# MS-DOS Emulation

The default DOS emulator is now DOSBox Pure.  The process of adding games that you own to DOSBox Pure is very simple, here is an example with One Must Fall 2097:

- On your PC open the game folder, in our example the "OMF" folder.
- Select all of the files and zip them creating "archive.zip".
- Rename the freshly created "archive.zip" into "Game Name.dosz", for example "One Must Fall 2097.dosz".
- On your device place the game into the "pc" folder on your games partition.
- Press Start, select Games Settings, and then Update Games Lists.
- Once you are back in EmulationStation press Start and select Scrape to scape your game metadata.
- Play!

# Netplay

351ELEC enables you to use retroarch's Netplay, for more information please visit the [RetroArch Netplay Section](https://www.retroarch.com/?page=netplay).

Please note that the players must have the same version of 351ELEC or in any case the same rom and the same core.
Unfortunately you cannot use it to trade Pokémon, more info [here](https://docs.libretro.com/guides/netplay-faq/).

Link to the [online lobby](http://lobby.libretro.com/).