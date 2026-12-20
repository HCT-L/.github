# HCT-L · Home Control Technology

**Deutsch** · [English](https://github.com/HCT-L/.github/blob/main/profile/README.en.md) · [Français](https://github.com/HCT-L/.github/blob/main/profile/README.fr.md) · [Español](https://github.com/HCT-L/.github/blob/main/profile/README.es.md)

## MeshMaster: Gebäudeautomation ohne Cloud

Wir entwickeln MeshMaster für Gebäude, die sich **lokal und mit einer einzigen App** steuern und konfigurieren lassen. Die lokale Zentrale verbindet unsere **MeshCore‑3‑Module** mit unterstützten **Zigbee- und WLAN-Geräten verschiedener Hersteller**. Regeln laufen auf der Zentrale im Gebäude, nicht in der Cloud. Ein Internetausfall soll die lokale Steuerung nicht unterbrechen, solange Zentrale, Geräte und ihre Funkverbindungen verfügbar sind.

**Die Steuerleitungen zwischen den einzelnen Sensoren und Aktoren entfallen.** MeshCore 3, Zigbee und WLAN übertragen die Signale. Stromversorgung, Leitungen vom Aktor zur Last und elektrische Schutzmaßnahmen bleiben davon unberührt. MeshCore 3 ist ein **selbstaufbauendes, selbstheilendes Funknetz**: Die Module verbinden sich automatisch, leiten Nachrichten weiter und suchen bei einem Ausfall einen anderen Funkweg, sofern einer erreichbar ist.

### Einrichten mit ModulVisual

Nach der Installation ordnen Sie die Geräte in der App ihren Räumen zu. In **ModulVisual** ziehen Sie Taster, Sensoren und Aktoren per Drag-and-drop auf die Arbeitsfläche und verbindest sie mit Funktionsbausteinen. Ein Klick auf **Build** prüft die Konfiguration. Ist der Build erfolgreich, aktiviert die lokale Zentrale die neue Logik, ohne dass Sie die Geräte neu verdrahten müssen.

### Licht: Ein Schalter, eine Lampe. Oder viele.

Bei einer einfachen klassischen Schaltung legt die Verdrahtung fest, welcher Schalter welche Lampe ein- und ausschaltet. Bei MeshMaster sendet der Schalter sein Signal an die Zentrale. Der **Lichtbaustein** verarbeitet es; an seinem Ausgang hängen die Relais an den Leuchten.

- **Eingänge:** Ein Wandtaster, ein Schalter, ein Bewegungsmelder oder ein virtueller Schalter in der App kann denselben Lichtkreis bedienen. Sie legen fest, ob ein physischer Eingang als Taster oder Schalter arbeitet.
- **Logik:** Der Baustein kann etwa nach Bewegung das Licht einschalten, per Timer wieder ausschalten oder über eine verknüpfte Regel ein Blinksignal auslösen, wenn ein Alarm gemeldet wird.
- **Ausgänge:** Für eine zweite Leuchte fügen Sie ihr Relais am gleichen Ausgang hinzu. Für eine zweite Schaltstelle fügen Sie deren Eingang am Lichtbaustein hinzu. Nach erfolgreichem **Build** übernimmt die Zentrale beides. Zwischen Schaltstellen und Leuchten muss dafür keine neue Steuerleitung gezogen werden.

### Heizung: Solltemperatur pro Raum und Heizpause beim Lüften

In der App ziehen Sie den Temperatursensor und das Heizkörperventil auf den **Heizungsbaustein** des Raums und stellen die gewünschte Temperatur ein. Die Zentrale vergleicht Ist- und Solltemperatur und steuert das Ventil entsprechend. Ein kompatibler Raumthermostat kann den Sollwert liefern; die Zentrale bleibt für die Ventilsteuerung zuständig.

Einen **Fensterkontakt** fügen Sie per Drag-and-drop als weiteren Eingang hinzu. Ist das Fenster offen, pausiert die Heizanforderung dieses Raums. Nach dem Schließen übernimmt wieder die Temperaturregelung. Mehrere Ventile im gleichen Raum lassen sich derselben Regelung zuordnen.

### Alarm: Räume einzeln überwachen oder zentral zusammenfassen

Ziehen Sie einen Tür- oder Fensterkontakt, einen Bewegungsmelder oder einen Wassersensor auf den **Alarmbaustein** des Raums. Pro Raum lässt sich festlegen, welche Signale eine Meldung auslösen und welche Reaktion folgt, etwa ein Blinksignal am Licht. Über die **Alarmzentrale** lassen sich mehrere Räume zusammenfassen. Neue Sensoren kommen als weitere Eingänge hinzu, ohne neue Steuerleitungen zwischen ihnen und den Aktoren.

**Entwicklungsstand:** MeshMaster ist in Entwicklung. Die Beispiele zeigen das Zielbild; nicht jede Funktion oder Gerätekombination ist bereits freigegeben. Die Alarmfunktionen ersetzen keine zertifizierte Gefahrenmeldeanlage.

[Website öffnen](https://hct-l.com/) · [info@hct-l.com](mailto:info@hct-l.com)
