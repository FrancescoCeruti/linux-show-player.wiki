### Dependency

The Plugin depends on [OLA - Open Lighting Architecure] (https://www.openlighting.org/). If OLA is not installed the Plugin will not work and is not shown in Lisp.

### Module purpose

This plugin sends ArtNet Timecode over a running OLA session. It can be used to trigger lighting cues on lighting desks or lighting software which supports ArtNet Timecode, such as Chamsys MagicQ or others. The goal is to sync your light with audio you play in LisP. It works similar to the Chamsys winamp Plugin, which only works under windows. Search for "Chamsys MagicQ winamp" on youtube to get more information on this topic.

### How it works

#### Preferences
Preferences > Timecode Settings
**Enable:** checks if OLA is available and enables the Plugin
**Timecode Format**: choose which type of timecode is send, this has to match with the timecode format used by the receiving software 

#### Settings for Media Cues
Edit Cue > Timecode
**send ArtNet Timecode:** if active, selected media cue will send its position as timecode
**replace HOURS by static track number:**  if active, HOURS field in the timecode will be overwritten by a static number. This can be used to distinct between different tracks in your lighting software.
**track number:** this number overwrites HOURS of the timecode