**Version:** _0.4dev_

### What is a Cue?

Cues are the main component of every show/session.
There are multiple types of cues able to perform different tasks, those can be subdivided in two main categories,
playback cues, and action cues, the first ones are usually related to some media file or stream, the second ones are usually used to accomplish more complex interaction (e.g. start multiple cues at one), fading other cues parameters or interact to external devices or application using standard protocols.

A cue can be _started_ to perform its task, _stopped_ or _paused_ to interrupt this task, when possible.

Cues can have a duration, after started those cues stay in a running state, in this state a cue can be stopped or paused and restarted, when allowed.
Cues without a duration (or with a 0 duration) execute their task instantly.

### Playback Cues
#### Media Cue

Media cues allow you to playback audio<sup name="a1">[1](#f1)</sup> files, those files can be located on the computer disk or can be remote (url).
Any media cue always have a non 0 duration and can be both paused and stopped.

A media cue doesn't playback directly the media, but rely on other components, those can be configured adding and removing effects or controls (e.g. volume, equalizer, speed).

_Video playback support will be added in a future version_

### Action Cues
#### Collection

As the name suggest those cue allow to execute multiple cues at once, for each cue a different action can be specified. 

#### Stop All

This cue simply stop all the running cues, alternately can be configured to pause instead of stopping, when the pause is not supported a cue is stopped.

#### Seek Action

This cue allow to seek a media cue to a specified point, if the cue is stopped this cue do nothing.

#### Volume Control

A Volume Control cue allows to trigger a volume change/fade-in/out on a selected media cue.  

#### MIDI Cue

A MIDI cue allow to send a MIDI message to the MIDI output device used by the application (can be selected in the application preferences).
The following messages are supported:

* `note_on`
* `note_off`
* `control_change`
* `program_change`
* `polytouch`
* `pitchwheel`
* `song_select`
* `songpos`
* `start`
* `stop`
* `continue`

***

_<a name="f1">[1]</a>: Any media file that contains audio can be used (only the audio will be reproduced) [↩](#a1)_