## Pipeline

Media cues consist in a pipeline, in which each element outputs to the next. The pipe order can be rearranged, and processing elements can be added/removed by pressing the `Change pipe` button.

![Media Settings](https://raw.githubusercontent.com/wiki/FrancescoCeruti/linux-show-player/media/media_settings.png)  |  ![Media Settings](https://raw.githubusercontent.com/wiki/FrancescoCeruti/linux-show-player/media/media_settings_change_pipe.png)
:-------------------------:|:-------------------------:
 Elements settings         | Choose elements

## Input elements:

Feed the pipeline with data

### URI Input

Read and decode data from a URI (usually a URL), can be a local file or a remote one (eg: http://docs.gstreamer.com/media/sintel_cropped_multilingual.webm)

 * `Source`: the URI to look for data (a "find file" button is provided for searching local files)
 * `Buffering`: buffering options (for slower random access media such as a network file server):
   * `Use Buffering`: enable buffering;
   * `Attempt download on network`: attempt to download the entire file on disk;
   * `Buffer size`: buffer size in bytes, -1 will use the default value;

### Auto Src

Get the audio from the system-default input device (eg: microphone), no option is provided

### Plugins elements

Used for audio-processing or data-probing, in some case the order can affect the results

### Fade

Allow to add fade-in and fade-out when the media is `started`, `paused` or `stopped`.

 * `Fade In`:
   * `Duration`: the fade duration in seconds (in the UI as "Time")
   * `Curve`: the fade-in curve (in the UI as "Exponent")
     * _Linear_
     * _Quadratic_
     * _Quadratic2_
 * `Fade Out`:
   * `Duration`: the fade duration in seconds (in the UI as "Time")
   * `Curve`: the fade-out curve (in the UI as "Exponent")
     * _Linear_
     * _Quadratic_
     * _Quadratic2_

### Volume

Allow to change the volume level, or mute the media.

 * `Volume`: volume level in dB (can be muted)
 * `Normalized Volume`: parameter used by other components (e.g. ReplayGain) to normalize the volume level without affecting user values, you can only reset the value (to 0dB).

### 10 Bands Equalizer

Allow to equalize the media with 10 frequency bands [30Hz-15KHz].

### dB Meter

Allow external component to get the current level, used for UI visualization.

 * `Time between levels`: millisecond between one extracted value and the next _low values will use a lot of CPU_
 * `Peak TTL`: Time To Live of decay peak before it falls back (in milliseconds)
 * `Peak falloff`: Decay rate of decay peak after TTL (in dB/sec)

### Speed

Speedup or slowdown the media, without affecting the pitch.

### Custom Element

Allow to manually create a custom GStreamer bin using the framework syntax, some instruction and example can be found [here](https://github.com/FrancescoCeruti/linux-show-player/wiki/GStreamer-Custom-Element).

### Pitch

Allow to change the media pitch by semitones.

### Compressor/Expander

Provide [Dynamic range compression](https://en.wikipedia.org/wiki/Dynamic_range_compression).

 * `Type`:
   * _Compressor_
   * _Expander_
 * `Curve shape`: Selects how the ratio should be applied
   * `Hard Knee`: smooth
   * `Soft Knee`: hard
 * `Ratio`: Ratio that should be applied
 * `Threshold`: Threshold until the filter is activated (in dB)

### Audio Pan

Allow to control stereo panorama (left <-> right).

**When used the audio output will be forced to stereo**

## Output elements

Push data to an output device

### Auto sink

Use the system-default output device, no option is provided.

### ALSA sink

Output to an ALSA device
 * `ALSA device`: the output device to be used (parsed form asound configuration file)

### PulseAudio sink

Output to the default pulseaudio output device, no option is provided.

### Jack sink

Output to [Jack](http://www.jackaudio.org/) server
 * `Server name`: the Jack server to connect to;
 * `Edit connection`: open a dialog that allow to change channel connections;

Note that:
 * **Unless the cue is created with `Jack sink` as output, by default channels are all disconnected**
 * **The connections to Jack are opened/closed when the cue start/stop**
 * **If no instance of a Jack-server is found a new one is started**
