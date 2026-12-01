> [!CAUTION]
> # ⚠️ REPOSITORY OBSOLETE - MOVED TO NEW REPO
> **This repository is no longer maintained and is now obsolete.**
> 
> Active development of the new version has moved to:
> ###  [https://github.com/jenish094/ivrecomp](https://github.com/jenish094/ivrecomp)


GTA4Recomp
GTA4 (USA) copy of the game was used for this

GTA4RecompLib - The config files, gamefiles and the compiled ppc.
GTA4Recomp/ - The runtime, the actual hard bit. I will be using xenia and parts of UnleashedRecomp in order to build this. obviously, this cant even be copy pasted from anywhere since its specific to GTA4. That sucks.

As goes for most of the files and other projects, the GTA4Recomp folder will have many files made by other sources including reverse engineering projects, other recompilations and primarily, marathon and unleashedrecomp.

My sources are in docs/SOURCE.md which probably isnt updated yet but I have a list of all my sources on an unsaved notepad file and I will add all of them before the end of this project.

The code is referenced primarily as Fernando_Recomp as i don't want any of the code to be called gta4 so i dont risk a DMCA

pre-extracted rpf files are required in the form of 

common.rpf -> common/
xbox360.rpf -> xbox360/
audio.rpf -> audio/
default.xex

The Xbox 360 folder that may already be in the ISO is NOT required and WILL conflict with the game. only add these 3 folders and xex file into GTA4RecompLib/private


Build not working, failing to build XenonRecomp which causes ppc_config.h to be missing. Path for Xenon/Xenos needs to be updates to tools directory somewhere
