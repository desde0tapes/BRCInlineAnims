## BRCInlineAnims

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2f38a452-d22d-4574-8c97-f53fb1b16f5e" />


### BunchOfEmotes, Base emotes for Inline Skating, Inline Idle, Inline Boosting + Running!

---

Had to give one of my favorite movestyles some luv! Introducing **BRCInlineAnims** plugin.  

This plugin enables you to use any basegame, softBounce or BunchOfEmotes animation you have as:

* —✰ **Idle Inline Animations!**
* —✰ **Skate (Run) Inline Animations!**
* —✰ **Boosting on ground Inline Animations!**
* —✰ **On Foot Run Animation!** *BONUS!*

—✰ **BunchOfEmotes, base game animations and the "softBounceX" animations compatible!**

In other words, I tried to address the stuff NewTrix is currently lacking! And yes its totally compatible with NewTrix too!

---

<img width="722" height="582" alt="gjiwa4ijgjwiga" src="https://github.com/user-attachments/assets/f033bdb9-5931-4185-9828-dbf9e141f348" />

—✰ **Idle Inline Animations**

<img width="722" height="582" alt="rd6" src="https://github.com/user-attachments/assets/bcdf847b-60a7-4f24-9f5d-adc3553c9635" />

—✰ **Skate (Run) Inline Animations**

<img width="722" height="582" alt="jhjhjk" src="https://github.com/user-attachments/assets/b4ab5897-1480-46ed-bac3-6a377976ef48" />

—✰ **Boosting on ground Inline Animations**

<img width="722" height="582" alt="ki4gjiwaj4g" src="https://github.com/user-attachments/assets/8ccc8c2e-01ff-4dfb-8778-c56a2363fbc0" />

—✰ **On Foot Run Animations** ***BONUS!***



---
## WHATS NEW? NEW FEATURES IN LATEST VERSION:

### NEW NEWTRIX PATCHES

1. no more idle animator error when jumping off a grind after doing a custom grind animation.

2. no more on-foot bug when descending a vert

3. live air inline tricks!

---

### UPDATE INSTRUCTIONS
Replace the old `.dll` with the new one.

### INSTRUCTIONS
Drop the folder with the plugin `.dll` into the location:  

`BepInEx\plugins\BRCInlineAnims\`  

![Installation Directory](https://archive.org/download/igaj3wig/igaj3wig.png)

Start the game once, and restart. Thats it! It uses the same "configuration style" as NewTrix.  
Reference your desired animations in the slots.

**TIP:** If you want to use the default inline skating or default run, just use the default values `"run"` for them, OR toggle the use vanilla options on them! For the default idle just use `"idle"`.

Adjust the YOffset if needed (usually anything from the default value or anything from `0.077-0.13` on most characters looks fire), if your character is a model from community that has skates included (like Niko's Coin with Skates), just set it to `0`.

Uhh dont reccomend altering the Delay values unless you want to.

### KNOWN BUG IN OLDER VERSIONS:

Uncompability with Millenium Winterland:

Using Millenium Winterland used to get the idle animations on inline broken, so it auto disables on start. And prints a log about it in the logfile.

How the Bug looked in previous versions with Millenium Winterland and BRCInlineAnims:
![Known Bug](https://archive.org/download/akrk3wark/akrk3wark.png)

In the newest version, now it will just disable BRCInlineAnims on start and print the log with the notice to avoid the broken animations.

### FAQ
**Do other characters can see it on ACN?**  
For this time, no, its just local, its not fully unpacked for multiplayer but probably soon.
