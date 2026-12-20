# HCT-L · Home Control Technology

[Deutsch](https://github.com/HCT-L/.github/blob/main/profile/README.md) · [English](https://github.com/HCT-L/.github/blob/main/profile/README.en.md) · [Français](https://github.com/HCT-L/.github/blob/main/profile/README.fr.md) · **Español**

## MeshMaster: automatización de edificios sin nube

Desarrollamos MeshMaster para **controlar y configurar un edificio de forma local con una sola aplicación**. La central local combina nuestros **módulos MeshCore 3** con **dispositivos Zigbee y Wi-Fi compatibles de distintos fabricantes**. Las reglas se ejecutan en el edificio, no en la nube. El control local está diseñado para funcionar sin Internet si la central, los dispositivos y sus enlaces inalámbricos están disponibles.

**No hacen falta cables de control entre los sensores y los actuadores.** MeshCore 3, Zigbee y Wi-Fi transmiten las señales. Siguen siendo necesarios la alimentación, el cableado entre actuadores y cargas y las protecciones eléctricas. MeshCore 3 es una **red mallada que se forma y se recupera automáticamente**: los módulos se conectan, retransmiten mensajes y buscan otra ruta si hay un fallo y existe un camino alternativo al alcance.

### Configuración con ModulVisual

Tras la instalación, asigna los dispositivos a sus habitaciones en la aplicación. En **ModulVisual**, arrastra y suelta interruptores, sensores y actuadores en el espacio de trabajo y conéctalos a bloques funcionales. **Build** valida la configuración. Si la validación es correcta, la central activa la nueva lógica sin recablear los dispositivos.

### Iluminación: un interruptor, una lámpara. O varias.

En un circuito convencional sencillo, el cableado determina qué interruptor enciende y apaga cada lámpara. Con MeshMaster, el interruptor envía una señal a la central. Un **bloque de iluminación** la procesa y su salida controla los relés de las lámparas.

- **Entradas:** Un pulsador de pared, un interruptor, un detector de movimiento o un interruptor virtual de la aplicación puede controlar el mismo circuito. La entrada física se configura como pulsador o interruptor.
- **Lógica:** El bloque puede encender la luz al detectar movimiento, apagarla con un temporizador o hacerla parpadear mediante una regla vinculada al aviso de alarma.
- **Salidas:** Añade el relé de otra lámpara a la misma salida o conecta otra entrada al bloque. Tras un **Build** correcto, la central aplica el cambio sin añadir cables de control entre los puntos de mando y las lámparas.

### Calefacción: consigna por habitación y pausa al abrir la ventana

Conecta el sensor de temperatura y la válvula del radiador al **bloque de calefacción** de la habitación y elige la temperatura deseada. La central compara la medida con la consigna y controla la válvula. Un termostato compatible puede proporcionar la consigna; la central sigue controlando la válvula.

Añade un **contacto de ventana** como otra entrada. La demanda de calefacción de esa habitación se pausa mientras la ventana permanece abierta y la regulación se reanuda al cerrarla. Varias válvulas de una habitación pueden compartir el mismo bloque.

### Alarma: supervisar cada habitación o agruparlas

Arrastra un contacto de puerta o ventana, un detector de movimiento o un sensor de agua al **bloque de alarma** de la habitación. Elige qué señales generan un aviso o una respuesta, como una luz intermitente. Una **central de alarma** puede agrupar varias habitaciones. Se añaden sensores como nuevas entradas sin tender cables de control hasta los actuadores.

**Estado del proyecto:** MeshMaster está en desarrollo. Los ejemplos describen el funcionamiento previsto; no todas las funciones o combinaciones están validadas. Las funciones de alarma no sustituyen un sistema certificado.

[Abrir la web](https://hct-l.com/?lang=es) · [info@hct-l.com](mailto:info@hct-l.com)
