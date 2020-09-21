# Instructions
For instructions on how to use these tools, visit [this page.](https://github.com/Zen64/WarioWorld/wiki/Audio-Instructions)

# bgm
[DSP format documentation.](https://www.metroid2002.com/retromodding/wiki/DSP_(File_Format))

The DSP files in this folder are all streamed music files, which are all using a proprietary codec (ADPCM) made by Nintendo and is used in GameCube, Wii, and certain Wii U titles. 
### Tools
[vgmstream](https://github.com/losnoco/vgmstream) is capable of decoding these files to WAV with many additional options. 

### vgmstream Instructions
x

### Audacity Instructions

This [custom build of Audacity](https://github.com/jackoalan/audacity) is capable of decoding (importing) and encoding (exporting) with proper loop points. (Tested and working with Wario World.)


***


# sfx
The four files in this folder are files that make up a MusyX project.
### Tools
[Amuse](https://github.com/AxioDL/amuse) is a tool capable of loading and creating MusyX projects.

### Amuse Instructions
(Note: Creating and importing a new MusyX project has not been tested yet.)
1. Copy the 4 files in the `sfx`folder into a new folder at your desired location.
2. Launch `amuse-gui.exe`. 
3. File -> Open Project -> Select the folder with the 4 files you copied.
4. File -> Import Groups -> Open any one of the 4 copied files.
5. 2 prompts should appear. Import WAVs -> Yes
6. In the GUI, samples will be in wario_gc -> Sound Macros and wario_gc -> Samples. Double click a file to open it, use the keyboard to play it.