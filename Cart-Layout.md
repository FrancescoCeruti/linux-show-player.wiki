**Version:** _0.4_

#### Cues in Cart Layout

The Cart Layout organize all the cues in grid like tabs/pages, cues are shown as buttons, like in the following image:

![Cart Layout - Main View](https://raw.githubusercontent.com/wiki/FrancescoCeruti/linux-show-player/media/cart_layout_main_view.png)

If the cue provide a duration, the current cue time is shown at the bottom of the button.
Optional visual settings can be enabled/disabled via the `Layout` menu:

 * `Countdown mode`, when active the current cue time is displayed as a countdown;
 * `Show seek bars`, when active a slider able to change the current playing position of media cues (for media cues);
 * `Show Db-meters`, when active, a db level indicator is shown (for media cues);
 * `Show volume`, when active a volume percentage slider is shown (for media cues);
 * `Accurate time`, when active the cue time is displayed including tens of seconds;

#### Layout Commands

##### Adding/Removing Pages
Pages will be added automatically when needed (this behavior can be disabled), or manually, to do so two options are provided, in the top-bar `Layout > Add page` and `Layout > Add pages`, the first will add a single page (at the end), the second will show a dialog that allow to insert a custom number of pages.

To remove a page, select the page to be removed, then `Layout > Remove current page`, a confirmation dialog will be shown, if `Yes` is clicked, then the page (and cues) will be deleted.

##### Change page
Pages can be switched using the tab bar on top of the layout or directional keys.

##### Cues Execution
A mouse `Left-Click` will execute the default action of the clicked cue (e.g. if stopped, start the cue).
When `Right-Clicked` media cues will provide options to `start/stop/pause`.

##### Cues Editing
The setting dialog for a cue can be opened in two ways: `Right-Click > Edit cue` or `SHIFT+Right-Click`.<br \>
Cues can be selected/deselected for multi-editing with `Right-Click > Select` or `CTRL+Right-Click`.

##### Move and Copy Cues
Cues can be copied or moved (into free spaces) inside a page or between different pages:
 * `Move:` cues can be moved with `CTRL+Drag&Drop`
 * `Copy:` cues can be copied with `SHIFT+Drag&Drop`

#### Layout Options
In the application settings `File > Preferences` or `CTRL+P` various options are provided:

![Cart Layout - Settings](https://raw.githubusercontent.com/wiki/FrancescoCeruti/linux-show-player/media/cart_layout_settings.png)

* `Default behaviours:` some of those are the default values for the cues visual options
* `Grid size:` change how many cues are visible per page, can be changed at any time but require a restart to be applied