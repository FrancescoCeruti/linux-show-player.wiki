**Linux Show Player provide internationalization (i18n) support, the "official" translation way is to use [crowdin](https://crowdin.com).**

Details about translations and translators can be found on the project [homepage](https://crowdin.com/project/linux-show-player)

If you want to add your language here you will find some guideline and a simple how-to.

## Guidelines

 - Currently new translations can only be included via a new release, depending on the development state I may decide to create a release for new (completed) translations.
 - On crowdin multiple version can be translate, only the more relevant branch will be included, this should
help speed up the translation process.
 - If you have some doubt/question ask on the [gitter chat](https://gitter.im/linux-show-player/linux-show-player) or [this issue](https://github.com/FrancescoCeruti/linux-show-player/issues/38)
 - I will not wait forever for translations, if possible I'll try to contact the translators
 - Only languages with enough translated strings will be included

## How To Translate (Crowdin)

1. Login/Register to crowdin, it's possible to use various authentication methods (Github, Google, ...)
2. Go on the Linux Show Player [homepage :house:](https://crowdin.com/project/linux-show-player)
3. Choose your language. If your language is missing, make a request for it :+1: 
4. Start translating, right now there're no access limitation, this might change
5. Crowding will manage the rest for you

#### You can take a look at their [documentation :book:](https://support.crowdin.com/)

## How To Translate (Manually)

If you cannot (or don't want) to use the method above follow this instructions.

### Requirements

All the tools should be provided by your distro:
* pylupdate5
  * ArchLinux: provided by the pyqt5 package 
  * Debian/Ubuntu: `pyqt5-dev-tools`
* Qt5 Linguistic
  * ArchLinux: `qt5-tools`
  * Debian/Ubuntu: `qttools-dev-tools`

Now you need a copy of the Linux Show Player source code:
* _For an existing version_: download the source code from the release page
* _Git version_: download the source from the main repository page or clone it
* _Preferred way_: if you know how, create a fork on github, so that you can send pull-requests

### Generate empty translation (.ts files)

To create a new file for LiSP you need to run the following command when in the source code root-folder:
`./i18n_update.py <locale-code(s)>`
where <locale-code(s)> should be replaced by the target language locale, for example `it` for Italian, `fr` for French, etc...

Here a list of where you will find the .ts files:
* `lisp/i18n/` main program translation and plugins
* `lisp/plugins/<plugin>/i18n/` possible location for custom plugins translations
* **`(until 0.5)`** `lisp/modules/<module>/i18n/` modules translations

### Edit the translation file

The generated .ts file can be opened using Qt Linguistic. The official guide can be found [here](http://doc.qt.io/qt-5/linguist-translators.html) 

### Update the translation files

To update the translations file run again `./i18n_update.py <locale-code(s)>`, to remove old and obsolete entries run `./i18n_update.py -n <locale-code(s)>`.

### Including the files in LiSP

If you have forked the repo, just send a pull-request, otherwise send me the files somehow, via e-mail or link them in the translations [issue](https://github.com/FrancescoCeruti/linux-show-player/issues/38).

### Including the files manually

Can't wait? To use your translations you need to copy them in the linux-show-player installation directory.

First, you need to "release" a .qm file for every .ts, you can do that using QtLinguist, or via `./i18n_update.py -q <locale-code(s)>`

To find the installation directory, run this command `python3 -c "import site; print(site.getsitepackages())"`, the output will show the possible locations of LiSP, search for the `lisp` directory in those.

Copy the .qm files in the "same" location of the .ts files in the source code:
 * `lisp/i18n/`
 * **`(until 0.5)`** `lisp/modules/<module>/i18n/`
 * `lisp/plugins/<plugin>/i18n/`

## Suggestions and references

If you have suggestions let me know, any possible improvement is appreciated.

 * The official guide on Qt translations can be found [here](http://doc.qt.io/qt-5/qtlinguist-index.html).