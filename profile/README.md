<div align="center">
  <img src="https://avatars.githubusercontent.com/u/360344336?v=4" alt="Logo von HCT-L" width="128">
  <h1>HCT-L · Home Control Technology</h1>
</div>

**🇩🇪 Deutsch** · [🇬🇧 English](https://github.com/HCT-L/.github/blob/main/profile/README.en.md) · [🇫🇷 Français](https://github.com/HCT-L/.github/blob/main/profile/README.fr.md) · [🇪🇸 Español](https://github.com/HCT-L/.github/blob/main/profile/README.es.md)

## MeshMaster: Weniger Steuerkabel. Schaltungen am Bildschirm ändern.

Welche Leuchte ein Taster schaltet, legst du mit **MeshMaster** in der Software fest. Ein Schalter kann heute eine Leuchte schalten und morgen zusätzlich den Garten beleuchten. Dafür musst du keine neue Steuerleitung zwischen den beiden Stellen ziehen.

[![Dasselbe Zimmer mit zwei Schaltstellen und einer Deckenleuchte. Oben verlaufen Steuerleitungen von Wechselschalter zu Wechselschalter und zur Leuchte. Unten sind nur die lokalen Versorgungsanschlüsse eingezeichnet; die Schaltbefehle laufen per Mesh.](https://raw.githubusercontent.com/HCT-L/.github/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/klassisch-und-meshmaster.png)](https://github.com/HCT-L/.github/blob/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/klassisch-und-meshmaster.png)

*Dasselbe Zimmer, dieselbe Bedienung: Beide Taster schalten dieselbe Leuchte. Bei MeshMaster gibt es dafür keine Steuerleitung zwischen den Tastern oder vom Taster zur Leuchte.*

### So funktioniert die Installation

1. **Schalten am Verbraucher.** An der Leuchte steht eine feste Stromversorgung zur Verfügung. Ein MeshMaster-Relaismodul schaltet die Leuchte. Eine separate Steuerleitung vom Wandtaster bis zum Relais ist im MeshMaster-Konzept nicht nötig.
2. **Taster im jeweiligen Bereich erfassen.** Ein Input-Modul erfasst die Signale der angeschlossenen Taster, Schalter oder Sensoren. Auch die Steuerverbindungen zwischen klassischen Wechselschaltern entfallen in einer dafür geplanten Installation.
3. **Virtuell verbinden.** In **MeshMaster Config** verbindest du Eingänge, Funktionsbausteine und Ausgänge auf einer grafischen Arbeitsfläche. Ein erfolgreicher **Build** prüft die Konfiguration, überträgt sie an die lokale Zentrale und aktiviert sie.

> Virtuelle Leitungen ersetzen Steuerverbindungen, nicht die Stromversorgung, physische Lastleitungen oder elektrische Schutzmaßnahmen. Die Zeichnungen zeigen das Prinzip, keine Anschlusspläne.

### Was sich damit umsetzen lässt

| Beispiel | So arbeitet MeshMaster |
| --- | --- |
| **Gartenleuchte vom Haus aus schalten** | Im Garten braucht die Leuchte eine feste Versorgung, ein passendes Relaismodul und Mesh-Empfang. Welcher Taster im Haus sie schaltet, legst du in der Software fest. |
| **Drei Eingänge, drei Leuchten** | Jede Leuchte bleibt einzeln schaltbar. Zusätzlich kannst du bei Sonnenuntergang alle drei gemeinsam einschalten oder sie per Timer ausschalten lassen. Die Schaltstellen müssen dafür nicht untereinander verkabelt sein. |
| **Außenlicht beim Öffnen des Tors** | Erreicht das Tor die Endlage „Auf“, startet ein Timer die Außenbeleuchtung. Sonnenuntergang aktiviert den Timer, Sonnenaufgang deaktiviert ihn. Die Logik braucht weder eine Steuerleitung vom Tor zur Leuchte noch ein separates Zeitrelais. |

[![Ablauf: Sonnenuntergang aktiviert den Timer, die Tor-Endlage Auf startet ihn, Sonnenaufgang deaktiviert ihn. Der Timer schaltet über ein Relais die Außenleuchte.](https://raw.githubusercontent.com/HCT-L/.github/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/tor-licht-timer.png)](https://github.com/HCT-L/.github/blob/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/tor-licht-timer.png)

### Ein Funknetz, das mit der Installation wächst

MeshMaster nutzt ein lokales **WLAN-Mesh**. Die Input- und Relaismodule, die ohnehin in der Installation verbaut sind, bilden gemeinsam das Funknetz und geben Nachrichten von Modul zu Modul weiter. **Separate Repeater sind dafür nicht nötig.** So kann das Netz vom Keller bis zum Dachboden und bis zum Außentor reichen, auch wenn dort kein direkter Funkkontakt zur Zentrale besteht. Die tatsächliche Reichweite hängt vom Gebäude und der Verteilung der Module ab. Die lokale Steuerung ist auf Betrieb ohne Cloud-Dienst ausgelegt.

Die Tasterseite ist für **Kleinspannung** ausgelegt. Für das Input‑3 RevC ist eine Versorgung mit **5–12 V DC** vorgesehen; der vollständige Spannungsbereich ist noch nicht freigegeben. Weniger separate Steuerleitungen können Material und Installationsaufwand sparen. Kabelquerschnitte, Schutzleiter und Absicherung richten sich nach der konkreten Installation.

### Entwicklungsstand

HCT-L entwickelt MeshMaster als zusammenhängendes System aus eigenen Modulen, Firmware, lokaler Raspberry-Pi-Zentrale, Android-App und visueller Konfiguration. Einzelne Komponenten und Funktionen werden bereits erprobt. Die gemeinsame Abnahme der Gesamtinstallation, vollständige Hardwarefreigaben und die kommerzielle Verfügbarkeit sind noch nicht bestätigt.


**HCT-L · Belgium** · [info@hct-l.com](mailto:info@hct-l.com)
