## Reporting Bugs
* Check you are using latest stable version, only stable versions are supported.  If you are using a nightly build, do not open an issue.  Report the findings in the development channel #distribution found in the 351ELEC [discord](https://discord.gg/bmXtCt88Tz).
* Check the existing issues to see if your bug has already reported.  If it has been reported, do not open another bug report.  If it is not reported, use a template and fill it out completely.  Issues opened without using the templates will be closed.
* Be patient, as we are volunteers and working on the project in our spare time.

## Building 351ELEC from Source
Building 351ELEC from source is a fairly simple process. It is recommended to have a minimum of 4 cores, 16GB of RAM, and an SSD with 200GB of free space. The build environment used to develop 351ELEC is Ubuntu 20.04, your mileage may vary when building on other distributions.  Building using Docker is also [supported](https://github.com/fewtarius/351ELEC/tree/main/tools/docker).
```
sudo apt update && sudo apt upgrade

sudo apt install gcc make git unzip wget xz-utils libsdl2-dev libsdl2-mixer-dev libfreeimage-dev libfreetype6-dev libcurl4-openssl-dev rapidjson-dev libasound2-dev libgl1-mesa-dev build-essential libboost-all-dev cmake fonts-droid-fallback libvlc-dev libvlccore-dev vlc-bin texinfo premake4 golang libssl-dev curl patchelf xmlstarlet patchutils gawk gperf xfonts-utils default-jre python xsltproc libjson-perl lzop libncurses5-dev device-tree-compiler u-boot-tools rsync gnutls-bin

git clone https://github.com/351ELEC/351ELEC.git 351ELEC  

cd 351ELEC

make clean

make world
```
The make world process will build a 32bit and 64bit userland and generate a 64bit image which will be located in 351ELEC/release. Follow the installation steps to write your image to a microSD for testing.

## Contributing Code
First, thank you.  As a volunteer project, maintaining a project like this can be difficult.  Any contributions are greatly appreciated.  If you are contributing there are a few guidelines that need to be followed for your contribution to be accepted.

* We recommend that you work in a feature branch in your own fork, and that you submit pull requests of tested changes to the main branch for integration.
* Code contributions are to be licensed as GPLv2 or later and marked when possible.
* All package contributions must be marked with the appropriate license for the package in package.mk.  If the package license is not included in the licenses directory, please include it with your pull request.

## Setting up the environment
We created some instructions to build your ubuntu toolchain, it's still a WIP but should work fine, you can find this documentation [here](https://gist.github.com/XargonWan/6f4b3115ab316ffa33537783d8580903).

## Building Your Contribution
When you are ready to test your package you can use the 'build' script located in the scripts folder.  If your world environment is not up-to-date, the script will build all of the package dependencies before building the package.

### Example:
```
351ELEC$ ./scripts/build packages/games/libretro/dosbox-pure
```

To install the package into the image root, use the 'install' command.

### Example:
```
351ELEC$ ./scripts/install packages/games/libretro/dosbox-pure
```
> Before submitting a contribution it should build and install properly in your test environment.
## Contributing Community Built Packages
351ELEC will have support for a community package repository starting with v1.0.7.  Contributing a package is simple, but there are a few requirements.  Please note that all packages should be submitted as pull requests to the repository.

### Community Catalog Schema
The community catalog is stored in this repository at /metadata/packages.cfg.  It is a plain pipe delimited text file which uses the following schema.
```
{PACKAGE NAME}|{PACKAGE URL}|{SHA256SUM}
```
> Packages must not contain spaces in the package name.
#### Example Submission
```
my_application|https://github.com/myaccount/myrepo/releases/download/1/my_application.zip|d06489dcf04c602ddacc6f80b2809e6d25fd6298c461966e666e19d3188e04be
```

### Package Schema
The community repository accepts only .zip files and they are required to conform to the following schema.

| Script | Function | Location |
|----|----|----|
| install.sh | Installing your port or software | Package Root |
| uninstall.sh | Uninstalling your port or software | Package Root |
| hashes | sha256sums of binaries | Package Root |
| system-packagename.png | Image (ports only) | Anywhere |
| system-packagename-thumb.png | Thumbnail (ports only) | Anywhere |
| application data | The application and its data | Anywhere, including external |

The package must unzip to a subdirectory equal to the package's name in the repository.  If the package in the repository is 'my_application' then the installation files are expected to be found located at 'my_application/(un)install.sh' after extracting.

#### Example Package
The first package added to the repository may be used as an example to help determine how to develop your package.

| Package | Repository |
|----|----|
| Drastic | https://github.com/fewtarius/packages |

### Installing and Uninstalling
Your package is expected to integrate with the rest of the system and require minimal user intervention, unless additional data/packs are required for operation.

* All licenses must be followed.  Failure to follow a license will result in being disallowed from contributing to this repository.
* You may pull packages from external sources, as long as they are well supported, hashed, and validated.
  * Use well known sources such as GitHub.  Do not use forums, etc.
  * Include sha256 checksums in the package zip and use them to validate binaries and all external data during installation.
* You are expected to clean up 100% of your package remnants except for user data on uninstall.
* Use the proper tools for integration with the system, such as xmlstarlet to add content to a system or gamelist.xml.
* Use tests to ensure that your install and uninstall do not create errors.
* If it is not your data, do not touch it.  Failure to follow this rule will result in being disallowed from contributing to this repository.
* Package all required libraries.  If you do not know what libraries you need, do not submit until you do.
* Ensure there is a start script for your application, and that it uses LD_LIBARY_PATH to reference your libraries first.
> All packages will be reviewed prior to accepting and merging the request.
### Integration
You may use xmlstarlet to add and remove your application from the appropriate system XML files.  Here's an example.

#### Adding your Application
```
CFG="/storage/.emulationstation/es_systems.cfg"
xmlstarlet ed --omit-decl --inplace \
        -s '//systemList' -t elem -n 'system' \
        -s '//systemList/system[last()]' -t elem -n 'name' -v 'myapplication'\
        -s '//systemList/system[last()]' -t elem -n 'fullname' -v 'My Application'\
        -s '//systemList/system[last()]' -t elem -n 'path' -v '/storage/roms/myapplication'\
        -s '//systemList/system[last()]' -t elem -n 'manufacturer' -v 'Me'\
        -s '//systemList/system[last()]' -t elem -n 'release' -v '2020'\
        -s '//systemList/system[last()]' -t elem -n 'hardware' -v 'portable'\
        -s '//systemList/system[last()]' -t elem -n 'extension' -v '.zip .ZIP .pak .PAK'\
        -s '//systemList/system[last()]' -t elem -n 'command' -v "/emuelec/scripts/$START_SCRIPT %ROM%"\
        -s '//systemList/system[last()]' -t elem -n 'platform' -v 'myplatform'\
        -s '//systemList/system[last()]' -t elem -n 'theme' -v 'myapplication'\
        $CFG
```

#### Removing your Application
```
CFG="/storage/.emulationstation/es_systems.cfg"
xmlstarlet ed -L -P -d "/systemList/system[name='myapplication']" $CFG
```
