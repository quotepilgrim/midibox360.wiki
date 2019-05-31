Here are some configuration files I've written for controllers that won't work with the default ones. You can copy all the contents of one of them and replace the contents of your configuration file (whose location is mentioned in the README), or just the `[controls]` section and replace that.

Note that these are all for Windows, despite what their names may suggest. I am unable to test midiBox360 in macOS.

**8BitDo SN30 Pro**:
  * [Xinput mode](https://gist.github.com/quotepilgrim/82ddc69d7f16a45eaca37540515eaf29)
  * [Dinput mode](https://gist.github.com/quotepilgrim/17b860b7aba01fe0cf619b0f75a4d1eb)
  * [macOS mode](https://gist.github.com/quotepilgrim/ad609ac6ded2e65b8207cd2ee6823726)

midiBox360 doesn't recognize the SN30 Pro if it's connected using its Switch mode. Granted, there aren't many reasons one would want to use that mode on a PC.

**GameSir G4s**:
  * [Android mode](https://gist.github.com/quotepilgrim/5b2a40050e6ea277e9a0037253837f8b) (You can put the controller in this mode by turning it on by holding Home&nbsp;+&nbsp;A)

Though it has only been tested with the device mentioned, the configuration above should work for any GameSir controller and just about any generic bluetooth controller designed to work with Android devices.