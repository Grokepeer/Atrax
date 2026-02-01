# Atrax

![atrax](imgur.com image replace me!)

*A short description of the keyboard/project*

* Keyboard Maintainer: [Matteo Minardi](https://github.com/Grokepeer)
* Microcontroller: STM32F446RET6 and similarly pinned STM32
* Hardware Availability: You can produce the entire keyboard by yourself with some soldering skills.

Make example for this keyboard (after setting up your build environment):

    make atrax:default

Flashing example for this keyboard:

    make atrax:default:flash

See the [build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and the [make instructions](https://docs.qmk.fm/#/getting_started_make_guide) for more information. Brand new to QMK? Start with our [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).

## Bootloader

Enter the bootloader in 3 ways:

* **Bootmagic reset**: Hold down the key at (0,0) in the matrix (usually the top left key or Escape) and plug in the keyboard
* **Keycode in layout**: Press the key mapped to `QK_BOOT` if it is available (in the default layout it's on the backspace on Layer 1)
