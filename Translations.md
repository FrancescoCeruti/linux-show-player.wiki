**Version:** _0.4.1_

Linux Show Player provide multi-language support, the following translations are provided:

* English _(Native)_
* Italian

If you want to add your language below you will find a simple how-to. If you find errors/inaccuracy in the translations, or in the english version, please report them on [GitHub](https://github.com/FrancescoCeruti/linux-show-player/issues).

## How To Translate

### Introduction

New translation will be included only in a new release, depending on the development state I may decide to create a release for new translations.
Before starting:
1. Check the version you should target, if a new version is near to release it may be worth working on the development version;
2. Check if there is already someone working on the translation;
3. Ask if you have some doubt.

This can be done [here](https://github.com/FrancescoCeruti/linux-show-player/issues/38)

I will not wait forever for translations, if possible I'll try to contact the translators, if they leave some contact. If a translation become "obsolete" it will be marked as such in list above.

I'd like to include the translators names on this page and on the about dialog of LiSP, unless they don't want, so let me know what to write :)

### Requirements

All the tools should be provided by your distro:
* pylupdate5
  * ArchLinux: provided by the pyqt5 package 
  * Debian/Ubuntu: `pyqt5-dev-tools`
* Qt5 Linguistic
  * ArchLinux: `qt5-tools`
  * Debian/Ubuntu: `qttools-dev-tools`

Now you need a copy of the Linux Show Player source code:
* _For an existing version_: download the source code from the release page, **only 0.4.1 and later**
* _Developing version (git version)_: download from the main repository page
* _Preferred way_: if you know how, create a fork on github, so that you can send pull-requests

### Generate empty translation (.ts files)

To create a new file for LiSP you need to run the following command when in the source code top folder:
`./i18n_update.py <locale-code(s)>`
where <locale-code(s)> should be replaced by the target language locale, for example for France_French fr_FR, for Italy_Italian it_IT, etc...

Here a list of where you will find the .ts files:
* `lisp/i18n/` main program translation
* `lisp/modules/<module>/i18n/` modules translations
* `lisp/plugin/<plugin>/i18n/` plugins translations

### Edit the translation file

The generated .ts file can be opened using Qt Linguistic. The official guide can be found [here](http://doc.qt.io/qt-5/linguist-translators.html) 

### Update the translation files

To update the translations file run again `./i18n_update.py <locale-code(s)>`, to remove old and obsolete entries run `./i18n_update.py -n <locale-code(s)>`, **my raccomandation is to cleanup those only after you finish to update all the entries.**

### Including the files in LiSP

If you have forked the repo, just send a pull-request, otherwise send me the files somehow, via e-mail or link them in the translations [issue](https://github.com/FrancescoCeruti/linux-show-player/issues/38).

### Including the files manually

Can't wait? To use your translations you need to copy them in the linux-show-player installation directory.

First, you need to "release" a .qm file for every .ts, you can do that using QtLinguist.

To find the installation directory, run this command `python3 -c "import site; print(site.getsitepackages())"`, the output will show the possible locations of LiSP, search for the `lisp` directory in those.

Copy the .qm files in the "same" location of the .ts files in the source code:
* `lisp/i18n/`
* `lisp/modules/<module>/i18n/`
* `lisp/plugin/<plugin>/i18n/`

### Suggestions and references

If you have suggestions let me know, any possible improvement is appreciated. An almost complete guide on Qt translations can be found [here](http://doc.qt.io/qt-5/qtlinguist-index.html)