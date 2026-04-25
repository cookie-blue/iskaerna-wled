# ISKÄRNA WLED Mod

This repo documents how to convert an [IKEA ISKÄRNA table lamp](https://www.ikea.com/de/de/p/iskaerna-tischleuchte-led-bunt-10492479/) into a [WLED](https://wled.me)-controlled lamp.

The stock electronics are simple enough that the original controller can be replaced with an ESP32. The result is a lamp that keeps its original RGB LED hardware while gaining the usual WLED control options.

## Parts

- IKEA ISKÄRNA table lamp
- ESP32 board of your choice
  - An `ESP32-C3` fits well
- 24 V to 5 V voltage regulator
  - Example: `DD4012SA` (i just had that one laying around)
- Hookup wire
  - Using different wire colors helps a lot during reassembly
- Soldering tools and basic hand tools

## Before you start

- This is a hardware mod, so you are doing it at your own risk

## Disassembly

1. Remove the screw on the back of the lamp head and open it.

   [![Back side of the head](img/01_thumb.jpg)](img/01.jpg)

2. Remove the screw on the bracket and slide the PCB carrier out.

   You may need to tilt the base slightly so the button clears the housing.

   [![PCB bracket](img/02_thumb.jpg)](img/02.jpg)

   (The photo is from a later stage, so your board will have fewer wires at this point.)

3. Remove the button cover. It is optional, but it tends to fall out anyway. Remove the power socket as well.

   [![Base with PCB removed](img/03_thumb.jpg)](img/03.jpg)

   [![Base with power socket removed](img/04_thumb.jpg)](img/04.jpg)

4. Desolder the original microcontroller and power regulator.

   [![PCB with controller and regulator highlighted](img/05_thumb.jpg)](img/05.jpg)

   The original regulator can't power an ESP32 but might work if you're going for a different Chip. I think it's capable of providing around 100mA.

## Wiring

### LED channels

1. Solder wires to the RGB LED signal test points in the middle of the board.

   [![Back of the PCB with wires on the test points](img/06_thumb.jpg)](img/06.jpg)

2. Connect those signal wires to the ESP32.

   The wiring shown here uses GPIP 5, 6 and 7

   [![ESP32 with the LED wires attached](img/07_thumb.jpg)](img/07.jpg)

### Power

1. Connect the new 24 V to 5 V regulator directly to the lamp's 24 V input. (red wire)
2. Connect regulator ground to ground.
3. Connect regulator 5 V output to the 5 V rail on the board. (yellow wire)

### Button

1. Connect `GPIO8` on the ESP32 to the original button pad where the stock controller was connected. (white wire)
2. Add the small jumper wire from the button to the nearby resistor as shown.

   [![Front side of the PCB with the added wiring](img/08_thumb.jpg)](img/08.jpg)

   (no, The jumper in the photo does not short the button.)

## Reassembly

1. Trim a small section of the PCB bracket to make room for the new wiring.

   [![PCB bracket with material removed](img/09_thumb.jpg)](img/09.jpg)

2. Reinstall the board, then throw the ESP32 and regulator into the base.

   [![Everything assembled inside the base](img/10_thumb.jpg)](img/10.jpg)

3. Make sure the ESP32 is flashed before fully closing the lamp.

## WLED setup

Configure the three LED channels in WLED using the GPIOs you wired above.

![WLED LED GPIO setup](img/11.jpg)

Configure the original lamp button and the on board button of the ESP32 in WLED as well.

![WLED button GPIO setup](img/12.jpg)

## Notes

- GPIO numbers in this README match the wiring shown in the photos
- If you use a different ESP32 board, choose pins that make sense for your layout and for WLED
- The blue base visible in one of the photos comes from this [printable riser remix](https://www.printables.com/model/1109116-iskarna-riser-remix)
