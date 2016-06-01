This page is supposed to describe how to use our toolchain to manage translations via Transifex.

### Prerequisites

You need a locally installed and configured [transifex client](http://docs.transifex.com/client/). Your user account needs to have the required privileges for the [bibletime project](https://www.transifex.com/bibletime/bibletime/).

### Pushing current state to transifex

* Call `make messages howto handbook` to generate current versions of the language source files in `i18n/*/*.pot`.
