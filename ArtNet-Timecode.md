### Plugin Purpose
This plugin can be used to send the timecode of your running audio files over ArtNet to trigger cues inside a lighting control software or lighting desk which support ArtNet Timecode such as "Chamsys MagicQ".
In order to work, this plugin needs [OLA](https://www.openlighting.org/ola/) installed and a running OLA session on your computer. 

### How to use
First make shure, that OLA is up and running. [http://localhost:9090](http://localhost:9090) in your browser gives you the OLA interface.

### Timecode Preferences
IMAGE HERE

To enable and setup the plugin go to _File > Preferences > Timecode Settings_.

* **Enable Plugin:** enables the plugin
* **High Resolution Timecode:** enables sending every frames, if you need more exact timing
* **Timecode Format:** choose between SMPTE, FILM and EBU. The format has to match the timecode used in your receiving software

### Timecode Cue Settings