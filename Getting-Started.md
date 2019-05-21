Here is how to get started with using OpenSWE1R from a fresh game installation.

If you don't own the game, you can download the demo version for free. Follow the instructions for the demo version for more information.

You should have a working installation of OpenSWE1R afterwards.

---

**Table of contents**

- [Option 1: Installing the demo version](#option-1-installing-the-demo-version-)
- [Option 2: Installing from disc](#option-2-installing-from-disc-)
- [Option 3: Installing from GOG.com](#option-3-installing-from-gogcom-)

---

## Option 1: Installing the demo version <img align="right" width="50px" height="50px" src="https://upload.wikimedia.org/wikipedia/commons/1/13/Incomplete-document.svg" alt="Demo">

1. Follow the [[Build Instructions]] to build OpenSWE1R for your platform.

2. [[Download an installer ("racerdemo.exe") for the Windows webdemo version|Game Versions]] and copy it to your "build/" folder. Its md5sum should be `f5c003fa7f7f6b0dc4b10f5e1d89c293`.

3. Find "cabextract" for your platform.
It is available on most platforms package manager, but [can also be downloaded from its official website](https://www.cabextract.org.uk/).

4. Run `cabextract -L racerdemo.exe` to extract the games files.

5. You don't need "racerdemo.exe" anymore after this step, so it can be deleted.

6. Run your previously built "openswe1r" binary to start the game.

## Option 2: Installing from disc <img align="right" width="50px" height="50px" src="https://upload.wikimedia.org/wikipedia/commons/5/5d/Etiquette_cd-rom_01.svg" alt="Disc">

1. Follow the [[Build Instructions]] to build OpenSWE1R for your platform.

2. Mount the disc and open it with your file manager. The disc should contain a folder called "gnome/".

3. Copy all files and folders from the "gnome/" folder to your "build/" folder.

    *This step assumes that all filenames are lowercase on your disc. If this is not the case, then you might have to rename all of them to lowercase to make OpenSWE1R work. See issue [#43](https://github.com/OpenSWE1R/openswe1r/issues/43)*

4. You don't need the disc anymore, so you can eject it now.

5. Run your previously built "openswe1r" binary to start the game.

## Option 3: Installing from GOG.com <img align="right" width="50px" height="50px" src="https://upload.wikimedia.org/wikipedia/commons/3/3c/Gog-logo-2014.svg" alt="GOG.com">

*This is currently experimental! Please follow issue [#142](https://github.com/OpenSWE1R/openswe1r/issues/142) for the latest compatibility information*

1. Follow the [[Build Instructions]] to build OpenSWE1R for your platform.

2. Buy and download your [game files from GOG.com](https://www.gog.com/game/star_wars_episode_i_racer).

3. Clone our modified innoextract repository and check out the correct branch, then build it:
    ```
    git clone https://github.com/immi101/innoextract.git
    cd innoextract
    git checkout gogextract
    mkdir build
    cd build
    cmake ..
    make -j 4
    ```

4. Run innoextract to extract your game files:
    ```
    ./innoextract -g -L setup_star_warstm_episode_i_-_racertm_1.0_\(20431\).exe -d out
    ```
    The `-d out` specifies the subdirectory into which to unpack the files, and is entirely optional.

5. Change into the game's root directory (e.g. `cd out` if you used the `-d out` option above) and run the following commands:

    *(for Windows: use `copy` instead of `cp -r`)*

    ```
    cp -r __support/save/* ./
    cp -r app/save/* ./
    ```

6. Move the "data/" folder and "swep1rcr.exe" to your to your "build/" folder.

7. You don't need any other of the GOG.com files anymore, so they can be deleted.

8. Run your previously built "openswe1r" binary to start the game.