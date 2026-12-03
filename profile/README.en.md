<div align="center">
  <img src="https://avatars.githubusercontent.com/u/360344336?v=4" alt="HCT-L logo" width="128">
  <h1>HCT-L · Home Control Technology</h1>
</div>

[🇩🇪 Deutsch](https://github.com/HCT-L/.github/blob/main/profile/README.md) · **🇬🇧 English** · [🇫🇷 Français](https://github.com/HCT-L/.github/blob/main/profile/README.fr.md) · [🇪🇸 Español](https://github.com/HCT-L/.github/blob/main/profile/README.es.md)

## MeshMaster: Less control wiring. Change circuits on screen.

With **MeshMaster**, you define in software which light a push button controls. A switch can control one light today and also illuminate the garden tomorrow. There is no need to run a new control cable between these locations.

[![The same room with two switches and a ceiling light: conventional control wiring versus MeshMaster power connections and wireless commands.](https://raw.githubusercontent.com/HCT-L/.github/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/klassisch-und-meshmaster.en.png)](https://github.com/HCT-L/.github/blob/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/klassisch-und-meshmaster.en.png)

*Same room, same operation: both buttons control the same light. MeshMaster requires no control cable between the buttons or between a button and the light.*

### How installation works

1. **Switch at the load.** The light has a permanent power supply. A MeshMaster relay module switches the light. No separate control cable from the wall button to the relay is required by the MeshMaster concept.
2. **Capture inputs locally.** An input module reads connected push buttons, switches or sensors. In an installation designed for MeshMaster, the control links between conventional two-way switches are also eliminated.
3. **Connect virtually.** In **MeshMaster Config**, connect inputs, function blocks and outputs on a graphical workspace. A successful **Build** validates the configuration, transfers it to the local controller and activates it.

> Virtual connections replace control wiring, not power supplies, physical load wiring or electrical protection. The drawings illustrate the principle, not wiring diagrams.

### What you can implement

| Example | How MeshMaster works |
| --- | --- |
| **Control a garden light from inside the house** | The garden light needs a permanent supply, a suitable relay module and mesh coverage. Software defines which indoor button controls it. |
| **Three entrances, three lights** | Each light remains individually controllable. You can also switch all three on at sunset or turn them off with a timer, without wiring the switches together. |
| **Outdoor lighting when the gate opens** | When the gate reaches its open limit, a timer starts the outdoor lighting. Sunset enables the timer; sunrise disables it. No control cable from the gate to the light or separate time relay is required. |

[![Sunset enables the timer, the gate open limit triggers it, sunrise disables it; the timer controls the outdoor light via a relay.](https://raw.githubusercontent.com/HCT-L/.github/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/tor-licht-timer.en.png)](https://github.com/HCT-L/.github/blob/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/tor-licht-timer.en.png)

### A wireless network that grows with the installation

MeshMaster uses a local **Wi-Fi mesh**. The input and relay modules already installed form the network together and forward messages from module to module. **No separate repeaters are needed.** The network can reach from the basement to the attic and the outside gate, even without a direct connection to the controller. Actual coverage depends on the building and module placement. Local control is designed to operate without a cloud service.

The button side is designed for **extra-low voltage**. A **5–12 V DC** supply is planned for Input-3 RevC; the full voltage range has not yet been approved. Fewer separate control cables can reduce material and installation effort. Cable cross-sections, protective conductors and circuit protection depend on the specific installation.

### Development status

HCT-L is developing MeshMaster as an integrated system of its own modules, firmware, local Raspberry Pi controller, Android app and visual configuration. Individual components and functions are already being tested. Acceptance of the complete installation, full hardware approvals and commercial availability have not yet been confirmed.

**HCT-L · Belgium** · [info@hct-l.com](mailto:info@hct-l.com)
