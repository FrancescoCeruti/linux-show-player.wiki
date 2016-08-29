Examples of `Command cues` to control other programs using LiSP:

 * Libreoffice Impress: Start slideshow `xdotool key --window "$(xdotool search --class Libreoffice | head -n1)" F5` (requires xdotool)
 * Libreoffice Impress: Next slide `xdotool key --window "$(xdotool search --class Libreoffice | head -n1)" Right` (requires xdotool)
 * VLC: Open a video in full-screen `vlc -f <video/file/path>`