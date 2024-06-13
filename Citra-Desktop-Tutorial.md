### Disclaimer

This tutorial is only for the CITRA Desktop citra
- It's no longer possible to download citra official due to the discontinuation of this emulator, we advise you to find a link to download it, we will not provide any link of downloading.
- The tutorial is divided into steps (like Step 1 Download Stuff), and each step has sub-steps (like 1. Download Kuriimu...).   
  If you want you random to work properly, no step must be skipped, otherwise your random will be incomplete or will not work!  
  You can't skip steps! Sometime you can skip sub-steps only if it says you have the right  
- When a text is between quotation marks it's to focus the text, never put quotation marks in the name of your folders/files
- Do not confuse, when I use .fa I mean a file, when I use _fa I mean a folder.
- The tutorial is done on a Windows version, I recommend that you activate them: 1) open a file explorer and do this
![image](https://github.com/Tiniifan/YKWrandomizer/assets/30804632/d4a6b61d-ca69-412e-97eb-38551318a194)

### Step 1 Download Stuff
1. Download Kuriimu: https://github.com/IcySon55/Kuriimu/releases/tag/v1.0.15
2. Download UltimateGalaxyRandomizer: https://github.com/Tiniifan/UltimateGalaxyRandomizer/releases/latest/download/UltimateGalaxyRandomizer.exe
3. Download and install Winrar (if you don't have it): https://www.win-rar.com/start.html?&L=10
4. Now you can extract kuriimu-v1.0.15-47d7462b.rar with winrar, you get 3 applications kuriimu, karameru and kukki and lots of files, we will use this application later

### Step 2 Dump your game
> If you're using a translation patch and your translation patch is supplied as a .fa files,  
> you don't need to dump your game! Go to step 2.5
1. Run Citra
2. On Citra do a right Click on your IEGOGALAXY game and click on "Extract romfs"
3. Wait... 
4. When it's done Citra open a new window with the content of galaxy game
5. Copy ie6_a.fa and ie6_b.fa
6. Create a new folder in a safe path (a location you can easily access)
7. Rename the new folder to "Galaxy Random"
8. Click on "Galaxy Random"
9. Create a new folder in "Galaxy Random"
10. Rename the new folder to "ExtractedRomFs"
11. Paste ie6_a.fa and ie6_b.fa in ExtractedRomFs folder
> If you don't see your IEGOGALAXY game on citra:
> 1. Create a new folder 
> 2. Rename it "Rom 3ds"
> 3. Put all your roms in the folder
> 4. Run citra
> 5. On Citra click on "Add new game path" and select your "Rom 3ds" folder. Now citra can load all your roms in the home!

### Step 3 Extract .fa content
1. Run Karameru.exe (from kuriimu-v1.0.15-47d7462b folder)
2. On Karameru Open ie6_a.fa (from Galaxy Random/ExtractedRomFs)
3. On Karameru do a right click on ie6_a.fa and select "Extract ie6_a_fa"
4. Wait the extract process
5. When it's done, on Karameru open ie6_b.fa (from Galaxy Random/ExtractedRomFs)
6. On Karameru do a right click on ie6_b.fa and select "Extract ie6_b_fa"
7. wait the extract process
8. When it's done, go to Galaxy Random/ExtractedRomFs/ie6_b_fa/data/img folder
9. Open mini.xb on karameru
10. On Karameru do a right click on mini.xb and select "Extract mini_xb"
11. Wait the extract process, when it's done on karameru click on Tools > Compression > Level 5 > Decompress and select gds_pack.pck (from Galaxy Random/ExtractedRomFs/ie6_a_fa)
12. On karameru Open gds_pack_pck.decomp.pck
13. On karameru do a right click on gds_pack_pck.decomp.pck and select "Extract gds_pack_decomp.pck..."
14. Now all your files are ready, I recommend to make a copy of the extractedromfs folder, it will save your time if you want to do a new random

### Step 4: Randomize your game
1. Run UltimateGalaxyRandomizer, if you have a warning from your antivirus, allow the file is a fake positive (the file is 100% clean, if you don'ttrust stop the tutorial)
2. On UltimateGalaxyRandomizer click on Open and select your extractedromfs ((from Galaxy Random/ExtractedRomFs)
3. Choose your options, when you have selected all your options click on "Randomize (Save)" button
4. Wait... (if you have an error during the random process, join the discord)
5. The random process take almost 1 minute without player swap and 2-3 minutes with player swap, if you exceed 5 minutes close the application and retry the tutorial
6. When it's done the application says "done", you can close the application

### Step 5 Replace mini.xb
1. Run Karameru
2. On karameru open mini.xb (from Galaxy Random/ExtractedRomFs/ie6_b_fa/data/img)
3. On karameru do a right click on mini.xb and select replace, after select confirm button
4. Karameru says "replaced x files" (x is just a random number)
5. Save and wait
6. When it's done close karameru

### Step 6 Repack gds pack
1. Run Karameru
2. On karameru open gds_pack_pck.decomp.pck (from Galaxy Random/ExtractedRomFs/ie6_a_fa)
3. On karameru do a right click on gds_pack_pck.decomp.pck and select replace, after select confirm button
4. Karameru says "replaced x files" (x is just a random number)
5. Save and wait
6. When it's done close karameru and open a new karameru
7. On the new Karameru click on Tools > Compression > Level 5 > Compress > LZ10 and select your gds_pack_pck.decomp.pck 
8. Karameru open a new file explorer, if you have a file nammed gds_pack.pck delete it and save your new file with gds_pack.pck name
9. Go to Galaxy Random/ExtractedRomFs/ie6_a_fa folder, copy gds_pack.pck to Galaxy Random/ExtractedRomFs/ie6_b_fa folder

### Step 7 Repack .fa
1. Close Karameru and open a new Karameru
2. On Karameru open ie6_a.fa (from Galaxy Random/ExtractedRomFs)
3. On karameru do a right click on ie6_a_fa and select replace, after select confirm button
4. Karameru says "replaced x files" (x is just a random number)
5. Save and wait
7. On Karameru open ie6_b.fa (from Galaxy Random/ExtractedRomFs)
8. On karameru do a right click on ie6_b_fa and select replace, after select confirm button
9. Karameru says "replaced x files" (x is just a random number)
9. Save and wait

### Step 8: Patch your game
1. Copy ie6_a.fa and ie6_b.fa (from Galaxy Random/ExtractedRomFs)
2. Run Citra
3. On Citra right click on your Galaxy game, and click on "Open mod location"
4. Citra open a new file explorer
5. Create a new folder called "romfs"
7. Paste ie6_a.fa and ie6_b.fa
8. Your game is randomized!