Welcome to the midiBox360 wiki! Here you'll find some help with configuring an using the program.

### Configuring midiBox360 to use other controllers:
Although it was made with Xbox controllers in mind, midiBox360 should work with just about any game controller, as long as it is configured adequately. I personally recommend using the [HTML5 Gamepad Tester](https://html5gamepad.com/) to identify the buttons and axes of your controller in order to put the appropriate values in the cofiguration file (whose location is mentioned in the README).

With the limited testing I did, I noticed the tool mentioned above does not always identify axes in the same order as pygame does -- axis 3 and axis 5 are usually swapped with each other --, so bear this in mind when configuring your controller.

Before you write your own, I have written a few different [configuration files](https://github.com/quotepilgrim/midibox360/wiki/Configuration-files) which you may try first.