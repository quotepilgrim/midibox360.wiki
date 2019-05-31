The biggest reason for this is because all controllers that I had access to when I started developing the program were Xbox 360 ones. Controllers other than Xbox 360 ones are likely to need some changes to midibox360's configuration in order to work properly, and while I can't offer the proper configuration for most of them, I did get an SN30 Pro by 8BitDo, and since it's a really popular controller, I though I should offer some configurations for it.

If you plug the controller to your computer with an USB cable, it'll behave identically to an Xbox controller, so no changes are necessary. If connected via bluetooth, there are four different modes it can use which are fairly different from each other. Here are the changes required for each mode:

* **Switch**: midiBox360 does not recognize the controller in this mode. Of course, there aren't many reasons one would want to use that mode on a PC rather than a Switch.

* **Xinput**: is almost the same as using a USB cable, but not quite. You only need to change the value of `right_trigger` to `"axis_3"`, and `right_stick_y` to `"axis_5"`. This has the advantage of solving the issue of the right trigger not working properly on Windows.

* **Dinput**: this one is my preferred mode for this controller, as some programs fail to recognize it in Xinput mode. Here is the section of the configuration file with the necessary changes:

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

* **macOS**: despite of its name, this mode works fine on Windows (interestingly, Steam recognizes it as a DualShock 4, which you may or may not want). Here are the configuration values as they need to be for this mode:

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