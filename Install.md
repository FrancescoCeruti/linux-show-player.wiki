### Package installation

##### AppImage

You can download an [AppImage]() bundle of LiSP from the release page, once downloaded make the file executable. Now you should be able to run LiSP.

Tested on the following systems:
 * Debian 8
 * Ubuntu 16.04
 * Fedora 24

##### ArchLinux

There is an AUR package, search for _linux-show-player_.

### Manual Installation

##### Get the source

Download the archive from the release page on GitHub.

##### Install (and build) dependencies

**PyPI packages (auto-installed when using pip):**

<pre>
* mido
* python-rtmidi
* JACK-Client
* sortedcontainers
* scandir (python < 3.5)
</pre>

**Required packages for Debian (and derivatives):**

*Build:*
<pre>
* build-essentials
* python3-dev
* libffi-dev
* libportmidi-dev
* libasound2-dev
* libjack-jackd2-dev
* python3-pip
* python3-wheel
</pre>

*Runtime:*
<pre>
* python3
* python3-pyqt5
* python3-gi
* python3-setuptools
* libqt5svg5
* libqt5svg5-dev
* qttranslations5-l10n
* gstreamer1.0-plugins-base
* gstreamer1.0-plugins-bad
* gstreamer1.0-plugins-good
* gstreamer1.0-plugins-ugly
* gstreamer1.0-libav
* python3-cffi
* libportmidi0
* asound2
* jackd2
* ola
</pre>

#####Install LiSP

    # pip(3) install --pre <archive-name>

for example, to install the latest release from the downloaded zip file:
	
    # pip(3) install --pre linux-show-player-0.5.zip

or

    # git clone https://github.com/FrancescoCeruti/linux-show-player
    # pip install --pre linux-show-player/

to install the latest development version from git **(May be unstable and/or contains unfinished features)**.
