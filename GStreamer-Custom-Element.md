One of the most used functionality of GStreamer is the ability to create pipelines from a text description, usually this is done from a CLI interface (e.g. on a terminal) using the `gst-launch` program, in LiSP it's possible to create a custom media-element using this functionality.

## Element Syntax

**From this point `element(s)` refer to a GStreamer component and not to LiSP.**

_A pipeline consists of elements and links between them_

#### Elements

_ELEMENT-TYPE [PROPERTY_1 ...]_

Creates an element of type ELEMENT-TYPE and sets the PROPERTIES.

#### Properties

_PROPERTY=VALUE_

Sets the property to the specified value. You can use `gst-inspect` to find out about properties and allowed values of different elements.

#### Links

_ELEMENT_1 ! ELEMENT_2 ! ELEMENT_3_

The simplest link is a simple exclamation mark, that links the element to the left of it to the element right of it.

### Pipeline Examples

The examples below assume that you have the correct plug-ins available.
Keep in mind that different elements might accept different formats and even the same element might accept different formats on different machines, so you might need to add converter elements like `audioconvert` and `audioresample` (for audio) in front of the element to make things work.

`audioecho delay=500000000 intensity=0.2 feedback=0.3`<br \>
Add an echo effect to the audio

`audioecho delay=20000000 intensity=0.4 feedback=0.45`<br \>
Add a reverb effect to the audio

`audiokaraoke filter-band=200 filter-width=120`<br \>
Removes voice from sound (or at least try to do so)

`audiokaraoke filter-band=200 filter-width=120 ! audioecho delay=20000000 intensity=0.4 feedback=0.45`<br \>
Remove voice from sound an (then) apply a reverb effect

---

Extracted from the [GStreamer SDK docs](http://docs.gstreamer.com/display/GstSDK/gst-launch)