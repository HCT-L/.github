# HCT-L · Home Control Technology

[Deutsch](https://github.com/HCT-L/.github/blob/main/profile/README.md) · [English](https://github.com/HCT-L/.github/blob/main/profile/README.en.md) · **Français** · [Español](https://github.com/HCT-L/.github/blob/main/profile/README.es.md)

## MeshMaster : domotique sans cloud

Nous développons MeshMaster pour **piloter et configurer un bâtiment localement depuis une seule application**. Une centrale locale associe nos **modules MeshCore 3** à des **appareils Zigbee et Wi-Fi compatibles de différents fabricants**. Les règles s’exécutent dans le bâtiment, pas dans le cloud. La commande locale est conçue pour continuer sans Internet si la centrale, les appareils et leurs liaisons radio restent disponibles.

**Les câbles de commande entre capteurs et actionneurs ne sont plus nécessaires.** MeshCore 3, Zigbee et Wi-Fi transmettent les signaux. Les alimentations, les liaisons entre actionneurs et charges et les protections électriques restent nécessaires. MeshCore 3 est un **réseau maillé qui se forme et se rétablit automatiquement** : les modules se connectent, relaient les messages et cherchent un autre chemin radio en cas de panne, s’il en existe un à portée.

### Configurer avec ModulVisual

Après l’installation, attribuez les appareils à leurs pièces dans l’application. Dans **ModulVisual**, glissez-déposez boutons, capteurs et actionneurs sur l’espace de travail et reliez-les aux blocs fonctionnels. **Build** vérifie la configuration. Si la vérification réussit, la centrale active les nouvelles règles sans recâblage des appareils.

### Éclairage : un interrupteur, une lampe. Ou plusieurs.

Dans un circuit classique simple, le câblage détermine quel interrupteur allume et éteint quelle lampe. Avec MeshMaster, l’interrupteur envoie son signal à la centrale. Un **bloc d’éclairage** traite le signal et pilote les relais des luminaires par sa sortie.

- **Entrées :** Un bouton mural, un interrupteur, un détecteur de mouvement ou un interrupteur virtuel dans l’application peut commander le même circuit. Une entrée physique se configure en bouton-poussoir ou en interrupteur.
- **Logique :** Le bloc peut allumer la lumière sur détection de mouvement, l’éteindre avec une minuterie ou la faire clignoter lorsqu’une règle liée signale une alarme.
- **Sorties :** Ajoutez le relais d’une seconde lampe à la même sortie, ou l’entrée d’un second interrupteur au bloc d’éclairage. Après un **Build** réussi, la centrale applique la nouvelle logique sans nouveau câble de commande entre les points de commande et les luminaires.

### Chauffage : consigne par pièce et pause quand la fenêtre est ouverte

Reliez la sonde de température et la vanne du radiateur au **bloc de chauffage** de la pièce et choisissez la température souhaitée. La centrale compare la mesure à la consigne et pilote la vanne. Un thermostat compatible peut fournir la consigne, mais la centrale garde la commande de la vanne.

Ajoutez un **contact de fenêtre** comme entrée. La demande de chauffage de la pièce est suspendue tant que la fenêtre est ouverte, puis la régulation reprend à la fermeture. Plusieurs vannes dans la même pièce peuvent partager le bloc.

### Alarme : surveiller une pièce ou regrouper plusieurs pièces

Glissez un contact de porte ou de fenêtre, un détecteur de mouvement ou un capteur d’eau dans le **bloc d’alarme** de la pièce. Choisissez quels signaux déclenchent une notification ou une réaction, par exemple un éclairage clignotant. Une **centrale d’alarme** peut regrouper plusieurs pièces. Ajoutez de nouveaux capteurs comme entrées, sans nouveaux câbles de commande jusqu’aux actionneurs.

**État du projet :** MeshMaster est en développement. Ces exemples décrivent le fonctionnement visé ; toutes les fonctions et combinaisons d’appareils ne sont pas encore validées. Les fonctions d’alarme ne remplacent pas un système certifié.

[Ouvrir le site](https://hct-l.com/?lang=fr) · [info@hct-l.com](mailto:info@hct-l.com)
