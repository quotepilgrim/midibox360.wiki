What follows are instructions on how to work around the issue with the right trigger mentioned in the README:

* Install [FreePIE][1] and [vJoy][2].

* Save [this][3] script as `xvjoy.py` anywhere you like.

* Open the script in FreePIE and follow the instructions at the top of the script before running it.

* Change the value of `right_trigger` in midiBox360's configuration file to `"axis_5"`, and the value of `joystick` to whichever number corresponds to the vJoy device;
  * it should be either `0` or `1` if you have exactly one controller connected and one vJoy device enabled, depending on which one is detected as the first device.

* Run the script, then run midiBox360. The controller should now be working correctly. From this point on, you should always run the FreePIE script alongside midiBox360.

If the value of `joystick` does not match the vJoy device, midiBox360 may fail to run or close itself when you press a button on your controller.

[1]: https://andersmalmgren.github.io/FreePIE/
[2]: http://vjoystick.sourceforge.net/site/
[3]: https://pastebin.com/Gh8dCztf