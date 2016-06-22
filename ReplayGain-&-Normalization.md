**Version**: _0.4_

### Module purpose

This module provide a simple utility to calculate a [Normalized](https://en.wikipedia.org/wiki/Audio_normalization)/[ReplayGain](https://en.wikipedia.org/wiki/ReplayGain) volume for media cues. The values are used as `Normalized Volume` for the [volume element](Media settings#volume), if a ReplayGain value is already stored in the media-file metadata (e.g ID3 tags) it will be used. **The original file is left untouched.**

### How to use

Via `Tools > ReplayGain / Normalization` menu the following options are provided:
 * **Calculate**: Open a dialog to set some option and start the calculation
 * **Reset all**: Reset to 0dB the normalized volumes of all cues
 * **Reset selected**: Reset to 0dB the normalized volumes, only for the selected cues

![Linux Show Player - ReplayGain dialog](https://raw.githubusercontent.com/wiki/FrancescoCeruti/linux-show-player/media/replay_gain_dialog.png)

 * **ReplayGain**: Use ReplayGain normalization using the reference value in dB SPL (89 is the standard default)
 * **Normalize**: Use a simple normalization to the reference value in dB (0 is the maximum value)
 * **Only selected cues**: self explaining
 * **Thread number**: Number of concurrent/parallel calculations (default to the cup cores)

_Notice that the process may require some time, depending on the CPU, the number and size of the files involved._