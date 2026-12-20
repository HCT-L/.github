# HCT-L · Home Control Technology

[Deutsch](https://github.com/HCT-L/.github/blob/main/profile/README.md) · **English** · [Français](https://github.com/HCT-L/.github/blob/main/profile/README.fr.md) · [Español](https://github.com/HCT-L/.github/blob/main/profile/README.es.md)

## MeshMaster: building automation without the cloud

We are developing MeshMaster so a building can be **controlled and configured locally with one app**. A local controller combines our **MeshCore 3 modules** with supported **Zigbee and Wi-Fi devices from different manufacturers**. Rules run on the controller in the building, not in the cloud. Local control is designed to continue without internet access as long as the controller, devices and their wireless links are available.

**No control cables are needed between the individual sensors and actuators.** MeshCore 3, Zigbee and Wi-Fi carry the signals. Power supplies, wiring between actuators and loads, and electrical protection are still required. MeshCore 3 is a **self-forming, self-healing wireless mesh**: modules join automatically, forward messages and look for another route after a failure, if one is reachable.

### Configure with ModulVisual

After installation, assign devices to rooms in the app. In **ModulVisual**, drag switches, sensors and actuators onto the workspace and connect them to function blocks. **Build** validates the configuration. After a successful build, the local controller activates the new logic without rewiring the devices.

### Lighting: one switch, one light. Or many.

In a simple conventional circuit, the wiring decides which switch turns which light on and off. With MeshMaster, the switch sends a signal to the controller. A **lighting block** processes it and its output controls the relays at the lights.

- **Inputs:** A wall push button, a switch, a motion sensor or a virtual switch in the app can operate the same lighting circuit. Set each physical input to push-button or switch mode.
- **Logic:** The block can turn on a light when it detects motion, turn it off on a timer or use a linked rule to flash it when an alarm is reported.
- **Outputs:** Add a second light’s relay to the same output, or connect a second switch input to the lighting block. After a successful **Build**, the controller applies the new logic. No new control cable is needed between the switch positions and lights.

### Heating: a target temperature for each room, with a pause when windows open

Drag the temperature sensor and radiator valve into the room’s **heating block** and set the target temperature. The local controller compares the measured temperature with the target and operates the valve. A compatible room thermostat can supply the target; the controller remains responsible for the valve.

Add a **window contact** as another input. Heating demand for that room pauses while the window is open and temperature control resumes when it closes. Multiple valves in the same room can use the same heating block.

### Alarms: monitor rooms separately or together

Drag a door or window contact, motion detector or water sensor into the room’s **alarm block**. Choose which signals trigger a notification or response, such as a flashing light. A **central alarm block** can group several rooms. Add new sensors as extra inputs without installing new control cables between them and the actuators.

**Development status:** MeshMaster is in development. These examples describe the intended behavior; not all features or device combinations are released. The alarm functions do not replace a certified safety or security system.

[Open the website](https://hct-l.com/?lang=en) · [info@hct-l.com](mailto:info@hct-l.com)
