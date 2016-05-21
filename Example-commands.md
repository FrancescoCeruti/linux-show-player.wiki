Examples of controlling other programs using LiSP `Command` cues.

 * Libreoffice Impress: Start slideshow `xdotool key --window "$(xdotool search --class Libreoffice | head -n1)" F5` (requires xdotool)
 * Libreoffice Impress: Next slide `xdotool key --window "$(xdotool search --class Libreoffice | head -n1)" Right` (requires xdotool)