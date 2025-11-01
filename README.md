# T-Rex Game player/runner automaton [STM32G474RE]
Inspired by numerous automata based on a servo drive ([YouTube search](https://www.youtube.com/results?search_query=t-rex+game+arduino)). My take on it replaces the servo drive with a USB HID (human interface device) class - it's faster and extends lifespan of your spacebar :slightly_smiling_face: Let's save servos for useless machines such as [this](https://www.youtube.com/watch?v=iC91Ryc9Vy0) lovely furry monster hiding place.

![T-Rex Game player/runner automaton](/Assets/Images/t_rex_runner_in_action.jpg)

# Missing files?
Don't worry :slightly_smiling_face: Just log in to MyST and hit Alt-K to generate /Drivers/CMCIS/ and /Drivers/STM32G4xx_HAL_Driver/ based on the .ioc file. After a couple of seconds your project will be ready for building.

> [!TIP]
> The jump is triggered in synchronicity with the front of an obstacle (a single cactus or a bunch of cacti). Such a strategy is a recipe for disaster - your dino will eventually land on a succeeding cactus. Far more reasonable approach would be landing just after the obstacle. I leave it to you to redesign the algorithm to trigger jumps in synchronicity with the back of the obstacles. Have fun with improving on my initial bad idea! The main goal here for me was to encourage you to play with an STM32 USB HID middleware, therefore I stop here my journey with the tireless dino. Dino! I'm sorry for all the pain I've put you through. Please forgive me!

# The game
* [T-Rex Runner](https://trex-runner.fandom.com/wiki/T-Rex_Runner) (Fandom)
* [T-Rex Chrome Dino Game](https://chromedino.com/)
* [Dinosaur T-Rex Game](https://trex-runner.com/)

# Readings
* [Photoresistor](https://en.wikipedia.org/wiki/Photoresistor) (Wikipedia)
* [SparkFun Inventor's Kit Experiment Guide - v4.0: Circuit 1C: Photoresistor](https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-1c-photoresistor) (SparkFun)
* [Voltage divider](https://en.wikipedia.org/wiki/Voltage_divider) (Wikipedia)
* [Use STM32 as a KEYBOARD || F103C8 || USB Device HID](https://www.youtube.com/watch?v=tj1_hsQ5PR0) (ControllersTech)
* [STM32 USB HID Custom Joystick/Gamepad - Phil's Lab](https://www.youtube.com/watch?v=umkD1piCNvc) (Phil's Lab)
* [USB Human Interface Devices](https://wiki.osdev.org/USB_Human_Interface_Devices) (OSDev)
* [STM32 USB HID Mouse And Keyboard (guide)](https://damogranlabs.com/2018/02/stm32-usb-hid-mouse-keyboard/) (Damogran Labs)
* [Universal Serial Bus (USB): HID Usage Tables](https://www.usb.org/sites/default/files/documents/hut1_12v2.pdf) (USB Implementers Forum)
* [USB keycodes](https://aeb.win.tue.nl/linux/kbd/scancodes-14.html) (Andries E. Brouwer)
* [T9_L12_USBDeviceHIDKeyboard](https://gitlab.com/kurs-stm32-dla-pocz-tkuj-cych-g4/modu-9/t9_l12_usbdevicehidkeyboard) (Mateusz Salamon)
* [More videos on STM32 USB HID keyboard](https://www.youtube.com/results?search_query=stm32+usb+hid+keyboard) (YouTube)

# Call for action
Create your own [home laboratory/workshop/garage](http://ufnalski.edu.pl/control_engineering_for_hobbyists/2025_dzien_popularyzacji_matematyki/Dzien_Popularyzacji_Matematyki_2025.pdf)! Get inspired by [ControllersTech](https://www.youtube.com/@ControllersTech), [DroneBot Workshop](https://www.youtube.com/@Dronebotworkshop), [Andreas Spiess](https://www.youtube.com/@AndreasSpiess), [GreatScott!](https://www.youtube.com/@greatscottlab), [bitluni's lab](https://www.youtube.com/@bitluni), [ElectroBOOM](https://www.youtube.com/@ElectroBOOM), [Phil's Lab](https://www.youtube.com/@PhilsLab), [atomic14](https://www.youtube.com/@atomic14), [That Project](https://www.youtube.com/@ThatProject), [Paul McWhorter](https://www.youtube.com/@paulmcwhorter), [Max Imagination](https://www.youtube.com/@MaxImagination), [Nikodem Bartnik](https://www.youtube.com/@nikodembartnik), [Stuff Made Here](https://www.youtube.com/@StuffMadeHere), [Mario's Ideas](https://www.youtube.com/@marios_ideas), [Aaed Musa](https://www.aaedmusa.com/), and many other professional hobbyists sharing their awesome projects and tutorials! Shout-out/kudos to all of them!

> [!WARNING]
> Automata and automation - do try them at home :exclamation:

200+ challenges to start from: [Control Engineering for Hobbyists at the Warsaw University of Technology](http://ufnalski.edu.pl/control_engineering_for_hobbyists/Control_Engineering_for_Hobbyists_list_of_challenges.pdf).

Stay tuned :sunglasses:
