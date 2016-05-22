**Version:** _0.4_

### What is a Cue?

Cues are the main component of every show/session.
There are multiple types of cues able to perform different tasks, those can be subdivided in two main categories, _playback cues_, and _action cues_, the first ones are usually related to some media file or stream, the second ones are usually used to accomplish more complex interaction (e.g. start multiple cues at one), fading other cues parameters or interact with external devices or application using standard protocols.

A cue can be _started_ to perform its task, _stopped_ or _paused_ to interrupt the task, when possible.

Cues can have a duration, when started those cues stay in a running state, in this state a cue can be stopped or paused and restarted, when allowed.
Cues without a duration (or with a 0 duration) execute their task instantaneously.

#### Cue options

To access cue options, a dialog is provided, in this dialog different kind of options can be shown.<br \>
This dialog can be accessed by right-clicking the cue, then `Edit cue...`.<br/>
Two basic group of options are provided for all the cues (excluding plugins):

 * **Appearance:** Visual options **(some of them can be ignored by the layout)**
   * **Cue name:** The name that identify the cue
   * **Cue description:** A text for writing notes about the cue
   * **Font size:** The font used to display the name
   * **Font color:** The color of the font used to display the nam
   * **Background color:** The background color of the cue
 * **Controller:** Keyboard shortcuts and midi assignations for the cue.
 * **Cue:** General options for the cue
   * **Pre wait:** Add a delay before the cue is started
   * **Post wait:** Delay before `Next action` is executed
   * **Next action:** What to do after `Post wait` **(can be ignored by the layout)**
     * _Do Nothing:_ You know ...
     * _Auto Next:_ Execute the next cue
     * _Auto Follow:_ When the cue end, execute the next cue (`Post wait` value is ignored)
  * **Pause:** If supported, the default action when a cue is running is pause instead of stop

-------------------------------------

### Playback Cues

#### Media Cue

Media cues allow you to playback audio<sup name="a1">[1](#f1)</sup> files, those files can be located on the computer disk or can be remote (url).

A media cue doesn't playback directly the media, but rely on other components, those can be configured adding and removing effects or controls (e.g. volume, equalizer, speed).

_Video playback support will be added in a future version_

![](https://raw.githubusercontent.com/nodiscc/dropbin/master/media-cues.png)

The top-left color indicator in each Media cue shows the playback state:

   * Grey: Stopped
   * Green: Playing
   * Orange: Paused


##### Options

 * **Media cue:** General media options
   * **Start time:** Time to skip from the media beginning
   * **Stop time:** Time to skip before the cue end
   * **Loop:** Number of repetitions after first play (-1 is infinite)
 * [**Media settings:**](Media settings) Media options provided by the backend

-------------------------------------

### Action Cues

#### Collection

As the name suggest this cue allow to execute multiple cues at once, for each cue a different action can be specified. 

##### Options

 * **Edit Collection:** Add/Remove cues to the collection, for each cue a specific action can be set

-------------------------------------

#### Stop All

This cue simply stop all the running cues, alternately can be configured to pause instead of stopping (when the pause is not supported cues are stopped).

-------------------------------------

#### Seek Action

This cue allow to seek a media cue to a specified point.

##### Options

 * **Seek Settings**
   * **Cue:** The target media-cue (a button is provided to select the target)
   * **Seek:** The time to reach when seeking the media

-------------------------------------

#### Volume Control

A Volume Control cue allows to trigger a volume change/fade-in/out on a selected media cue.  

##### Options

 * **Volume Settings**
   * **Cue:**  The target media-cue (a button is provided to select the target)
   * **Volume:** The volume to reach (between 0.00 and 10.00, 1.00 is 100%)
   * **Fade:** Volume fading options
     * **Duration:** The volume fade duration in duration (if 0 the change is instantaneous)
     * **Curve:** The fade curve

-------------------------------------

#### MIDI Cue

A MIDI cue allow to send a MIDI message to the MIDI output device used by the application (can be selected in the application preferences).

##### Options

 * **MIDI cue**
   * **Message**: Set the message type to send and it's parameters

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

-------------------------------------

#### Command Cue

This cue allow to execute a shell command, until the command runs the cue is `running` and can be stopped, doing so the command is terminated. When the command fail an error is shown.

To see the command output, LiSP should be launched from a terminal, and the discard output option must be disabled.

##### Options

 * **Command Cue**
   * **Command:** the command line to be executed (as in a shell)
   * **Discard output:** if enabled (the default) the command output is discarded

For examples of commands to control external programs, see [Example commands](Example commands).

---------------------------


### Moving/copying cues in the Cart view

You can move cues on the Cart View grid using `CTRL+Drag&Drop`  
You can copy (duplicate) cues on the Cart View grid using `SHIFT+Drag&Drop`

### Selecting/Editing multiple cues

You can select all cues at once using `Edit  > Select All` (`CTRL+A`), or toggle selection state of any cue by right-clicking on them and clicking `Select` (`CTRL+Left-Click` on the cue).  
While multiple cues are selected, click `Edit > Edit selected media` (`CTRL+SHIFT+E`), then change the appropriate options. Changes will be applied to all selected cues.

_<a name="f1">[1]</a>: Any media file that contains audio can be used (only the audio will be reproduced) [↩](#a1)_