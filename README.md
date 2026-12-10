
# MP3 Player Kit User and Assembly Guide

This project is designed to create an interactive, customizable MP3 player while introducing users to the fundamentals of electronics, soldering, audio processing, and embedded systems.

The MP3 player is designed to play a single MP3 file with adjustable volume, magnetic playback control, and audio reset functionality.

Whether you're building a custom music box, an interactive decoration, or simply learning how electronic audio systems work, this guide will help you assemble, operate, and customize your project.

---

## Table of Contents

- [Features](#features)
- [Assembly](#assembly)
  - [The Microcontroller](#the-microcontroller)
  - [The Capacitor, LED, and 5V Linear Regulator](#the-capacitor-led-and-5v-linear-regulator)
  - [The Speaker](#the-speaker)
  - [The MP3 File Reader and Micro SD Card](#the-mp3-file-reader-and-micro-sd-card)
  - [The Reed Sensor, Buttons, and Resistors](#the-reed-sensor-buttons-and-resistors)
  - [The Battery](#the-battery)
- [Operation and Functions](#operation-and-functions)
  - [Playback Controls](#playback-controls)
  - [Magnetic Playback Control](#magnetic-playback-control)
  - [Replacing the MP3 File](#replacing-the-mp3-file)
  - [Charging the Battery](#charging-the-battery)
- [Troubleshooting](#troubleshooting)
- [Other Notes](#other-notes)

---

## Features

- **Automatic Playback** – The MP3 player automatically begins playing its audio file when powered on under normal playback conditions.
- **Magnetic Play and Pause Control** – Control audio playback without physically pressing a button using a magnet and the integrated reed sensor.
- **Power Indicator** – A yellow LED indicates when the system is powered on.
- **Adjustable Volume** – Choose from four pre-programmed volume levels.
- **Audio Reset** – Restart the audio by holding the input button for 2 seconds or bringing a magnet close to the reed sensor once the audio has ended.
- **System Reset** – Manually restart the system using the onboard reset button.
- **Replaceable Audio** – Customize the MP3 player by replacing the audio file stored on the removable micro SD card.
- **Rechargeable Battery** – The included rechargeable 9 V battery allows the project to operate independently of a wired power source.
- **Reprogrammable Microcontroller** – Modify the open-source ATtiny85 firmware to create custom playback controls and interactive behaviors.

---

## Assembly

> You can complete these assembly steps in any order, although soldering shorter components before taller components is recommended.

Always disconnect the power source before soldering, installing, or removing components.

Carefully inspect each component's corresponding PCB footprint before installation, paying particular attention to components that require a specific orientation.

<a id="the-microcontroller"></a>
<details>
<summary><strong>The Microcontroller</strong></summary>

<br>

The **ATtiny85** used in this project includes an optional 8-pin DIP socket, allowing the open-source firmware to be modified and re-flashed without desoldering the microcontroller.

![ATtiny85 and 8-pin DIP socket](GITimg/20251022_152217.jpg)

Although the DIP socket itself is not electrically polarized, it is recommended to align its notch with the corresponding marking on the PCB to make identifying the correct microcontroller orientation easier.

When installing the ATtiny85:

- Locate the small circular indentation on the microcontroller.
- Align it with the corresponding circle marking on the PCB.
- Carefully insert the microcontroller into the DIP socket or solder it directly onto the PCB.

Incorrect orientation may permanently damage the microcontroller or other components.

When removing the ATtiny85 from its socket, use an IC extraction tool or carefully lift each end in small increments using tweezers to avoid bending or damaging its pins.

![ATtiny85 orientation](GITimg/20251022_152250.jpg)
![ATtiny85 installation](GITimg/20251022_152402.jpg)

> **Did You Know?**
>
> The ATtiny85 is an 8-bit microcontroller with only 8 KB of flash memory, 512 bytes of SRAM, and 512 bytes of EEPROM.
>
> Rather than processing the MP3 audio itself, the ATtiny85 acts as the brain of the project, interpreting button presses and magnetic sensor inputs while sending playback commands to the DFPlayer Mini.
>
> Delegating specialized tasks to separate electronic components allows developers to create complex systems without requiring a powerful microcontroller.

</details>

---

<a id="the-capacitor-led-and-5v-linear-regulator"></a>
<details>
<summary><strong>The Capacitor, LED, and 5V Linear Regulator</strong></summary>

<br>

### Capacitor

The **1000 µF electrolytic capacitor** is polarized and must be installed in the correct orientation.

The polarity of a new, untrimmed electrolytic capacitor can generally be identified by its legs:

- The longer leg is positive (+).
- The shorter leg is negative (−).
- The stripe printed along the side of the capacitor typically identifies its negative terminal.

Insert the positive leg into the hole marked **+** on the PCB.

Always verify the capacitor's polarity before applying power. Installing an electrolytic capacitor backward may cause overheating, leakage, or component failure.

### Power Indicator LED

The included **yellow 3 mm LED** acts as a power indicator.

The LED is also polarized:

- The longer leg is the anode (+).
- The shorter leg is the cathode (−).
- The flat edge of the LED's plastic housing typically identifies the cathode.

Insert the positive leg into the hole marked **+** on the PCB.

The LED can be replaced with another compatible 3 mm LED of your choice. However, the value of the included **150 Ω resistor** may need to be adjusted depending on the replacement LED's forward voltage and current requirements.

![Capacitor and LED placement](GITimg/20251022_152604.jpg)

### 5V Linear Regulator

The **5 V linear voltage regulator** should be installed with its back facing the ATtiny85.

The regulator is orientation-sensitive, so verify its placement before soldering.

The regulator converts the battery's input voltage into a regulated 5 V supply for the circuit.

![Voltage regulator placement](GITimg/20251022_152923.jpg)

> **Did You Know?**
>
> Capacitors temporarily store electrical energy. In audio circuits, they can help stabilize the power supply when components suddenly require additional current, such as when a speaker produces a loud sound.
>
> A linear voltage regulator maintains a stable output voltage by dissipating excess electrical energy as heat. The amount of heat generated depends on the difference between its input and output voltages and the current drawn by the circuit.
>
> LEDs, meanwhile, produce light through a process called electroluminescence. Different semiconductor materials produce different wavelengths of light, which is why LEDs of different colors can have different operating voltages.

</details>

---

<a id="the-speaker"></a>
<details>
<summary><strong>The Speaker</strong></summary>

<br>

The included speaker connects to the PCB using a **male JST connector**.

To install the speaker:

1. Locate the corresponding speaker connector footprint on the PCB.
2. Align the male JST connector with the printed footprint.
3. Solder the connector into place.
4. Plug the speaker into the installed connector.

The JST connector allows the speaker to be removed or replaced without desoldering its wires from the PCB.

![Speaker connector installation](GITimg/20251022_152702.jpg)
![Speaker connection](GITimg/20251022_152725.jpg)

If replacing the included speaker, verify that its impedance and power rating are compatible with the DFPlayer Mini's speaker output.

Do not connect either of the DFPlayer Mini's amplified speaker output terminals directly to ground.

> **Did You Know?**
>
> A traditional speaker converts electrical energy into sound using an electromagnet, a permanent magnet, and a movable diaphragm.
>
> As electrical current changes direction through the speaker's voice coil, it creates a changing magnetic field. This causes the diaphragm to move back and forth, producing vibrations in the surrounding air that we perceive as sound.
>
> The frequency of these vibrations determines the pitch of the sound, while their amplitude influences its loudness.
>
> The enclosure surrounding a speaker can also significantly affect its sound quality, even when the electronic components remain unchanged.

</details>

---

<a id="the-mp3-file-reader-and-micro-sd-card"></a>
<details>
<summary><strong>The MP3 File Reader and Micro SD Card</strong></summary>

<br>

### DFPlayer Mini

The **DFPlayer Mini** is responsible for reading the audio file stored on the micro SD card, decoding it, and producing an amplified audio signal for the speaker.

The module should be soldered with its micro SD card slot facing outward to provide easy access to the card.

Ensure the module's pins are correctly aligned with their corresponding PCB connections before soldering.

![DFPlayer Mini orientation](GITimg/20251022_153011.jpg)
![DFPlayer Mini installation](GITimg/20251022_153058.jpg)

### Micro SD Card

This project includes a **4 GB micro SD card** used to store the MP3 audio file.

The included card can be replaced with another micro SD card that is compatible with the DFPlayer Mini and the project's firmware.

Audio files can be transferred to the micro SD card using a compatible micro SD card reader (not included).

Always disconnect the power source before inserting or removing the micro SD card.

Although the DFPlayer Mini supports multiple audio files, the included ATtiny85 firmware is designed around the playback of a single MP3 file.

> **Did You Know?**
>
> MP3 stands for MPEG-1 Audio Layer III, a digital audio compression format designed to reduce audio file sizes.
>
> MP3 compression removes or reduces audio information that is less noticeable to human hearing, allowing music and other recordings to occupy significantly less storage space than uncompressed audio.
>
> The DFPlayer Mini contains dedicated circuitry capable of decoding compressed audio files, allowing a small microcontroller such as the ATtiny85 to control audio playback without having to perform complex audio processing itself.
>
> Micro SD cards use flash memory, which retains stored information even when power is disconnected.

</details>

---

<a id="the-reed-sensor-buttons-and-resistors"></a>
<details>
<summary><strong>The Reed Sensor, Buttons, and Resistors</strong></summary>

<br>

### Reed Sensor

The **reed sensor** allows the MP3 player to detect the presence of a nearby magnet.

The reed sensor is not polarized and can be soldered into its corresponding PCB footprint in either direction.

When installing the sensor:

- Avoid placing excessive pressure on the sensor's housing.
- Avoid bending its leads directly against the housing.
- Ensure the sensor is positioned where a magnet can easily activate it.
- Avoid exposing the component to excessive soldering heat.

The sensor can be used to create interactive mechanisms that control audio playback without requiring a direct physical connection to a button.

### Buttons

The project includes two **2-pin momentary push buttons**, which can be installed in either orientation in their corresponding footprints.

The buttons perform different functions depending on where they are installed:

| PCB Footprint | Function |
| --- | --- |
| RES | System reset for troubleshooting. |
| IN | Volume adjustment and audio reset. |

Because the buttons are interchangeable, either included button can be installed in either footprint.

### Resistors

The project includes the following resistor values:

- **1 kΩ resistor**
- **150 Ω resistor**

Carefully match each resistor to its corresponding PCB footprint.

Resistors are not polarized and can be installed in either direction.

Their resistance values can be identified using their colored bands or by measuring them with a multimeter before installation.

For standard four-band resistors, the following color combinations represent the included resistance values:

| Resistance | First Band | Second Band | Third Band |
| --- | --- | --- | --- |
| 150 Ω | Brown | Green | Brown |
| 1 kΩ | Brown | Black | Red |

The fourth band indicates the resistor's tolerance.

> **Did You Know?**
>
> A reed switch typically contains two small ferromagnetic metal contacts sealed inside a protective glass tube.
>
> When exposed to a sufficiently strong magnetic field, the contacts inside a normally open reed switch move together, completing an electrical connection without requiring physical contact with the magnet.
>
> Reed switches are commonly used in door sensors, security systems, bicycle speedometers, and other contactless detection systems.
>
> Resistors, meanwhile, help control electrical current and voltage within a circuit. Their behavior can be described using Ohm's Law:
>
> **V = I × R**
>
> - V = Voltage, measured in volts (V).
> - I = Current, measured in amperes (A).
> - R = Resistance, measured in ohms (Ω).
>
> Understanding Ohm's Law is one of the most useful starting points when learning electronics.

</details>

---

<a id="the-battery"></a>
<details>
<summary><strong>The Battery</strong></summary>

<br>

The project includes a **rechargeable 9 V battery** and a corresponding battery buckle connector.

The battery provides power to the circuit, while the onboard linear voltage regulator reduces the supplied voltage to the appropriate operating voltage for the electronics.

When installing the battery buckle connector:

- The **red wire** is positive (+) and should be soldered into the PCB hole marked **B+**.
- The **black wire** is negative (−) and should be soldered into the corresponding negative connection located directly below it.

Verify the polarity of both wires before connecting the battery.

![Battery buckle connection](GITimg/20251022_153355.jpg)

The included battery can be replaced with another compatible 9 V battery capable of supplying the current required by the circuit.

However, replacement batteries may provide different operating times depending on their chemistry, capacity, voltage regulation, and discharge capabilities.

Do not connect the battery until all components have been installed and the PCB has been inspected for soldering errors.

> **Did You Know?**
>
> Battery voltage and battery capacity describe two different electrical characteristics.
>
> - **Voltage (V)** describes the electrical potential difference supplied by the battery.
> - **Capacity (mAh)** describes how much electrical charge the battery can deliver under specified conditions.
> - **Energy (Wh)** describes the total electrical energy available from the battery.
>
> The approximate energy capacity of a battery can be calculated using:
>
> **Energy (Wh) = Voltage (V) × Capacity (Ah)**
>
> Audio playback volume can affect battery life because producing louder sounds generally requires the speaker and amplifier to consume more electrical power.

</details>

---

## Operation and Functions

### Playback Controls

Once the MP3 player has been assembled, connect the battery to power on the system.

The yellow power indicator LED will illuminate, and the system will automatically begin audio playback under normal playback conditions.

| Control | Function |
| --- | --- |
| Power Connection | Supplies power to the MP3 player. |
| Yellow LED | Indicates that the circuit is powered. |
| IN Button (Short Press) | Adjusts the volume between four pre-programmed levels. |
| IN Button (2-Second Hold) | Restarts the MP3 file. |
| RES Button | Resets the microcontroller for troubleshooting. |
| Magnet Near Reed Sensor | Pauses audio playback or restarts the audio if playback has already ended. |
| Magnet Removed From Reed Sensor | Resumes paused audio playback. |

All playback functions can be modified through the open-source ATtiny85 firmware.

---

### Magnetic Playback Control

The integrated reed sensor allows the MP3 player to respond to a nearby magnet.

During normal audio playback:

1. Bring a magnet close to the reed sensor.
2. The audio will pause.
3. Move the magnet away from the reed sensor to resume playback.

Once the audio has finished playing, bringing a magnet close to the reed sensor can be used to trigger an audio restart.

The magnetic playback functionality can be incorporated into a variety of interactive projects, including:

- Music boxes that play when opened.
- Miniature record players with functional decorative needles.
- Interactive picture frames.
- Magnetic switches.
- Interactive gifts and greeting cards.
- Model displays and dioramas.
- Custom cosplay props.
- Interactive electronic decorations.

For reliable operation, experiment with the distance and orientation of the magnet relative to the reed sensor before permanently installing either component into an enclosure.

> **Did You Know?**
>
> Magnetic fields can pass through many non-magnetic materials, including plastic, wood, paper, and glass.
>
> This allows a reed sensor to be hidden inside an enclosure while still being activated by a magnet positioned outside of it.
>
> Contactless switches are particularly useful when designing mechanisms that would otherwise require exposed electrical contacts or additional mechanical components.

---

### Replacing the MP3 File

The included audio file can be replaced to customize the project.

To replace the MP3 file:

1. Disconnect the battery from the PCB.
2. Carefully remove the micro SD card from the DFPlayer Mini.
3. Insert the micro SD card into a compatible card reader.
4. Connect the card reader to your computer.
5. Create a backup of the original audio file.
6. Replace the original MP3 file with your desired MP3 file.
7. Match the original file's naming convention and directory location.
8. Safely eject the micro SD card from your computer.
9. Reinsert the micro SD card into the DFPlayer Mini.
10. Reconnect the battery and test audio playback.

If the replacement audio file does not play, verify its file format, filename, directory location, and compatibility with the DFPlayer Mini.

The included firmware is designed around a single audio file. Simply adding additional audio files will not automatically enable playlist functionality.

Users interested in implementing multiple audio tracks, custom track selection, or additional playback behaviors can experiment with the open-source ATtiny85 firmware.

> **Did You Know?**
>
> Digital audio is created by measuring, or sampling, an analog sound signal thousands of times per second.
>
> For example, audio recorded at a sample rate of 44.1 kHz contains 44,100 audio samples per second for each channel.
>
> Sample rate, bit depth, compression method, and bitrate can all influence the quality and storage requirements of a digital audio file.

---

### Charging the Battery

The rechargeable 9 V battery included with this kit features a built-in charging indicator.

| Indicator Color | Charging Status |
| --- | --- |
| Blue | Battery is charging. |
| Green | Battery is fully charged. |

To recharge the included battery:

1. Disconnect the battery from the MP3 player.
2. Connect the battery to its compatible charging cable and power source according to its manufacturer's instructions.
3. Allow the battery to charge until its indicator turns green.
4. Disconnect the charging cable.
5. Reconnect the battery to the MP3 player.

The onboard 5 V linear regulator is used to power the MP3 player and is not a battery charging circuit.

The charging indicator colors described above apply specifically to the battery included with this kit. Replacement rechargeable batteries may use different charging methods or indicator colors.

Never attempt to recharge a non-rechargeable battery.

---

## Troubleshooting

If your MP3 player is not functioning as expected, review the following common issues before replacing any components.

| Problem | Possible Solution |
| --- | --- |
| The system does not power on. | Check the battery charge, battery connection, polarity, and voltage regulator orientation. |
| The yellow LED does not illuminate. | Verify the LED polarity, 150 Ω resistor placement, power supply, and solder joints. |
| The power indicator illuminates, but no audio plays. | Check the micro SD card, MP3 file, speaker connection, ATtiny85 orientation, and DFPlayer Mini installation. |
| The speaker produces distorted audio. | Try lowering the volume, charging the battery, checking the speaker connection, and verifying the audio file quality. |
| The system restarts during loud audio playback. | Check the battery's charge and current capabilities, capacitor installation, and power connections. |
| The MP3 file does not play after replacement. | Verify the file format, filename, directory location, and micro SD card compatibility. |
| The magnet does not pause playback. | Check the reed sensor's solder joints and adjust the magnet's distance and orientation. |
| The audio remains paused. | Ensure a magnet or another sufficiently strong magnetic field is not continuously activating the reed sensor. |
| The volume button does not respond. | Verify that the button is installed in the IN footprint and inspect its solder joints. |
| The audio does not restart. | Hold the IN button for at least 2 seconds and verify that the button is functioning. |
| The system freezes or stops responding. | Press the onboard RES button to reset the microcontroller. |
| The voltage regulator becomes excessively hot. | Disconnect the battery immediately and check for short circuits, incorrect component orientations, or excessive current consumption. |
| The system behaves unexpectedly after reprogramming. | Verify the modified firmware or re-upload the original source code using a compatible programmer. |

Always disconnect the power source before inspecting, adjusting, or replacing soldered components.

> **Helpful Tip:** A multimeter is one of the most useful tools for troubleshooting electronics.
>
> It can measure voltage, resistance, and continuity, helping you identify short circuits, incorrect resistor values, damaged components, and faulty electrical connections.
>
> With the battery disconnected, continuity mode can be particularly useful for checking solder joints and identifying unintended connections between adjacent PCB pins.
>
> Resistance and continuity measurements should only be performed on unpowered circuits.

---

## Other Notes

- The **8-pin DIP socket** is optional but recommended for users who want to experiment with the ATtiny85 firmware.
- The included **reed sensor, 1 kΩ resistor, 150 Ω resistor, and 2-pin momentary buttons** are not polarized.
- The **ATtiny85, electrolytic capacitor, LED, voltage regulator, and DFPlayer Mini** must be installed in their correct orientations.
- The included buttons are interchangeable, with their functions determined by the PCB footprint in which they are installed.
- The **RES** button is used to reset the microcontroller for troubleshooting.
- The **IN** button is used for volume adjustment and audio reset.
- The speaker can be disconnected or replaced using its JST connector.
- Replacement speakers must have impedance and power ratings compatible with the DFPlayer Mini.
- The included **4 GB micro SD card** can be replaced with another compatible micro SD card.
- The included firmware is designed to play a single MP3 file.
- A micro SD card reader is required to transfer replacement audio files from a computer.
- Disconnect the power source before inserting or removing the micro SD card.
- Disconnect the power source before removing or reprogramming the microcontroller.
- Only use power sources compatible with the PCB and its components.
- Never attempt to recharge a non-rechargeable battery.
- Inspect the PCB for accidental solder bridges, loose connections, and incorrectly installed components before applying power.
- The full **ATtiny85 source code** is included in this repository for user customization.
- A compatible ATtiny85 programmer is required to upload modified firmware.
- Users are encouraged to experiment with custom playback controls, magnetic mechanisms, multiple audio tracks, and interactive enclosures.

This project is intended for both decorative and educational purposes. SomethingBAD Studios LLC is not responsible for damage resulting from incorrect assembly, incompatible components, improper power supplies, or user modifications.

Experiment responsibly, learn something new, and have fun building!

---

*Liked this project? Check out my YouTube channel, [SomethingBAD!](https://www.youtube.com/@something_BAD), for more electronics, embedded systems, and mechatronics projects.*

*Looking for more DIY electronics kits? Visit the [SomethingBAD Studios Etsy Shop](https://somethingbadstudios.etsy.com).*

**SomethingBAD Studios LLC — "Something genius? Something built? Something BAD!"**
