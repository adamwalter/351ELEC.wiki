**FAQ / Frequently Asked Questions**

**Q: PSX controls doesn't work**<br>
A: [Solution](https://github.com/351ELEC/351ELEC/wiki/Getting-to-Know-351ELEC#playstation-default-controls).

**Q: My ROM is not working or getting stuck during BIOS Intro**<br>
A: If your rom does not start or crashed during BIOS Intro, you can try to activate the *"Skip BIOS Intro"* option or disable the *"Use BIOS File if Found"* option.
If available, both options can be found if you enter the **RetroArch menu -> Quick Settings -> Options**.

**Q: I set a shader/overlay but they're not showing**<br>
A: RGA scaling prevents them to show, you have to choose one or the other, so check that RGA scaling is turned off for that system/game.

**Q: I cannot see the ◯◯ system**<br>
A: Your system rom's folder is empty or the system is hidden, more info [here](https://github.com/351ELEC/351ELEC/wiki/Getting-to-Know-351ELEC#scummvm-ports-and-ms-dos).

**Q: I flashed 351ELEC but I have no games partition**<br>
A: That partition is created at the first boot, so insert your SD inside your console and boot it once, that boot will be longer than a normal boot.

**Q: I don't have DRASTIC DS Emulator**<br>
A: Due to licensing issues DRASTIC isn't installed by default but it's available as downloadable package, in order to install it press **START -> Updates & Downloads -> Packages**.

**Q: Brightness problem: it's always 100% after the reboot**<br>
A: Seems like to be an hardware issue, however we found a possible fix: shut the device completely off, power it back on holding the power button for a few seconds. Test the brightness. Be sure not to set the brightness in RetroArch.

**Q: How to save the game?**<br>
A: You have many options to do that depending on the system you're playing, but generally those are the main ways:
- **NATIVELY**: Saving from inside the game if it's supported, varies depending on the game/system.
- **SAVESTATE**: Saving a save state SELECT+R1 (load with SELECT+L2), you can check all the hotkeys [here](https://github.com/351ELEC/351ELEC/wiki/Getting-to-Know-351ELEC#retroarch-default-hotkeys), however I would not rely on 100% on this solution: a good idea is to use the save state AND the native saves (see above).
- **AUTO SAVE**: Enabling auto save/load game inside the system/game options, that will save the game when you quit and reload it when you open it the next time. Please be aware that if you force quit (turn off, reset, [kill the game process](https://github.com/351ELEC/351ELEC/wiki/Getting-to-Know-351ELEC#killing-the-game-process)) will not save your game. The best way is to use the [correct hotkey](https://github.com/351ELEC/351ELEC/wiki/Getting-to-Know-351ELEC#retroarch-default-hotkeys) to quit.

**Q: Is it possible to backup before reflashing?**<br>
A: Yes, take a look [here](https://github.com/351ELEC/351ELEC/wiki/Getting-to-Know-351ELEC#backups-and-identity).