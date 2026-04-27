
## Make TX15 work as joystick in QGC
First install the latest [QGC daily build](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/releases/daily_builds.html).

By default QGC seems to register the TX15's full negative throttle as zero which breaks its calibration procedure. This can be fixed by running the following to start QGC:
`SDL_GAMECONTROLLERCONFIG="03002fb009120000544f000011010000,OpenTX TX15 Joystick,a:b0,b:b1,x:b3,y:b4,back:b10,guide:b12,start:b11,leftstick:b13,rightstick:b14,leftshoulder:b6,rightshoulder:b7,leftx:a0,lefty:a1,rightx:a2,righty:a3,lefttrigger:a4,righttrigger:a5,crc:b02f,platform:Linux" ./QGroundControl-x86_64.AppImage`

Install `jstest-sdl` tool to see what the default SDL2 config for your joystick is: [github](https://github.com/meleu/jstest-sdl)

more info found here: [github issue](https://github.com/mavlink/qgroundcontrol/issues/11017)
and here: [docs](https://github.com/mavlink/qgroundcontrol/blob/015111e24d74ca1c99229354c91ddc2f40274067/docs/en/qgc-user-guide/setup_view/joystick.md?plain=1#L181)

## AERO SELFIE H743 board info for PX4
This board seems to be a clone of either/both the MicoAir H743 or the CORVON 743v1. Both of these boards seem to have same main sensors and pinouts, but their Px4 configs have some slight differences. Notably different flash memory sizes.

The bootloader binary provided by AERO SELFIE is named `corvon_743v1_bootloader.bin` suggesting it is directly built from the CORVON 743v1 target, but the AERO SELFIE bin specifies board ID 1188 whereas the mainline PX4 CORVON board has ID 1189. This suggests the AERO SELFIE bootloader and probably firmware are built closely off of the CORVON, maybe (or maybe not) with some of their own changes. There isn't much evidence the MicoAir is closely related, other than people in amazon reviews saying it is a micoair clone.

sources:
- [AERO SELFIE firmware downloads](https://aeroselfie.myshopify.com/pages/firmwares)
- [AERO SELFIE manuals](https://aeroselfie.myshopify.com/pages/manual-books)

## Build firmware and bootloader
- go to main PX4 repo
- `make corvon_743v1_bootloader` to build bootloader, should print out the directory where the binary was built to
- `make corvon_743v1_default` to build firmware
- `make corvon_743v1_default upload` to flash firmware to connected board
- to test, open QGroundControl while board is plugged in and see if it connects, see if compass/AHRS display move when board moves, click top left corner of map display to see any error messages

### Debugging
I ran into a weird issue where after reformatting SD card and changing a few params, I was no longer able to flash the FC using `make corvon_743v1_default upload`. It would a) get stuck at "Waiting for bootloader" until I replugged the FC, and b) get stuck around 50% through the erase progress bar and never make it any further.
- reflashing the bootloader didn't help
- getting rid of param changes in `rc.board_defaults` and `rc.board_extras` didn't help
- I was able to get it to flash eventually inside QGC -> firmware, following the instructions to unplug/plug the FC in, then choosing advanced options, custom firmware file, and selecting the corvon_743v1_default firmware bin file. weirdly, QGC thinks the corvon 743v1 bootloader is a Holybro Durandal V1
- **The problem**: QGC was open while I was trying to flash via cmd line. a) happens because QGC has already acquired the tty port so the flash script can't access it unless you replug, b) happens because after some period of time with the flash script for some reason QGC is able to acquire the port and the flash script gets stuck.

## Flash bootloader using STM32 Cube Programmer on linux
### Install
- get cube programmer zip file from [stm website](https://www.st.com/en/development-tools/stm32cubeprog.html)
- unzip installer
- run `.linux` executable and walk through installer steps
- `sudo apt install libusb-1.0-0-dev`
- go to install folder, `sudo cp Drivers/rules/* /etc/udev/rules.d` to copy over their udev rules
- `sudo udevadm control --reload-rules` to reload udev rules

### Flash
- run cube programmer with `bin/STM32CubeProgrammer`
- connect flight controller over USB while pressing the boot button to connect it as a DFU device
- in top right corner, select USB option, look for a recognized DFU device and click connect
- click eraser icon button in bottom left to erase flash memory
- open file -> select the bootloader bin file you want
- click download and wait for board to flash

Sources:
- [stm thread](https://community.st.com/t5/stm32cubeprogrammer-mcus/stm32cubeprogrammer-bugs-with-linux-and-usb-dfu/td-p/731822)
- [Cube programmer manual](https://www.st.com/resource/en/user_manual/um2237-stm32cubeprogrammer-software-description-stmicroelectronics.pdf#page=13)
- [micoair install guide](https://micoair.com/flightcontroller_micoair743/)


## Connecting ELRS receiver
Harware:
- connect receiver 5v and gnd to flight controller 5v/gnd, connect Tx to Rx and Rx to Tx
- plug into one of the flight controller UARTs (I used telem 2)

ELRS setup:
- power on transmitter
- with receiver plugged into board, power cycle 3 times until light starts blinking in pulses of 2, this indicates bind mode
- go to ELRS menu in transmitter and press bind, light should go solid and transmitter should say C for connected in top corner

PX4:
- launch boardconfig tool for the flight controller you want to build: `make corvon_743v1_default boardconfig`
- arrow key navigate down to `drivers`
- go to `rc_input` and hit enter to uncheck it
- go to `RC` submenu in `drivers`
- make sure `crsf_rc` is checked (this was already done when I tried this, and it's not clear to me how to uncheck it. there is a subitem called "Inject CRSF RC" which I don't think you want)
- exit the boardconfig tool, saving when prompted
- rebuild and reflash the firmware: `make corvon_743v1_default upload`
- go to QGroundControl with flight controller connected, go to the Configure menu, go to "parameters" at the bottom
- set `RC_CRSF_PRT_CFG` to whatever UART port the receiver is plugged into (telem 2 in my case)
- set `RC_CRSF_TEL_EN` to Enabled
- restart flight controller
- go to radio menu in QGC and verify stick movements on transmitter are appearing in sliders
- run calibration in QGC radio menu

Sources:
- [PX4 CRSF guide](https://docs.px4.io/main/en/telemetry/crsf_telemetry)
- [PX4 radio guide](https://docs.px4.io/main/en/config/radio)


## MAVLink over ELRS
- flash new firmware to ELRS Tx module, ELRS Rx module, and ELRS Tx backpack
- in ELRS Tx config, set "Link Mode" to "MAVLink"
- in ELRS Tx config, set Backpack -> Telemetry to "WiFi", it should then connect to the wifi network specified in the flashed firmware
- NOTE: you need to connect to the same wifi network as was specified in the firmware (its unclear if 5G and regular are compatible) flashed to the Tx module/backpack. DO NOT try to enable wifi via WiFi Connectivity -> Enable Backpack WiFi, this enables it for flashing not mavlink

PX4:
- Set `RC_CRSF_PRT_CFG` to Disabled, set `RC_CRSF_TEL_EN` to Disabled. These are only for non Mavlink mode and will interfere with the mavlink connection trying to use telem 2 UART. **This was the problem that was causing various combinations of no mavlink over elrs and no rc control over elrs in mavlink mode**
- set SER_TEL2_BAUD to 460800 8N1 (this option didn't show up in regular QGC params window, had to use `param set SER_TEL2_BAUD 460800` in mavlink console)
- set MAV_0_CONFIG to TELEM2
- set MAV_0_RATE to 9600 B/s (also had to use mavlink console for this one)
- reboot FC

After doing all that, you should be able to see telemetry data in QGroundControl without a usb connection to the FC. You can see telemetry statistics from the Tx backpack at [http://elrs_txbp.local/](http://elrs_txbp.local/).

Problems so far:
- params not showing up in regular QGC GUI
- mavlink console `param show PARAM` not working, have to do `param show -q PARAM`, wildcards also not working
- ~~still don't see joystick inputs in QGC after doing this~~

Sources:
- [ELRS Mavlink guide](https://www.expresslrs.org/software/mavlink/#key-benefits)


## Configure TX15 transmitter to display telemetry
- go to menu -> model settings -> telemetry (icon is eye with radio waves coming from it)
- press discover new
- go to menu -> screen settings
- pick a main view to put telem on, choose a layout
- press setup widgets
- go to the widget slot you want
- select a Value widget
- click source then click the telemetry icon on the left side of the source selection menu
- choose which telemetry field to show

Sources:
- [ELRS mavlink guide](https://www.expresslrs.org/software/mavlink/#flight-controller-setup)
- Here's an image of someone doing this: [px4 thread](https://discuss.px4.io/t/displaying-elrs-telemetry-on-edgetx/48310)


## Connect ESCs and servos to flight controller
- connect ESC signal wires to M1 and M2 PWM ports on FC
- connect PWM signal wires to M3 and M4 PWM ports on FC, connect servo power and gnd to one of the ESC's power and gnd
- in QGC -> actuators configure 2 motors and 2 servos both on rudder (for simple fixed wing plane)
- in PWM MAIN set MAIN 1-4 to PWM 50 Hz, then assign motor 1 to MAIN 1, motor 2 to MAIN 2, rudder 1 to MAIN 3, rudder 2 to MAIN 4
- turn on actuator testing and make sure everything runs correctly

Problems so far:
- can't get ESC calibration to work, times out on battery connection even when I connect battery immediately
- weird behavior: PX4 doesn't seem to recognize or correctly control with just 1 ESC connected, but works fine once servo is connected too

Sources:
- [PX4 calibration guide](https://docs.px4.io/main/en/advanced_config/esc_calibration)
- [PX4 actuators](https://docs.px4.io/main/en/config/actuators)


## Connect HGLRC M100-5883 GPS
- plug in GPS, make sure Tx goes to Rx and vice versa (had to swap wires on the connector it came with)
- check for a GPS symbol on top bar of main fly view in QGroundControl
- can also check MAVLink inspector for `GPS_RAW_INT`
- it requires going outside and waiting for a minute or 2 in order to acquire satellites and get a position fix

Sources:
- [GPS manual](https://www.hglrc.com/products/m100-5883-gps)
- [connector swap tutorial](https://www.youtube.com/watch?v=0G7iIwfuaJ8)
