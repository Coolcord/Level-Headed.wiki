# Preparing the Environment
The [Unix Build Script](https://raw.githubusercontent.com/Coolcord/Level-Headed/master/Level-Headed/Build_Scripts/Unix/Compile_Level-Headed.sh) requires that both Qt and Git are installed. Wget is also recommended for downloading the build script, but it is not required. Once the dependencies are installed, simply download and run the script.

## Windows
Windows users can run the build script via a Unix environment such as [msys2](http://www.msys2.org/). Many Unix environments will have their own package managers (e.g. msys2 uses pacman), allowing for easy install of Qt, git, and wget.

## Mac
The build script is untested on Apple devices, but it should (hopefully) work if all dependencies are installed. The dependencies can be install with [Homebrew](https://brew.sh/).

## Linux
Linux users should be able to find Qt, git, and wget in their package repository. Simply install them with your distribution's package manager (aptitude, pacman, etc.).

# Compiling
Open a bash terminal and paste the following command:
```
wget https://raw.githubusercontent.com/Coolcord/Level-Headed/master/Level-Headed/Build_Scripts/Unix/Compile_Level-Headed.sh && sh ./Compile_Level-Headed.sh
```
This will download the build script and run it to compile Level-Headed. When it is complete, there should be a new folder ./Level-Headed/ where all of the compiled files will be placed.

If the build script doesn't work properly on your device, it is recommended to [compile via Qt Creator](https://github.com/Coolcord/Level-Headed/wiki/Compiling-Level%E2%80%90Headed-via-Qt-Creator).