**Version:** _0.4_

_TODO_

## Pipeline

Media cues consist in a pipeline, in which each element outputs to the next. The pipe order can be rearranged, and processing elements can be added/removed by pressing the `Change pipe` button.

## Input elements:

Feed the pipeline with data

#### URI Input

Read and decode data from a URI (usually a URL), can be a local file or a remote one (eg: http://docs.gstreamer.com/media/sintel_cropped_multilingual.webm)

 * `Source`: the URI to look for data (a "find file" button is provided for searching local files)
 * `Buffering`: buffering options (for slower random access media such as a network file server):
   * `Buffering`: enable buffering;
   * `Attempt download on network`: attempt to download the entire file on disk;
   * `Buffer size`: buffer size in bytes, -1 will use the default value;

#### Auto Src

Get the audio from the system-default input device (eg: microphone), no option is provided

### Plugins elements

Used for audio-processing or data-probing, in some case the order can affect the results

#### Fade

_TODO_

#### Volume

_TODO_

#### Equalizer-10bands

_TODO_

#### DbMeter

_TODO_

#### Speed

_TODO_


#### Personalized

_TODO_

#### Pitch

_TODO_

#### Compressor/Expander

_TODO_

#### Pan

_TODO_

#### Speed

_TODO_

### Output elements

Push data to an output device

#### Auto sink

Use the system-default output device, no option is provided.

#### ALSA sink

Output to an ALSA device
 * `ALSA device`: the output device to be used (parsed form asound configuration file)

#### PulseAudio sink

Output to the default pulseaudio output device, no option is provided.

#### Jack sink

Output to [Jack](http://www.jackaudio.org/) server
 * `Server name`: the Jack server to connect to;
 * `Edit connection`: open a dialog that allow to change channel connections;

**Unless the cue is created with `Jack sink` as output, by default channels are all disconnected**

**If no instance of a Jack-server is found a new one is started**
