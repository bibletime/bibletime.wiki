This page is supposed to describe how to use our toolchain to manage translations via Transifex.

### Prerequisites

You need a locally installed and configured [Transifex client](http://docs.transifex.com/client/). Your user account needs to have the required privileges for the ["bibletime" project in transifex.com](https://www.transifex.com/bibletime/bibletime/).

### Pulling current translations from Transifex and regenerating the documentation

* First, remove all current translations: `rm i18n/messages/bibletime_ui_*.ts i18n/handbook/handbook-*.po i18n/howto/howto-*.po`
* Then pull all translations from Transifex which are at least 25% complete: `tx pull -f -a --minimum-perc=25`
* Now call `make messages docs` in your build directory to generate the translation cache and documentation files in the available languages. If you encounter XML errors in the docbook files, you need to fix or remove the offending translation entries directly on Transifex and repeat the process to re-download and regenerate the files until the XML structure is valid. This can happen if tags or entities are misspelled, or if < and > signs are not escaped.
* Git add/rm & commit & push.

Note that it is important to run the `messages` and `docs` targets before committing, because the build system also slightly "normalizes" the retrieved translations.

### Pushing current state to Transifex

This is required if there have been changes in the source strings / documents.

* Call `make messages docs` to generate current versions of the language source files in `i18n/*/*.pot`.
* Call `tx push -s` to upload the current source files to Transifex to make the strings available to our translators.
  You may have to use the -f (force) option to ensure all data is uploaded to Transifex. Before doing this check to make sure that Transifex does not have new data since you last pulled it.

