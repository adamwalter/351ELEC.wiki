# Welcome to the 351ELEC wiki!

351ELEC is an open source firmware developed for the Anbernic RG351P/M/V.

_Join Our Community:_ https://discord.gg/bmXtCt88Tz

## Features
* A 64bit Firmware optimized for the RG351P/M/V.
* Fully Open Source with a wonderful community of users, contributors and helpers.
* An up-to-date and fresh user interface.
* Optimized defaults allowing you to pick up and play.
* Integrated scraper for getting images and videos.
* Game videos screensaver option.
* Online updates including access to multiple release channels ranging from stable to daily builds.
* Package manager to install and update games and themes.
* An EXFAT games partition easily accessible from Linux, Windows and MacOS.

## Installation
* Download the latest img.gz image from [https://updates.351elec.org](https://updates.351elec.org/releases/daily/).
* Open your favorite image writer (we will use [balenaEtcher](https://www.balena.io/etcher/) as an example).
* Click on "select image" and select the image you've just downloaded.
* Click on "select drive" and choose your target µSD card.
* Click on "flash", make yourself a coffee, wait a bit and you're set!
Pop your µSD card into your RG351P/M/V, 351ELEC should create your games partition and reboot. You're good to go.
> ### Notes
> * As previously mentioned, 351ELEC will expand the storage and games partitions on first boot and then reboot to configure the firmware.
> It's normal for this process to take a minute or two.  After setting up for the first time, subsequent boots will be much faster.
> RG351V users may use a large MicroSD in the first socket, or a smaller MicroSD with a larger card in the second socket. The second card must have a single partition or whole card formatted with EXFAT, or EXT4. FAT filesystems are not supported as it lacks support for filesystem features in use by 351ELEC. NTFS is not currently supported and may be added in a future release.

## Getting Help

If you have general questions or if you need help, join us on Discord: https://discord.gg/bmXtCt88Tz

For bug reports and feature requests, use one of the templates on the issues tab.  The more information you provide, the easier it will be to assist.  Please note that issues opened without using a form will be closed.  Please do not use the issue tracker for technical support, or your issue will be closed.
