**Version:** _0.4dev_

#### Cues in List Layout

The List Layout, as the name suggest, organize the cues in a (single) list.

![List Layout - Main View](https://ipfs.pics/ipfs/QmPTBBQGcJ56pc4VytKZiZBrqo9LSEkLqZGpS3xr6PiXDp)

##### Top Panel
* `Top left`: we can find the `GO` button, this will execute the selected cue and go forward;
* `Top center`: some cue infos are displayed;
* `Top right`: "list control" commands are provided, those respectively stop, pause and restart all the cues in the list.

##### Left List
All the cues are shown here in a list-like view, the following column are provided:
* `(status)`: the first column show the current state of the cue running/paused/error and selection
* `#`: The cue index
* `Cue`: The cue name
* `Pre wait`: Pre wait indicator
* `Action`: Cue time indicator
* `Post wait`: Post wait indicator
* `(next action)`: What should be done after "post wait"

##### Right (Playing) List
The running media-cues are shown here, with some controls, stop, pause/restart, seek-slider

#### Layout Commands

#### Layout Options
Through the `Layout` menu in the top-bar, different options are provided:
* `Show playing`: show/hide the "Right List" and list control buttons;
* `Show Db-Meters`: show/hide the db-meters for running media-cues;
* `Show seek bars`: show/hide seek bars for running media-cues;
* `Accurate timing`: show/hide tens of seconds for running media-cues;
* `Auto-change cue`: if disabled the next cue will not be selected automatically.
