**Version:** _0.4_

### Plugin purpose
This plugin allow to create triggers based on cues events, and to assign them a specific action on another cue.

### How to use
Triggers can be added/removed and modified from the cue-settings dialog of the cue from which the event is generated (source):

![Linux Show Player - Triggers cue settings](https://raw.githubusercontent.com/wiki/FrancescoCeruti/linux-show-player/media/triggers_cue_settings.png)

_Note_ : to remove a trigger, it must be selected, to do so, click in an empty area of the trigger row.

### Events & Actions

Depending on the source and the target, the following are available:
  * **Events**
    * _Started_ : The cue is started (after pre-wait)
    * _Stopped_ : The cue is stopped
    * _Paused_ : The cue is paused
    * _Ended_ : The cue is ended
  * **Actions**
    * _Start_ : Start the cue
    * _Stop_ : Stop the cue
    * _Pause_ : Pause the cue
    * _Default_ : Execute the default action (e.g. start if in pause)

