<div align="center">
  <img src="https://avatars.githubusercontent.com/u/360344336?v=4" alt="Logo HCT-L" width="128">
  <h1>HCT-L · Home Control Technology</h1>
</div>

[🇩🇪 Deutsch](https://github.com/HCT-L/.github/blob/main/profile/README.md) · [🇬🇧 English](https://github.com/HCT-L/.github/blob/main/profile/README.en.md) · **🇫🇷 Français** · [🇪🇸 Español](https://github.com/HCT-L/.github/blob/main/profile/README.es.md)

## MeshMaster : moins de câbles de commande. Modifiez les circuits à l'écran.

Avec **MeshMaster**, vous définissez dans le logiciel quel luminaire est commandé par un bouton-poussoir. Un interrupteur peut commander un luminaire aujourd'hui et éclairer aussi le jardin demain, sans tirer de nouveau câble de commande entre ces endroits.

[![La même pièce avec deux points de commande et un plafonnier : câblage classique et alimentation locale avec commandes radio MeshMaster.](https://raw.githubusercontent.com/HCT-L/.github/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/klassisch-und-meshmaster.fr.png)](https://github.com/HCT-L/.github/blob/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/klassisch-und-meshmaster.fr.png)

*Même pièce, même utilisation : les deux boutons commandent le même luminaire. MeshMaster ne nécessite aucun câble de commande entre les boutons ni entre un bouton et le luminaire.*

### Comment fonctionne l'installation

1. **Commuter près du récepteur.** Le luminaire dispose d'une alimentation permanente. Un module relais MeshMaster le commande. Le concept MeshMaster ne nécessite pas de câble de commande séparé entre le bouton mural et le relais.
2. **Acquérir les entrées localement.** Un module d'entrée lit les boutons-poussoirs, interrupteurs ou capteurs raccordés. Dans une installation conçue pour MeshMaster, les liaisons de commande entre interrupteurs va-et-vient disparaissent également.
3. **Relier virtuellement.** Dans **MeshMaster Config**, reliez les entrées, blocs fonctionnels et sorties sur un espace graphique. Un **Build** réussi valide la configuration, la transmet à la centrale locale et l'active.

> Les liaisons virtuelles remplacent les câbles de commande, pas les alimentations, les câbles de puissance ni les protections électriques. Les dessins illustrent le principe ; ce ne sont pas des schémas de raccordement.

### Exemples d'utilisation

| Exemple | Fonctionnement de MeshMaster |
| --- | --- |
| **Commander un luminaire du jardin depuis la maison** | Le luminaire nécessite une alimentation permanente, un module relais adapté et une couverture mesh. Le logiciel définit le bouton intérieur qui le commande. |
| **Trois entrées, trois luminaires** | Chaque luminaire reste commandable individuellement. Vous pouvez aussi allumer les trois au coucher du soleil ou les éteindre avec une minuterie, sans relier les interrupteurs par câble. |
| **Éclairage extérieur à l'ouverture du portail** | Lorsque le portail atteint la fin de course ouverte, une minuterie déclenche l'éclairage extérieur. Le coucher du soleil active la minuterie ; le lever du soleil la désactive. Aucun câble de commande du portail au luminaire ni relais temporisé séparé n'est nécessaire. |

[![Le coucher du soleil active la minuterie, la fin de course ouverte du portail la déclenche, le lever du soleil la désactive ; la minuterie commande le luminaire via un relais.](https://raw.githubusercontent.com/HCT-L/.github/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/tor-licht-timer.fr.png)](https://github.com/HCT-L/.github/blob/1ff7d770d8f71e80b903335836a5bf91bced0d1e/profile/assets/tor-licht-timer.fr.png)

### Un réseau sans fil qui grandit avec l'installation

MeshMaster utilise un **réseau Wi-Fi maillé** local. Les modules d'entrée et relais déjà installés constituent ensemble le réseau et transmettent les messages de module en module. **Aucun répéteur séparé n'est nécessaire.** Le réseau peut couvrir la cave, les combles et le portail extérieur, même sans liaison directe avec la centrale. La couverture réelle dépend du bâtiment et de l'emplacement des modules. La commande locale est conçue pour fonctionner sans service cloud.

Les boutons sont conçus pour la **très basse tension**. Une alimentation de **5–12 V DC** est prévue pour l'Input-3 RevC ; la plage complète de tension n'est pas encore validée. La réduction des câbles de commande peut économiser du matériel et du temps de pose. Les sections de câble, conducteurs de protection et protections dépendent de l'installation.

### État du développement

HCT-L développe MeshMaster comme un système intégré comprenant ses propres modules, le micrologiciel, une centrale locale Raspberry Pi, une application Android et la configuration visuelle. Des composants et fonctions sont déjà testés. La validation de l'installation complète, les homologations du matériel et la disponibilité commerciale ne sont pas encore confirmées.

**HCT-L · Belgium** · [info@hct-l.com](mailto:info@hct-l.com)
