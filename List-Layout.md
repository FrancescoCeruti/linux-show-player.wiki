**Version:** _0.4_

#### Cues in List Layout

The List Layout, as the name suggest, organize the cues in a (single) list

![List Layout - Main View](https://raw.githubusercontent.com/wiki/FrancescoCeruti/linux-show-player/media/list_layout_main_view.png)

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
##### Navigate the cues
To change the current cue, directional keys can be used to go up and down into the list, alternatively `Left-Clicking` the cue will set it as current.

##### Cues Execution
To execute the current cue, press `Space` (can be changed in the layout options) or use the `GO` button.

##### Cues Editing
The setting dialog for a cue can be opened in two ways: `Right-Click > Edit cue` or `Double-Click` the cue.
Cues can be selected/deselected for multi-editing with `Right-Click > Select` or `CTRL+Space`.

##### Move and Copy Cues
* `Move`: cues can be moved with a simple `Drag&Drop`
* `Copy`: cues can be copied using `CTRL+Drag&Drop`

#### Layout Options
Through the `Layout` menu in the top-bar, different options are provided:
* `Show playing`: show/hide the "Right List" and list control buttons;
* `Show Db-Meters`: show/hide the db-meters for running media-cues;
* `Show accurate time`: show/hide tens of seconds for running media-cues;
* `Show seek bars`: show/hide seek bars for running media-cues;
* `Auto-select next cue`: if disabled the next cue will not be selected automatically;

Their default values can be changed in application settings `File > Preferences` or `CTRL+P`,
additionally to the following options:
* `At list end`: define the selection behavior on the last cue when `Auto-select next cue` is enabled:
  * `Stop`: the selection doesn't change when the last cue is executed;
  * `Restart`: the selection is moved back to the first cue.
* `Go shortcut`: define up to 4 key-combination that can be used to execute the current cue, to do so, double click the edit-area, then enter your keys combinations.

![List Layout - Settings](https://raw.githubusercontent.com/wiki/FrancescoCeruti/linux-show-player/media/cart_layout_settings.png)
