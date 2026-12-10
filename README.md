# MP3 Player Kit User and Assembly Guide

This project is designed to create an interactive, customizable MP3 player while introducing users to the fundamentals of electronics, soldering, audio playback, and embedded systems.

The MP3 player is designed to play a single MP3 file and includes adjustable volume, magnetic playback control, and audio reset functionality. Whether you're building a music box, an interactive display, or another audio-based project, this guide will help you assemble, operate, and customize your kit.

---

## Table of Contents

- [Features](#features)
- [Assembly](#assembly)
  - [The Microcontroller](#the-microcontroller)
  - [The Capacitor, LED, and 5V Linear Regulator](#the-capacitor-led-and-5v-linear-regulator)
  - [The Speaker](#the-speaker)
  - [The MP3 File Reader and MicroSD Card](#the-mp3-file-reader-and-microsd-card)
  - [The Reed Sensor, Resistors, and Buttons](#the-reed-sensor-resistors-and-buttons)
  - [The Battery](#the-battery)
- [Operation and Functions](#operation-and-functions)
  - [Preparing the MicroSD Card](#preparing-the-microsd-card)
  - [Playback and Volume Control](#playback-and-volume-control)
  - [Customizing the Firmware](#customizing-the-firmware)
- [Troubleshooting](#troubleshooting)
- [Other Notes](#other-notes)

---

## Features

- **Automatic Playback** – The MP3 player automatically begins playing when powered on.
- **Magnetic Playback Control** – Pause playback by bringing a magnet close to the integrated reed sensor.
- **Adjustable Volume** – Choose between four pre-programmed volume levels using the onboard input button.
- **Audio Reset** – Restart the audio by holding the input button for 2 seconds or by activating the reed sensor after the song has ended.
- **Power Indicator** – A yellow LED indicates when the system is powered on.
- **Replaceable Audio Storage** – Use the included 4 GB microSD card to store your own MP3 file.
- **Reprogrammable Microcontroller** – Modify the open-source ATtiny85 firmware to create your own playback behaviors and controls.
- **System Reset** – Manually restart the system using the onboard reset button.

---

## Assembly

You can complete the soldering steps in any order, although soldering shorter components before taller components is recommended. Install removable components and connect the battery after soldering is complete.

Always disconnect the power source before soldering, installing, or removing components.

<a id="the-microcontroller"></a>
<details>
<summary><strong>The Microcontroller</strong></summary>

<br>

The **ATtiny85** used in this project includes an optional 8-pin DIP socket, allowing the open-source firmware to be modified and re-flashed without desoldering the microcontroller.

![ATtiny85 and 8-pin DIP socket](GITimg/20251022_152217.jpg)

Although the DIP socket itself is not electrically polarized, it is recommended to align its notch with the corresponding orientation marking on the PCB.

When installing the ATtiny85:

- Locate the small circular indentation that identifies pin 1 on the microcontroller.
- Align it with the corresponding circle marking on the PCB.
- Carefully insert the microcontroller into the DIP socket or solder it directly onto the PCB.

Incorrect orientation may permanently damage the microcontroller or other components.

When removing the ATtiny85 from its socket, use an IC extraction tool or carefully lift each end in small increments using tweezers to avoid bending its pins.

![ATtiny85 orientation](GITimg/20251022_152250.jpg)
![ATtiny85 installation](GITimg/20251022_152402.jpg)

> **Did You Know?**
>
> The ATtiny85 is an 8-bit microcontroller with only 8 KB of flash memory, 512 bytes of SRAM, and 512 bytes of EEPROM. Rather than decoding MP3 files itself, the ATtiny85 can send playback commands to the DFPlayer Mini, which handles the audio processing. Dividing tasks between specialized components allows small microcontrollers to accomplish much more than their memory and processing capabilities might otherwise permit.
>
> [ATtiny85 technical specifications](https://www.microchip.com/en-us/product/ATtiny85)

</details>

---

<a id="the-capacitor-led-and-5v-linear-regulator"></a>
<details>
<summary><strong>The Capacitor, LED, and 5V Linear Regulator</strong></summary>

<br>

### Electrolytic Capacitor

The **1000 µF electrolytic capacitor** is polarized and must be installed in the correct orientation.

- The longer, untrimmed leg is the positive terminal (+).
- The shorter leg is the negative terminal (−).
- The stripe printed on the side of the included type of capacitor identifies the negative terminal.

Insert the positive leg into the hole marked **+** on the PCB. Always verify polarity using the markings on the component, especially if its legs have already been trimmed.

Installing an electrolytic capacitor backward may cause it to overheat, leak, or rupture.

> **Did You Know?**
>
> Capacitors store energy in an electric field and can temporarily supply current when a circuit's power demand increases. In audio circuits, they can help reduce brief voltage drops and electrical noise caused by changes in current during playback. The 1000 µF capacitor has a capacitance of 0.001 farads.

### Power Indicator LED

The included **3 mm yellow LED** is also polarized.

- The longer, untrimmed leg is the anode (+).
- The shorter leg is the cathode (−).
- A flat edge on the LED housing typically identifies the cathode.

Insert the anode into the hole marked **+** on the PCB.

The included LED can be replaced with another compatible 3 mm LED. However, the **150 Ω resistor** may need to be adjusted according to the replacement LED's forward voltage and rated current.

![Capacitor and LED placement](GITimg/20251022_152604.jpg)

> **Did You Know?**
>
> LEDs emit light when electrical current passes through a semiconductor junction. Different semiconductor materials produce different colors of light and have different forward voltages.
>
> A current-limiting resistor can be calculated using Ohm's law:
>
> **R = (V_supply − V_LED) / I_LED**
>
> For example, a 2 V LED operating at 10 mA from a 5 V supply requires a 300 Ω resistor in theory. The appropriate resistor value depends on the specifications of the actual LED.

### 5V Linear Regulator

The **5 V linear voltage regulator** should be installed with its back facing the ATtiny85, as shown in the assembly image below.

The regulator is orientation-sensitive. Verify its pinout and placement before soldering, particularly if using a replacement regulator.

![Voltage regulator placement](GITimg/20251022_152923.jpg)

> **Did You Know?**
>
> A linear voltage regulator reduces a higher input voltage to a stable output voltage by dissipating excess electrical energy as heat.
>
> When reducing 9 V to 5 V, its approximate power dissipation is:
>
> **P = (9 V − 5 V) × I_load**
>
> For example, at a load current of 100 mA, approximately 0.4 W is dissipated as heat. This is why the regulator's current rating, temperature, and power dissipation limits are important in battery-powered audio projects.

</details>

---

<a id="the-speaker"></a>
<details>
<summary><strong>The Speaker</strong></summary>

<br>

The speaker connects to the PCB using the included **male JST connector**.

1. Install and solder the JST connector into its corresponding PCB footprint, matching the orientation shown below.
2. Once the connector has been soldered and allowed to cool, plug in the speaker.
3. Ensure the connector is fully seated and that the speaker wires are not under tension.

![Speaker connector placement](GITimg/20251022_152702.jpg)
![Speaker connection](GITimg/20251022_152725.jpg)

> **Did You Know?**
>
> A typical dynamic speaker converts electrical signals into sound using a coil, a permanent magnet, and a movable diaphragm. Changes in electrical current cause the coil to move back and forth, creating vibrations in the air that we hear as sound.
>
> Speaker impedance, measured in ohms (Ω), affects how much electrical current the amplifier supplies. Always use a speaker compatible with the amplifier's impedance and power ratings.

</details>

---

<a id="the-mp3-file-reader-and-microsd-card"></a>
<details>
<summary><strong>The MP3 File Reader and MicroSD Card</strong></summary>

<br>

The **DFPlayer Mini** is responsible for reading, decoding, and playing the audio file stored on the microSD card.

Install the module with its microSD card slot facing outward, as shown below, to allow easy access to the card. Verify the module's orientation and pin alignment before soldering.

![DFPlayer Mini placement](GITimg/20251022_153011.jpg)
![DFPlayer Mini installation](GITimg/20251022_153058.jpg)

This project includes a **4 GB microSD card**, which can be replaced with another compatible card.

The standard DFPlayer Mini supports cards up to 32 GB formatted as FAT16 or FAT32. Compatibility may vary between module versions. FAT32 is recommended for the included 4 GB card.

MP3 files can be transferred using a microSD card reader (not included).

Always disconnect power before inserting or removing the microSD card.

> **Did You Know?**
>
> MP3 is a lossy audio compression format. It reduces file size by removing or simplifying audio information that is less noticeable to human hearing.
>
> A 3-minute MP3 encoded at 128 kbps occupies approximately 2.9 MB, while 3 minutes of uncompressed CD-quality stereo audio occupies approximately 31.8 MB.
>
> The DFPlayer Mini also contains a built-in audio amplifier, allowing a compatible speaker to be connected directly to the module's speaker outputs without requiring a separate amplifier.
>
> [DFPlayer Mini technical documentation](https://wiki.dfrobot.com/dfr0299)

</details>

---

<a id="the-reed-sensor-resistors-and-buttons"></a>
<details>
<summary><strong>The Reed Sensor, Resistors, and Buttons</strong></summary>

<br>

### Reed Sensor

The **reed sensor** allows the MP3 player to respond to a nearby magnet without requiring physical contact with the circuit.

The included reed sensor is not polarized and can be installed in either direction.

If the sensor has a glass housing, avoid placing pressure on the glass or bending its leads directly against the housing. Support the leads when bending them to fit the PCB.

When designing an enclosure for the MP3 player, ensure the magnet can be positioned close enough to reliably activate the sensor.

> **Did You Know?**
>
> A reed switch contains small magnetic metal contacts sealed inside a housing. A nearby magnetic field can cause the contacts to open or close, changing the electrical state detected by the microcontroller. Reed switches are commonly used in door sensors, bicycle speedometers, and other contactless control systems. The switch itself does not require a separate power supply to detect a magnet.

### Resistors

This project uses **1 kΩ and 150 Ω resistors**.

Resistors are not polarized and can be installed in either direction. However, the resistor values must be matched to their corresponding PCB footprints.

| Resistance | Common 4-Band Color Code (5% Tolerance) |
| --- | --- |
| 150 Ω | Brown, Green, Brown, Gold |
| 1 kΩ | Brown, Black, Red, Gold |

If the color bands are difficult to identify, use a multimeter to measure each resistor before soldering.

### Buttons

The included 2-pin momentary push buttons are not polarized and can be installed in either direction. They may be interchanged between the **RES** and **IN** footprints on the PCB.

| PCB Label | Function |
| --- | --- |
| RES | Manually restart the system for troubleshooting. |
| IN | Adjust the volume or restart audio playback. |

> **Did You Know?**
>
> Mechanical buttons can generate several rapid electrical transitions when pressed because their contacts physically bounce before settling. A technique called debouncing helps prevent a microcontroller from interpreting a single press as multiple presses. Firmware can also measure how long a button is held, allowing one button to perform different functions without adding more hardware.

</details>

---

<a id="the-battery"></a>
<details>
<summary><strong>The Battery</strong></summary>

<br>

This project includes a **rechargeable 9 V battery** and a battery snap connector.

When installing the battery connector:

- Solder the red wire (positive) through the PCB hole marked **B+**.
- Solder the black wire (negative) through the corresponding negative connection directly below **B+**, as shown in the image.
- Verify that the connections are secure and that no accidental solder bridges are present before connecting the battery.

![Battery connector installation](GITimg/20251022_153355.jpg)

The included battery has a charging indicator light:

| Indicator Color | Battery Status |
| --- | --- |
| Blue | Charging |
| Green | Fully charged |

The battery can be replaced with another compatible 9 V battery capable of supplying the circuit's required current. Do not connect a higher-voltage source or assume all 9 V batteries offer the same current capability.

Disconnect the battery from the PCB before charging it, and follow the battery manufacturer's charging instructions. Never attempt to recharge a non-rechargeable battery.

> **Did You Know?**
>
> The voltage printed on a battery does not tell you how long it will power a circuit. Battery capacity, current draw, and voltage regulation all affect runtime. Audio amplifiers can also draw more current during louder portions of a song, which is why a weak battery may cause distorted audio or unexpected system resets even when the power indicator remains illuminated.

</details>

---

## Operation and Functions

### Preparing the MicroSD Card

The included firmware is designed to play a single MP3 file.

1. Disconnect the battery from the MP3 player.
2. Remove the microSD card and insert it into a compatible card reader.
3. If the card contains an existing audio file, back it up before replacing it.
4. Transfer your desired MP3 file to the card, following the original firmware's expected filename and folder structure. If replacing an existing track, retaining its original filename and location is recommended.
5. Safely eject the card from your computer.
6. Insert the microSD card into the DFPlayer Mini.
7. Reconnect the battery to test playback.

If formatting is necessary, back up the card first and use FAT32 for the included 4 GB card. Formatting erases all existing files.

Although the DFPlayer Mini supports multiple audio files, the included ATtiny85 firmware is designed around single-track playback.

---

### Playback and Volume Control

| Input or Action | Function |
| --- | --- |
| Connect the power source | Automatically begin playback. |
| Yellow power indicator | Indicates that the system is powered on. |
| Briefly press the IN button | Cycle between the four pre-programmed volume levels. |
| Hold the IN button for 2 seconds | Restart the current audio file. |
| Bring a magnet close to the reed sensor during playback | Pause audio playback. |
| Activate the reed sensor after the song has ended | Restart the audio file. |
| Press the RES button | Manually restart the system. |

Magnetic playback control can be incorporated into custom mechanical designs, such as music boxes, moving decorations, and interactive displays. Position the magnet so that its movement reliably activates and releases the reed sensor.

---

### Customizing the Firmware

The full **ATtiny85 source code** is included in this repository for user customization.

With a compatible ATtiny85 programmer, you can modify the firmware to experiment with:

- Additional volume levels or different volume increments.
- Different short-press and long-press durations.
- Alternative magnetic playback behaviors.
- Automatic looping or delayed playback.
- Playback of multiple audio files.
- Additional audio-based interactions within the available hardware and memory limitations.

These are examples of possible firmware modifications, not additional features included in the default program.

Disconnect the battery before removing or reprogramming the ATtiny85. Save a copy of the original firmware before making changes.

---

## Troubleshooting

If your MP3 player is not functioning as expected, review the following common issues before replacing any components.

| Problem | Possible Solution |
| --- | --- |
| The power indicator does not illuminate. | Check the battery charge, battery connector polarity, LED orientation, resistor placement, and regulator orientation. |
| The power indicator illuminates, but no audio plays. | Check the microSD card, speaker connection, DFPlayer Mini orientation, and ATtiny85 orientation. Move the magnet away from the reed sensor. |
| The DFPlayer Mini does not recognize the microSD card. | Check that the card is fully inserted, uses a supported capacity and file system, and contains the expected audio file. |
| The wrong audio file plays. | Verify the filename and folder structure expected by the firmware. Remove unwanted audio files. |
| Audio is distorted or unusually quiet. | Check the selected volume, battery condition, speaker compatibility, and speaker connection. |
| The system resets during playback. | Check for a weak battery, unstable supply voltage, poor solder joints, or excessive current draw. |
| The reed sensor does not respond. | Check the magnet's distance and orientation, sensor placement, and solder connections. |
| The IN button does not respond. | Verify the button is installed in the correct footprint and inspect its solder joints. |
| The system freezes or stops responding. | Press the onboard RES button. |
| The regulator or another component becomes excessively hot. | Disconnect power immediately. Check component orientation, supply voltage, solder bridges, and current draw before reconnecting power. |
| The system behaves unexpectedly after reprogramming. | Verify the modified firmware or re-upload the original source code using a compatible programmer. |

Always disconnect the power source before inspecting, adjusting, or replacing soldered components.

> **Helpful Tip:** A multimeter is one of the most useful tools for troubleshooting electronics. With the power disconnected, you can check continuity, resistor values, and potential short circuits. With the circuit powered, you can carefully measure the supply voltage and verify that the regulator is providing approximately 5 V.

---

## Other Notes

- The **8-pin DIP socket** is optional but recommended for users who want to experiment with the ATtiny85 firmware.
- The included **reed sensor, resistors, and 2-pin push buttons** are not polarized.
- The **ATtiny85, electrolytic capacitor, LED, voltage regulator, and DFPlayer Mini** must be installed in their correct orientations.
- Verify battery connector polarity before applying power.
- Inspect the PCB for accidental solder bridges, loose connections, and incorrectly installed components before powering the system.
- Use only compatible batteries, speakers, and microSD cards.
- Disconnect the power source before removing the microcontroller, microSD card, or speaker.
- The full **ATtiny85 source code** is included in this repository for user customization.
- A compatible ATtiny85 programmer is required to upload modified firmware.
- Users are encouraged to experiment with custom enclosures, magnetic controls, and audio playback behaviors.

This project is intended for both functional and educational purposes. Follow the assembly instructions and component specifications when modifying the design.

Experiment responsibly, learn something new, and have fun building!

---

*Liked this project? Check out my YouTube channel, [SomethingBAD!](https://www.youtube.com/@something_BAD), for more electronics, embedded systems, and mechatronics projects.*

*Looking for more DIY electronics kits? Visit the [SomethingBAD Studios Etsy Shop](https://somethingbadstudios.etsy.com).*

**SomethingBAD Studios LLC — "Something genius? Something built? Something BAD!"**
