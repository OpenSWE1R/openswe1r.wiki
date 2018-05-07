Here is how to get started with OpenSWE1R development using the Star Wars: Episode 1 Racer demo or disc version.
The demo can be downloaded for free. Follow the instructions for the demo version for more information.

## Option 1: Installing the demo version

1. Follow the [[Build Instructions]] to build OpenSWE1R for your platform.

2. Acquire the Windows webdemo installer ("racerdemo.exe") and copy it to your "build/" folder.
[[Webdemo download links can be found here|Game Versions]]. Its md5sum should be `f5c003fa7f7f6b0dc4b10f5e1d89c293`.

3. Find "cabextract" for your platform.
It is available on most platforms package manager, but [can also be downloaded from its official website](https://www.cabextract.org.uk/).

4. Run `cabextract -L racerdemo.exe` to extract the games files.

5. You don't need "racerdemo.exe" anymore after this step, so it can be deleted.

6. Run your previously built "openswe1r" binary to start the game.

## Option 2: Installing from disc

1. Follow the [[Build Instructions]] to build OpenSWE1R for your platform.

2. Mount the disc and open it with your file manager. The disc should contain a folder called "gnome/".

3. Copy all files and folders from the "gnome/" folder to your "build/" folder.

    *This step assumes that all filenames are lowercase on your disc. If this is not the case, then you might have to rename all of them to lowercase to make OpenSWE1R work. See issue [#43](https://github.com/OpenSWE1R/openswe1r/issues/43)*

4. You don't need the disc anymore, so you can eject it now.

5. Run your previously built "openswe1r" binary to start the game.

## Option 3: Installing from gog.com

*This is currently experimental!*

1. Follow the [[Build Instructions]] to build OpenSWE1R for your platform.

2. Buy and download your [game files from gog.com](https://www.gog.com/game/star_wars_episode_i_racer).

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
  The -g option (and the gogextract branch selected in the last step) adds support for GOG-style installers; without it innoextract would silently ignore most of the files in your setup .exe.  -L forces all extracted filenames to be in lowercase.  The "-d out" specifies the subdirectory into which to unpack the files, and is entirely optional.

   For newer GOG installers (at least version 20503), you will need to manually rearrange a few directories after running innoextract.  Change into the game's root directory (e.g. "cd out" if you used the "-d out" option above) and run the commands (for Linux or MacOS; use "move" instead of "mv -i" for Windows)

    mv -i __support/save/data/* data
    mv -i app/save/data/config/current data/config

5. Move the "data/" folder and "swep1rcr.exe" to your to your "build/" folder.

6. You don't need any other of the gog.com files anymore, so they can be deleted.

7. Run your previously built "openswe1r" binary to start the game. (FIXME: This step is broken because gog.com broke the CD check)

---

You should have a working installation of OpenSWE1R now. You can confirm which version of the game you have by looking at [[Game Versions]].