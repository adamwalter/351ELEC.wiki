This is a list of supported systems and the emulators/cores to run them, it will be updated regularly.

Note that because of lack of time, not all of these systems have been thoroughly tested, help is always appreciated if you want to test them and report back!

Every system needs to have the correct folder structure inside the base path (the base ROM path is `/storage/roms`), for example Super Nintendo needs ROMS inside `/storage/roms/snes`. For ports this is usually `/storage/roms/ports/[port]`.
This path is actually a second partition on your SD card, for more information on how to add your games please refer to this article: https://github.com/fewtarius/351ELEC/wiki/Getting-to-Know-351ELEC#adding-games

You will also find the correct extensions, almost all cores support .zip and .7z files as well as those listed.

## Fully Playable Systems

The **bold** one is the default one.

|System|Core/Emu|ROM Path|Extension| 
|-|-|--|---|
|3DO|**opera**|3do|.iso .cue .bin .chd .7z|panafz10.bin|
|AMIGA|amiberry, **puae**, uae4arm|amiga| .zip .uae .adf .dms .fdi .ipf .adz .lha .hdf .hdz|
|AMIGA CD32|**puae**, uae4arm|amigacd32| .iso .cue .zip .lha|
|AMSTRAD CPC|**cap32**|amstradcpc| .dsk .sna .tap .cdt .kcr .voc .m3u .zip .7z|
|ARCADE|**mame2003_plus**, mame2010, fbneo, fbalpha2012, mba_mini|arcade| .zip .7z|
|ATARI 800|**atari800**|atari800| .rom .xfd .atr .atx .cdm .cas .bin .a52 .xex .zip .7z|
|ATARI 2600|**stella**|atari2600| .a26 .bin .zip .7z|
|ATARI 5200|**atari800**|atari5200| .rom .xfd .atr .atx .cdm .cas .bin .a52 .xex .zip .7z|
|ATARI 7800|**prosystem**|atari7800| .a78 .bin .zip .7z|
|ATARI LYNX|**handy**|atarilynx|.lnx .zip .7z|
|ATARI ST|**hatari**, HATARISA|atarist|.st .msa .stx .dim .ipf .m3u .zip .7z|
|ATOMISWAVE|**flycast**|atomiswave| .lst .bin .dat .zip .7z|
|BANDAI WONDERSWAN|**mednafen_wswan**|wonderswan| .ws .zip .7z |
|BANDAI WONDERSWAN COLOR|**mednafen_wswan**|wonderswancolor| .wsc .zip .7z|
|COLECOVISION|**bluemsx**|coleco| .bin .col .rom .zip .7z|
|COMMODORE 16 ( PLUS/4 )|**vice_xplus4**|c16| .d(64, 71, 80, 81, 82, 6z, 7z, 8z) .g(64, 41, 6z, 4z) .x64 .t64 .tap .prg .p00 .crt .bin .gz  x6z .cmd .m3u .vsf .nib .nbz|
|COMMODORE 64|**vice_x64**|c64| .d(64, 71, 80, 81, 82, 6z, 7z, 8z) .g(64, 41, 6z, 4z) .x64 .t64 .tap .prg .p00 .crt .bin .gz .x6z .cmd .m3u .vsf .nib .nbz|
|COMMODORE 128|**vice_x128**|c128| .d(64, 71, 80, 81, 82, 6z, 7z, 8z) .g(64, 41, 6z, 4z) .x64 .t64 .tap .prg .p00 .crt .bin .gz .x6z .cmd .m3u .vsf .nib .nbz|
|COMMODORE VIC-20|**vice_xvic**|vic20| .20 .40 .60 .a0 .b0 .d(64, 71, 80, 81, 82, 6z, 7z, 8z) .g(64, 41, 6z, 4z) .x64 .t64 .tap .prg .p00 .crt .bin .gz .x6z .cmd .m3u .vsf .nib .nbz|
|EASYRPG|**easyrpg**|easyrpg| .ldb|
|GAME & WATCH|**gw**|gameandwatch| .mgw .zip .7z|
|INTELLIVISION|**freeintv**|intellivision| .int .bin .rom .zip .7z|
|MAME|**AdvanceMame**, mame2003_plus, mame2010, fbneo, fbalpha2012, mba_mini|mame| .zip .7z|
|MICROSOFT MSX|**bluemsx**|msx| .dsk .mx1 .mx2 .rom .zip .7z|
|MICROSOFT MSX2|**bluemsx**|msx2| .dsk .mx1 .mx2 .rom .zip .7z|
|NEC PC 9800|**np2kai**|pc98| .d98 .zip .98d .fdi .fdd .2hd .tfd .d88 .88d .hdm .xdf .dup .hdi .thd .nhd .hdd .hdn|
|DAPHNE|**Hypseus**|daphne| no extension|
|NEC PC ENGINE|**mednafen_pce_fast**, mednafen_supergrafx|pcengine| .7z .ccd .chd .cue .pce .zip|
|NEC PC-FX |**mednafen_pcfx**|pcfx| .img .iso .ccd .cue| .img .iso .ccd .cue|
|NEC SGFX|**mednafen_supergrafx**, mednafen_pce_fast|sgfx| .pce .sgx .cue .ccd .chd .zip .7z|
|NEC TG16|**mednafen_pce_fast**, mednafen_supergrafx|tg16| .pce .bin .zip .7z|
|NEC TG16CD|**mednafen_pce_fast**, mednafen_supergrafx|tg16cd| .pce .cue .ccd .iso .img .bin .chd .zip .7z|
|NINTENDO FAMICOM|**nestopia**, fceumm|famicom| .nes .unif .unf .zip .7z|
|NINTENDO FAMICOM DISK SYSTEM|**nestopia**, fceumm |fds| .fds .zip .7z|
|NINTENDO GAME BOY|**gambatte**, sameboy, gearboy, tgbdual, mgba, vbam, vba_next|gb| .gb .gbc .zip .7z|
|NINTENDO GAME BOY ADVANCE|**mgba**, gpsp, vbam, vba_next|gba| .gba .zip .7z|
|NINTENDO GAME BOY COLOR|**gambatte**, sameboy, gearboy, tgbdual, mgba, vbam, vba_next|gbc| .gbc .gb .zip .7z|
|NINTENDO ENTERTAINMENT SYSTEM|**fceumm**, nestopia|nes| .nes .unif .unf .zip .7z|
|SUPER NINTENDO ENTERTAINMENT SYSTEM|**snes9x**, snes9x2002, snes9x2005_plus, snes9x2010 |snes| .smc .sfc .swc .fig .bs .st .gd3 .gd7 .dx2 .bsx .zip .7z|
|NINTENDO SUPER FAMICOM|**snes9x**, snes9x2002, snes9x2005_plus, snes9x2010 |sfc| .smc .sfc .swc .fig .bs .st .gd3 .gd7 .dx2 .bsx .zip .7z|
|NINTENDO SUPER NINTENDO MSU1|**snes9x** |snesmsu1| .smc .fig .bs .st .sfc .gd3 .gd7 .dx2 .bsx .swc .zip .7z|
|NINTENDO VIRTUALBOY|**mednafen_vb**|virtualboy| .vb .zip .7z|
|ODYSSEY 2|**o2em**|odyssey| .bin .BIN .zip .7z|
|OPENBOR|**openbor (PPSSPP emulated, temporary workaround)**|openbor| .pak|
|PHILIPS VIDEOPAC|**o2em**|videopac| .bin|
|PC (DOS x86)|**dosbox-pure**, dosbox_svn, dosboxsdl2, dosbox-x|pc| .dosz, disk images (iso, cue, img, ima, vhd) can be put into the .dosz|
|PICO-8|**pico8**|pico-8|.png .p8|
|PSP MINIS|**PPSSPPSDL**, ppsspp| pspminis | .iso .cso .pbp|
|SEGA GAMEGEAR|**gearsystem**, genesis_plus_gx, picodrive|gamegear| .gg .bin .gg .zip .7z|
|SEGA GENESIS|**genesis_plus_gx**, picodrive|genesis| .gen .md .sg .smd .bin .zip .7z|
|SEGA NAOMI|**flycast**|naomi| .lst .bin .dat .zip .7z|
|SEGA MASTER SYSTEM|**gearsystem**, genesis_plus_gx, picodrive|mastersystem| .sms .bin .zip .7z|
|SEGA MEGADRIVE|**genesis_plus_gx**, picodrive|megadrive| .gen .bin .md .sg .smd .zip .7z|
|SEGA MEGADRIVE-JAPAN|**genesis_plus_gx**, picodrive|megadrive-japan| .gen .bin .md .sg .smd .zip .7z|
|SEGA 32X|**picodrive**|sega32x|.32x .7z .bin .md .smd .zip|
|SEGA CD|**genesis_plus_gx**, picodrive|segacd| .bin .chd .cue .iso|
|SEGA SG-1000|**gearsystem**, genesis_plus_gx, picodrive|sg-1000|.7z .bin .sg .zip|
|SEGA SC-3000|**bluemsx**|sc-3000| .sg .bin .zip .7z|
|SNK NEO-GEO|**fbneo**, mame2003, fbalpha2012|neogeo| .neo .7z .zip|
|SNK NEO-GEO CD|**neocd**, fbneo|neocd| .chd .cue .iso .zip .7z|
|SNK NEO-GEO POCKET|**mednafen_ngp**|ngp| .ngp .ngc .zip .7z|
|SNK NEO-GEO POCKET COLOR|**mednafen_ngp**|ngpc| .ngc .zip .7z|
|SONY PLAYSTATION|**pcsx_rearmed**, duckstation|psx| .iso .bin .cue .img .pbp .mdf .toc .cbn .m3u .ccd .chd .zip .7z|
|SCUMMVM|**scummvmsa**, scummvm|scummvm/games| .sh .svm .scummvm |
|TIC-80|**tic-80**|tic-80|.tic|
|UZEBOX|**uzebox**|uzebox|.uze .hex|
|VECTREX|**vecx**|vectrex| .bin .gam .vec .zip .7z|
|SHARP X68000|**px68k**|x68000| .dim .img .d88 .88d .hdm .dup .2hd .xdf .hdf .cmd .m3u .zip .7z|
|ZX81|**81**|zx81|.tzx .p .zip .7z|
|ZXSPECTRUM|**fuse**|zxspectrum| .tzx .tap .z80 .rzx .scl .trd .zip .7z|

Please Note that MAME and FBA screen ratio are not optimized as they should have been optimized on game basis (some are 4:3, some alre 3:2 some are vertical), so we decided to leave the default options.

## Low Performance Systems
These platforms, due to hardware limitation, are included and worked on, but as I am writing are almost performing at 100%.
Some games/systems work almost perfectly, some others they may never work smoothly.

| System| Status | Core/Emu | ROM Path | Extension | 
|-|-|-|--|---|
|NINTENDO N64|Quite smooth playing|m64p, mupen64plus, mupen64plus_next, **parallel_n64**|n64| .z64 .n64 .v64|
|NINTENDO DS|2D Games almost fully playable|**drastic** (Community contributed: needs to be installed by the user)|nds| .nds .zip|
|SEGA DREAMCAST|Quite smooth playing|**flycast**, Reicast|dreamcast| .cdi .gdi .chd .zip .7z|
|SEGA SATURN|Maybe something is playable|**yabasanshiro**|saturn|.bin .cue .iso .chd .mdf|
|SONY PSP*|Quite smooth playing|**PPSSPPSDL**, ppsspp|psp| .cso .iso .pbp|

*Games can also run internally from the gamedata/ppsspp/psp/GAMEDATA folder, this also allows DLC and custom textures to be added.

## Ports
Some ports may be part of RetroArch as a core, but in this section is made to reflect the PORTS section in EmulationStation.

| Port |  Core/Emu  | ROM Path  |  Extension | 
|-|-|--|---|
|2048|2048|
|CANNONBALL|cannonball|ports/cannonball/|.game .88|
|CAVESTORY|nxengine|ports/CaveStory/|.exe|
|COMMANDER KEEN|Commander Genius|ports/cgenius/games/keen1<br/>...<br/>ports/cgenius/games/keen9|.exe .ck|
|DIABLO|devilutionx|ports/diablo/|diabdat.mpq|
|DINOTHAWR|dinothawr|
|DOOM|prboom| ports/doom/ |.wad .pwad .iwad|
|DOOM 2|prboom| ports/doom2/ |.wad .pwad .iwad|
|DUKE NUKEM 3D|eduke32|ports/eduke/ |.rts .grp|
|FLASHBACK|reminiscence| ports/reminiscence/ |.map .aba .seq lev|
|HYDRA CASTLE LABYRINTH*| Hydra Castle Labyrinth | ports/hcl/ | create a "/data" directory under "/ports/hcl" and copy the files from [this link](https://github.com/ptitSeb/hydracastlelabyrinth/tree/master/data) into it |
|MR. BOOM (Bomberman Clone)|Mr.Boom|
|TYRIAN|OpenTyrian|ports/opentyrian/|Content of [tyrian21.zip](https://github.com/opentyrian/opentyrian/wiki/Downloads#other)|
|PRINCE OF PERSIA|SDLPoP|
|QUAKE|tyrquake|ports/quake/id1/|.pak|
|RICK DANGEROUS|xrick|ports/xrick/|data.zip|
|VVVVVV|VVVVVV|ports/VVVVVV/|data.zip|

*Experimental: the game is not in a fully playable status.

If a game is not listed here you can check the community contribution section.


However we evaluate every user port contribution, for more information check here: https://github.com/fewtarius/351ELEC/wiki/Contributing-to-351ELEC#contributing-community-built-packages

## Community built packages

This is an incomplete list of the community contributed packages, the full raw list can be found [here](https://github.com/351ELEC/351ELEC/blob/main/metadata/packages.cfg).

|Game name|port name|Notes|
|---|---|---|
|Cave Story|cavestory|
|Drastic|drastic|See the [systems section](https://github.com/351ELEC/351ELEC/wiki/Supported-Emulators-and-Ports#low-performance-systems)|
|Solarus|solarus|[Download the games](https://www.solarus-games.org/en/games) and put them into roms/solarus folder|
|Block Attack|blockattack|
|Return to Castle Wolfenstein|iortcw|[Guide](https://github.com/JohnnyonFlame/handheld-iortcw/wiki/Installation---ArkOS)|
|The Ur-Quan Masters|uqm|
|RPG Maker|easyrpg|Put your RPG Maker 2000/2003 games into roms/easyrpg/gamename, other versions or RPG Maker are not supported yet.|
|SuperTux|supertux|
|C-Dogs|cdogs-sdl|

This packages are releases as-it-is, however you may join our [Discord](https://discord.gg/6XH8Q8RS) to have a chance to discuss them.
You may also request a port however your request may also be turned down so please do not be upset if this does happen.
You can even [contribute](https://github.com/351ELEC/351ELEC/wiki/Contributing-to-351ELEC) and port your favorite game.

## Collections

*For these the extensions are the same as the others above for each system*

| Platform |  Core/Emu  | ROM Path  |
|---|---|---|
|CPS1|fbalpha2012, **fbneo**, mame2003_plus, mame2010, mba_mini|cps1
|CPS2|fbalpha2012, **fbneo**, mame2003_plus, mame2010, mba_mini|cps2
|CPS3|fbalpha2012, **fbneo**, mame2003_plus, mame2010, mba_mini|cps3
|NINTENDO GAME BOY HACKS|**gambatte**, mgba, tgbdual, gearboy, vbam, vba_next|gbh
|NINTENDO GAME BOY COLOR HACKS|**gambatte**, mgba, tgbdual, gearboy, vbam, vba_next|gbh
|NINTENDO GAME BOY ADVANCE HACKS|**mgba**, gpsp, vba_next, vbam|gbah
|NINTENDO ENTARTAINMENT SYSTEM HACKS|fceumm, **nestopia**|nesh
|NINTENDO SUPER NINTENDO HACKS|**snes9x**, snes9x2010, snes9x2002, snes9x2005_plus|snesh
|SEGA GAME GEAR HACKS|**gearsystem**, genesis_plus_gx, picodrive|gamegearh
|SEGA GENESIS HACKS|**genesis_plus_gx**, picodrive|genh

***

# BIOS 
Some platforms need bios files, these should go in /storage/roms/bios.
You can check which bios you’re missing directly on your device by pressing START, Games Settings, Missing Bios.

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

# Hidden systems: ScummVM, Ports, and MS-DOS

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

### MS-DOS Disk images
DosBOX Pure can mount disc images from inside .dosz files: CD images (ISO or CUE) and floppy disk images (IMG/IMA/VHD).
The system will automatically mount the first found disk image as the A: or D: drive.
Additional disks can be loaded or swapped by using the Disc Control menu in RetroArch.
The start menu also offers the option to mount or unmount an image.

# Pico-8

### Set Up:
1) Download the pico-8 binary for Raspberry Pi from https://www.lexaloffle.com/games.php?page=updates
2) Un-zip that file and copy the following files to /storage/roms/pico-8:
   - pico8
   - pico8_dyn
   - pico8.dat
3) Add any manually downloaded pico-8 carts (aka .png or .p8 files) to "_storage/roms/pico-8_" 
   - There are 2 options for this depending on how you prefer things to work
   - If you prefer to start games directly from ES and don't need to see them in splore:
     - Add your .png or .p8 files directly to _"storage/roms/pico-8"_
   - If you prefer to be able to start games from ES **AND** be able to see them in splore
     - Create a folder called "_/storage/roms/pico-8/carts_" and store your .png or .p8 files there.
4) Turn on the display of Pico-8 in ES by doing the following
   - Press start while in ES to open the main menu
   - Scroll to Game Collection Settings, and press A
   - Select Systems Displayed, and press A
   - Scroll to Pico-8 and press A
   - Press B repeatedly to back out to the main menu and EmulationStation will refresh

After doing the above you will be able to (1) start your pico-8 games directly from ES **or** (2) start pico-8 splore by selecting "Start Pico-8" (Using option 2 will open pico-8 without a game loaded which you can use to view your games or download more games directly if you are on wifi)

### Additional Notes:
- Controller Mapping:
  - X is = to the B button on the 351 gamepad
  - O/Z is = to the A button on the 351 gamepad
  - Start/Menu is = to the Select button on the 351 gamepad
- To quit pico-8 and go back to ES:
  - if you started your game directly from ES then press the select button and choose shutdown from the menu
  - if you started pico-8 through "Start pico-8" then highlight a game in the splore menu, press the select button, choose "options" then choose "shutdown pico-8"

***

## What Doesn't Run
* SONY PLAYSTATION 2
* SONY PLAYSTATION 3
* SONY PLAYSTATION 4
* NINTENDO GAMECUBE
* NINTENDO 3DS
* NINTENDO WII/U
* MICROSOFT XBOX (any)
* ATARI JAGUAR
* ANYTHING NEWER

## Ending Notes
You can also view this (WIP) spreadsheet with information for each core, as well as if it requires bios or not: https://docs.google.com/spreadsheets/d/1T962LmL0ci7Hs88TZT3iMtqdvzug4tL3ayTb0uoxijQ

## Credit
Thank you to @XargonWan, and the 351ELEC community for putting this page together.
Thank you to EmuELEC for the sources.