During the development of midiBox360, all controllers that were available to me were Xbox 360 ones, so the default configuration file I wrote for the program will naturally work out of the box for those. Different controllers may need some changes to the configuration, so here are some configs for the 8bitDo's SN30 Pro, which is the one controller I have that is not an Xbox controller.

If you plug the controller to your computer with an USB cable, it'll behave identically to an Xbox controller, so no changes are necessary. If connected via bluetooth, however, it'll behave diferently depending on which one of its four modes is used, so here are the changes required for each mode:

* **Switch**: midibox360 does not recognize the controller in this mode.

* **Xinput**: is almost the same as using a USB cable, but not quite. You only need to change the value of `right_trigger` to `"axis_3"`, and `right_stick_y` to `"axis_5"`. This has the advantage of solving the issue of the right trigger not working properly on Windows.

* **Dinput**: is my preferred method for this controller, as some programs fail to recognize the controler in Xinput mode. Here is the section of the configuration file with the necessary changes:

```toml
[controls]
# Controller mapping. Buttons are numbers from 0 to 31;
# Axes are values from "axis_0" up to "axis_5" (with quotes).
a_button = 1
b_button = 0
x_button = 4
y_button = 3
left_bumper = 6
right_bumper = 7
back = 10
start = 11
left_thumb = 13
right_thumb = 14

# Triggers are axes on an Xbox 360 controller, but might be buttons otherwise.
# "right_trigger" is a special case on Windows; should be set to "axis_5"
# on Linux if using an Xbox 360 controller. Check README for more info.
left_trigger = 8
right_trigger = 9

left_stick_x = "axis_0"
left_stick_y = "axis_1"

right_stick_x = "axis_2"
right_stick_y = "axis_3"
```

* **macOS**: despite of its name, this mode works fine on Windows. Here are the configuration values as they need to be for this mode:

```toml
[controls]
# Controller mapping. Buttons are numbers from 0 to 31;
# Axes are values from "axis_0" up to "axis_5" (with quotes).
a_button = 1
b_button = 2
x_button = 0
y_button = 3
left_bumper = 4
right_bumper = 5
back = 8
start = 9
left_thumb = 10
right_thumb = 11

# Triggers are axes on an Xbox 360 controller, but might be buttons otherwise.
# "right_trigger" is a special case on Windows; should be set to "axis_5"
# on Linux if using an Xbox 360 controller. Check README for more info.
left_trigger = "axis_5"
right_trigger = "axis_4"

left_stick_x = "axis_0"
left_stick_y = "axis_1"

right_stick_x = "axis_2"
right_stick_y = "axis_3"
```
(Alternatively, you may change `left_trigger` and `right_trigger` to `6` and `7` instead.)

---

If you wish to configure midiBox360 with other controllers, you can install the most recent version of Python and Pygame, and run the script at the end of [this page](https://www.pygame.org/docs/ref/joystick.html).