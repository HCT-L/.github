<div align="center">
  <img src="https://avatars.githubusercontent.com/u/360344336?v=4" alt="Logotipo de HCT-L" width="128">
  <h1>HCT-L · Home Control Technology</h1>
</div>

[🇩🇪 Deutsch](https://github.com/HCT-L/.github/blob/main/profile/README.md) · [🇬🇧 English](https://github.com/HCT-L/.github/blob/main/profile/README.en.md) · [🇫🇷 Français](https://github.com/HCT-L/.github/blob/main/profile/README.fr.md) · **🇪🇸 Español**

## MeshMaster: menos cables de control. Modifica los circuitos en pantalla.

Con **MeshMaster**, defines en el software qué luminaria controla un pulsador. Un interruptor puede controlar hoy una luminaria y mañana también iluminar el jardín, sin tender un nuevo cable de control entre esos lugares.

[![La misma habitación con dos puntos de mando y una luminaria de techo: cableado convencional frente a alimentación local y órdenes inalámbricas de MeshMaster.](https://raw.githubusercontent.com/HCT-L/.github/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/klassisch-und-meshmaster.es.png)](https://github.com/HCT-L/.github/blob/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/klassisch-und-meshmaster.es.png)

*La misma habitación, el mismo manejo: ambos pulsadores controlan la misma luminaria. MeshMaster no requiere cables de control entre los pulsadores ni entre el pulsador y la luminaria.*

### Cómo funciona la instalación

1. **Conmutar junto a la carga.** La luminaria dispone de alimentación permanente. Un módulo de relé MeshMaster la controla. El concepto MeshMaster no requiere un cable de control separado entre el pulsador de pared y el relé.
2. **Captar las entradas localmente.** Un módulo de entrada lee los pulsadores, interruptores o sensores conectados. En una instalación diseñada para MeshMaster también se eliminan las conexiones de control entre conmutadores convencionales.
3. **Conectar virtualmente.** En **MeshMaster Config**, conecta entradas, bloques funcionales y salidas en un espacio gráfico. Un **Build** correcto valida la configuración, la transfiere a la central local y la activa.

> Las conexiones virtuales sustituyen los cables de control, no la alimentación, el cableado de potencia ni las protecciones eléctricas. Los dibujos ilustran el principio; no son esquemas de conexión.

### Qué puedes implementar

| Ejemplo | Cómo funciona MeshMaster |
| --- | --- |
| **Controlar una luz del jardín desde la casa** | La luminaria necesita alimentación permanente, un módulo de relé adecuado y cobertura mesh. El software define qué pulsador interior la controla. |
| **Tres entradas, tres luminarias** | Cada luminaria se controla por separado. También puedes encender las tres al atardecer o apagarlas con un temporizador, sin cablear los interruptores entre sí. |
| **Iluminación exterior al abrir el portón** | Cuando el portón alcanza el final de carrera abierto, un temporizador activa la iluminación exterior. El atardecer habilita el temporizador y el amanecer lo deshabilita. No se requiere cable de control entre el portón y la luminaria ni un relé temporizado independiente. |

[![El atardecer habilita el temporizador, el final de carrera abierto del portón lo activa y el amanecer lo deshabilita; el temporizador controla la luminaria exterior mediante un relé.](https://raw.githubusercontent.com/HCT-L/.github/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/tor-licht-timer.es.png)](https://github.com/HCT-L/.github/blob/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/tor-licht-timer.es.png)

### Una red inalámbrica que crece con la instalación

MeshMaster utiliza una **red Wi-Fi mallada** local. Los módulos de entrada y relé ya instalados forman juntos la red y transmiten mensajes de módulo a módulo. **No se necesitan repetidores independientes.** La red puede abarcar desde el sótano hasta el ático y el portón exterior, incluso sin conexión directa con la central. La cobertura real depende del edificio y la distribución de los módulos. El control local está diseñado para funcionar sin servicios en la nube.

Los pulsadores están diseñados para **muy baja tensión**. Para Input-3 RevC se prevé una alimentación de **5–12 V DC**; el rango completo aún no está aprobado. Reducir los cables de control puede ahorrar material y trabajo de instalación. Las secciones de cable, conductores de protección y protecciones dependen de la instalación concreta.

### Estado de desarrollo

HCT-L desarrolla MeshMaster como un sistema integrado de módulos propios, firmware, central local Raspberry Pi, aplicación Android y configuración visual. Ya se están probando componentes y funciones individuales. Aún no se han confirmado la validación de la instalación completa, las aprobaciones del hardware ni la disponibilidad comercial.

**HCT-L · Belgium** · [info@hct-l.com](mailto:info@hct-l.com)
