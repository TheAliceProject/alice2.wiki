### Changing preferences including Language Selection doesn't work on Alice 2.6 Windows

User may not have permissions to make any changes to the Program Files directory if it is a computer managed by a school or company.
Try to install or drag Alice 2.6 to a different directory (eg. Desktop?) instead of program files.
OR delete the file named first_run.txt in the ETC directory. THEN change preferences again.



### Installation generates "the required file "Alice Style.py" in ".... Alice 2.5 \ Required \ resources \ English" could not be found." error message
 
This bug is generated from how the OS displays the default or English language, and if the language preference setting for your machine is not English.
 
For example, in a German OS language default setting, English is Englisch, so Alice will look for the /Resources/Englisch folder rather than the Resources/English folder. The can be fixed fixed by renaming the English folder to Englisch.
 
**Windows**
Open the Required folder in the Alice 2 folder in Program Files 
Open the Resource folder
Rename the English folder. 
 
**Mac**
Right-click on the Alice 2 application icon in the Applications folder 
Open the Contents folder 
The Required folder in the Contents folder
Open the Resource folder
Rename the English folder.

### Can't progress through the whole tutorial 
On Page 69 of the Penguin Tutorial, if you click on the black space above and below the picture, Alice throws an error
Starting tutorials with the Properties or Functions tab in focus in the World's details will cause the tutorials to break

### Alice is lagging and unresponsive or has locked up
Alice does not handle large worlds (in terms of hard disk space) well.  Alice gradually slows down after continued use
There are times when Alice "lags" because the computer operating system is performing other tasks / housekeeping. 

The easiest way to resolve this issue is to save your world and restart Alice.  We definitely recommend doing this occasionally especially when working with Alice for long periods of time or on very large files.  This will free up memory that we can't release while you are still using Alice.  General recommendations:

1. Save your worlds often.
1. Save multiple versions of your world (i.e. world_v1, world_v2, world_v3 and so on).
1. It is not a bad idea to quit Alice and restart every couple of hours.

When Alice is in a under-performing state it is possible that an object may be added from the gallery to a scene, and yet the object tree will not be updated to reflect the addition. When you add an object to a scene, take time to make sure that the appropriate tile is also added to the object tree. If not, save your world as a new version, quit Alice, restart Alice, and attempt to reopen the world you just saved. If it does not open, then open an older version of the world.

### Disappearing object in Scene Setup on Mac OS X version of Alice 2
When moving an object around the scene by clicking-and-dragging it, the object disappears from view, going off to infinity.  This happens when the mouse is moved beyond the boundaries of the Scene View window. The information reported from the Mac OS about the mouse location no longer makes sense to Alice, and it cannot effectively render the location of the object in the scene. The easy workaround is to click on Undo, and then very slowly move the object.  As an alternative, use one-shot methods for movement and location of objects. 
 
### Tool-tip persistence on Mac OS X version of Alice 2
By default, tool-tips (the yellow boxes of explanation that appear when the mouse hovers over different elements of the Alice interface) are enabled in the Edit: Preferences: Seldom Used menu tab. On the Mac OS X version of Alice 2, if a tool-tips has popped up, and you <CMD-TAB> to the next application, the tool-tips does not disappear but will persist in front of the other application. To eliminate the tool-tips pop-up, <CMD-TAB> back to Alice, and move the mouse to a place so that the tool-tip disappears. You may also wish to disable tool-tips in the Edit: Preferences: Seldom Used menu tab.
     
### Using the File menu: Export Video command does not always work
There is a file menu option for exporting an Alice world to video. This option works well if there are no sound clips in the animation. Unfortunately with sound, our exporter does not recognize that an animation may be over, because the background music may still be playing. For example, if I have a 45 second animation, but I am using as background music a 3 minute and 15 second sound clip, then our exporter will want to record all 3 minutes and 15 seconds. In general the built in video compilation within Alice has been difficult to maintain across all OS so we have started to recommend that you us screen capture to create videos of your worlds.  We have created a how to for the free software OBS that you can find [here](http://www.alice.org/resources/how-tos/recording-and-sharing-alice-worlds/).
 
### Alice won't play my sound file even though it is a supported format
Alice can play most but not all mp3 and wav files.  We have not found a good way to easily determine what the difference is for files to work or not work  We have found that simply opening and saving them in Audactity resolves this issue most of the time.  Open your sound file in Audacity and save your file as either a .wav or a .mp3.  We have created a "How to" for this [here](http://www.alice.org/resources/how-tos/changing-file-formats-in-audacity/). If for some reason the .mp3 still does not work, save the file as a .wav. 

### The record sound button is not working
The "record sound" button of the Mac version of Alice does not work. We recommend recording the sound in an audio editor such as Audacity saving it as a .wav or .mp3, and importing it into your project.  We have created "How to" videos on how to do this [here](http://www.alice.org/resources/how-tos/creating-custom-audio-in-audacity/).

### A sub part of a character is no longer attached in the object tree
When dealing with a character like Girl, my students accidentally dragged a subpart off the main character when selecting it in the object tree. When they do this it creates a separate object for that subpart and disassociates it from the Girl. Is there an easy way to reattach the separated arm back to the girl in the object tree? Appreciate any advice.
--Clayton Ruff, Instructor, Pulaski Technical College.

If this happens, the arm acts like it is still attached to the body(F or example, turn the girl, the arm still turns with it). Also, creating a "right arm move" command in my first method, will appear as right arm move and not girl.body.right arm move. The world can be saved and reloaded, although this does not rebuild the object tree. It seems that this bug does not create big problems for the actual execution of the world. Let us know if your experience is different.  However, the arm cannot be "reattached" to the appropriate location in the object hierarchy of object tree,  although the object thinks the arm is still attached.  One work around, is to right-click in the object tree section of the Alice IDE - not on any particular object - and select the "create new group". This will create a folder in the object tree, which can be renamed, and the object, and all of the "detached" parts, can be moved into this folder. This will have no affect on any code that is already created.