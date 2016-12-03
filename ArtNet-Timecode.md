**Only in version 0.4.2 (currently in development)**

### Plugin Purpose
This plugin can be used to send the timecode of your running audio files over ArtNet to trigger cues inside a lighting control software or lighting desk which support ArtNet Timecode such as "Chamsys MagicQ". This plugin works is meant as a alternative to the Chamsys Winamp plugin, which doesnt work under Linux. To get an general idea what is this all about, have a look here [Chamsys Winamp Control](https://www.youtube.com/watch?v=Wu1iPkdzMJk).

In order to work, this plugin needs [OLA](https://www.openlighting.org/ola/) installed and a running OLA session on your computer. 

### How to use
First make shure, that OLA is up and running. [http://localhost:9090](http://localhost:9090) gives you the OLA interface.

### Timecode Preferences
![Timecode - Preferences](https://raw.githubusercontent.com/wiki/FrancescoCeruti/linux-show-player/media/timecode_preferences.png)

To enable and setup the plugin go to _File > Preferences > Timecode Settings_.

* **Enable Plugin:** enables the plugin
* **High Resolution Timecode:** enables sending every single frame, to get more exact timing
* **Timecode Format:** choose between SMPTE, FILM and EBU. The format has to match the timecode used by the software, which receives the timecode.

### Timecode Cue Settings
![Timecode - Cue Settings](https://raw.githubusercontent.com/wiki/FrancescoCeruti/linux-show-player/media/timecode_cue_settings.png)

For media cues you can decide if it sends timecode or not. This can be set in the _Cue-Settings > Timecode_ Tab.

* **Enable ArtNet Timecode:** enables sending timecode for this cue
* **Replace HOURS by a static track number:** if checked, the HOURS field in the timecode is replaced by a static number, which can be used to identify which track currently sends timecode to your lighting software. If you work with multiple cuelists on your lighting desk you than can choose the following setup as example: cuelist 1 refers to track 1 and uses HOUR=1, cuelist 2 refers to track 2 and uses HOUR=2 and so on)