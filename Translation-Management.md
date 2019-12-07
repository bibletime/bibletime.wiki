This page is supposed to describe how to use our toolchain to manage translations via Transifex.

### Prerequisites

You need a locally installed and configured [transifex client](http://docs.transifex.com/client/). Your user account needs to have the required privileges for the [bibletime project](https://www.transifex.com/bibletime/bibletime/).

### Pulling current translations from transifex and regenerating the documentation

* Call `tx pull -f` to download the current state of all existing translation files to `i18n`. The -f (force) is
 needed to ensure all files are downloaded. The use of tx timestamp to do the download is not reliable because of
 git timestamps.
* To pull a new translation for language xy, use `tx pull -l xy`. Only translations with at least 30% of GUI strings translated should be in the repository.
* Translations in a new language for a given resource can be pulled via `tx pull -l xy -r which_resource`. See `.tx/config` for a the resource names. This will create new file(s) for the given language.
* Now call `make messages howto handbook` to generate the translation cache and documentation files in the available languages. If you encounter XML errors in the docbook files, you need to fix or remove the offending translation entries directly on transifex and repeat the process to re-download and regenerate the files until the XML structure is valid. This can happen if tags or entities are misspelled, or if < and > signs are not escaped.

### Pushing current state to transifex

This is required if there have been changes in the source strings / documents.

* Call `make messages howto handbook` to generate current versions of the language source files in `i18n/*/*.pot`.
* Call `tx push -s` to upload the current source files to transifex to make the strings available to our translators.
  You may have to use the -f (force) option to ensure all data is uploaded to Transifex. Before doing this check to make sure that Transifex does not have new data since you last pulled it.

