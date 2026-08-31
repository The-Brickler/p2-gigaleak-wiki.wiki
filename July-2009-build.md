## Extracting
You will need the following files from the leak to extract this build:

> blobs/  
> &emsp;852_0_90b0fe8e_3a6ea6546058bfe1a396d5167a869f626e26b9118eee9c95594d08e2b87c169f.blob  
> dats/  
> &emsp;852_0_678f4a6a_ae227e4c03f23bf10cd2dc3032dd5007c699f761aec9acc63989a95787f22276.dat  
> extractor/  
> &emsp;extractor.exe  

After you have those files, open cmd.exe in the directory you downloaded to. You can run this command to extract:  
`extractor.exe blobs/ dats/ 852 0`

The build should be in a folder named "852_0" after extracting.
## Running
Running hl2.exe directly will NOT work. You need to run it with a few extra arguments. The easiest way to do this is with a batch script.  
Open Notepad and paste the following in:  
```batch
@echo off
set VGame=%~dp0
set VContent=%~dp0

hl2.exe -game portal2 -tempcontent -console
```
Save the file as "launch.bat" (not txt) right next to hl2.exe, and run the bat file to launch the game.
It's recommended to read the rest of this page to see what patches you may need.
## Patches
### High CPU Thread Patch
If your CPU has more than 32 threads, the game will fail to launch with an error. This can be fixed by using a [wrapper program](https://mikes.software/threadfix/).  
Place "hl2.wrap.exe" next to "hl2.exe", and make sure to update your "launch.bat" to point to the wrapper file instead.

### GLADoS Voice Patch
### Restore missing HL2 Assets
### Multiplayer Patches