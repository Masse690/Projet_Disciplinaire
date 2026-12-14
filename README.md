# Projet Smart Campus

Projet de terminal connecté intelligent développé dans le cadre du **Projet Disciplinaire M2** à l'Université Côte d'Azur.

Ce dépôt rassemble les documents de conception d'un nœud IoT alimenté par récupération d'énergie solaire. Le démonstrateur associera un module LoRaWAN RAK3172, un gestionnaire d'énergie bq25570, un stockage d'énergie et un capteur de gaz MEMS GM-402B pour surveiller un environnement du campus.

> **Statut actuel :** sujet, architecture de base et datasheets disponibles. Le firmware, la conception KiCad, le PCB, l'antenne, le boîtier 3D et les résultats de démonstration restent à ajouter.

---

## Vue d'ensemble

L'objectif du projet est de concevoir un objet connecté autonome, depuis le choix des composants jusqu'à sa validation sur le réseau LoRaWAN.

Le projet couvre les étapes suivantes :

- conception du hardware avec KiCad ;
- intégration de capteurs ;
- développement du firmware embarqué ;
- conception et optimisation de l'antenne ;
- création d'un boîtier imprimé en 3D ;
- alimentation par panneau solaire ;
- stockage de l'énergie dans un supercondensateur ou une batterie ;
- fabrication du PCB ;
- assemblage des composants ;
- déploiement d'une démonstration sur une durée de une à deux semaines ;
- validation des communications et de la consommation énergétique.

### Architecture cible

```text
Panneau solaire
      |
      v
   bq25570
   +------+
   |      +--> stockage d'énergie
   |      |    (supercondensateur ou batterie)
   |      |
   |      +--> alimentation 3,3 V
   +------+
      |
      v
+-------------------+
| RAK3172 / STM32WL|<--> antenne LoRa 868 MHz
+-------------------+
      |
      +--> capteur de gaz GM-402B (analogique)
```

---

## Équipe

| Nom | Rôle |
|---|---|
| Noé Massé | Électronique, capteurs, réseau |
| Alec Passolunghi | Conception PCB, boîtier 3D |
| Matis Chevreaux | Antenne, Firmware |

**Encadrement :** 
- Fabien Ferrero — Université Côte d'Azur / CNRS / LEAT
- Dorian Diana — Université Côte d'Azur / LEAT
---

## Cas d'application

Le sujet propose l'utilisation d'au moins un capteur spécifique au projet. Le dépôt comprend désormais la datasheet du capteur de gaz combustibles MEMS GM-402B.

Usages possibles :

- détection de fumée dans une salle ;
- surveillance de la qualité de l'air ;
- détection de fuite de gaz ;
- alerte de sécurité dans un bâtiment ;

L'application retenue, .... à definir

---

## Architecture matérielle

### Contrôleur et radio

Le **RAK3172** est un module LoRaWAN compact basé sur le microcontrôleur STM32WLE5CC.

Caractéristiques principales :

- cœur ARM Cortex-M4 jusqu'à 48 MHz ;
- radio LoRa / LoRaWAN ;
- support LoRaWAN 1.0.3 ;
- modes OTAA et ABP ;
- communication P2P ;
- interfaces UART, I2C et GPIO ;
- tension d'alimentation comprise entre 2,0 V et 3,6 V ;
- connexion à une antenne 868 MHz par réseau RF dédié.

Exemples de consommations indiquées dans la datasheet :

| Mode | Valeur indicative |
|---|---:|
| Sleep | 1,69 µA |
| Réception | 5,22 mA |
| Émission | environ 87 mA à 20 dBm |

La valeur finale devra être mesurée sur le prototype assemblé.

### Gestion d'énergie

Le **bq25570** est un chargeur ultra-faible consommation pour applications alimentées par récupération d'énergie.

Fonctions principales :

- démarrage à froid à partir d'environ 600 mV ;
- fonctionnement normal à partir d'environ 100 mV ;
- suivi du point de puissance maximale programmable ;
- protection de la tension de batterie ;
- sortie buck régulée ;
- surcharge, sous-charge et gestion du stockage.

L'étage bq25570 doit permettre d'alimenter la charge électronique pendant les périodes de faible ensoleillement grâce à un stockage tampon.
Le dimensionnement des seuils, du pont de résistances et du budget d'énergie est détaillé dans la section [Dimensionnement énergétique](#dimensionnement-énergétique). Les résultats ci-dessous sont des calculs préliminaires ; ils ne remplacent pas les mesures sur prototype.

### Stockage d'énergie

Le stockage retenu est un supercondensateur lithium-ion (LIC) CDA **LIC0613Q3R8106**, de 10 F et 3,8 V nominal. Les seuils de charge et de décharge sont choisis pour respecter ses limites constructeur ; les calculs sont présentés dans la section [Dimensionnement énergétique](#dimensionnement-énergétique).

### Capteur de gaz GM-402B

Le **GM-402B** (Winsen) est un capteur de gaz combustibles MEMS : une micro-plaquette chauffante est usinée sur un substrat silicium et recouverte d'un matériau semi-conducteur dont la conductivité varie en présence de gaz. Sa faible consommation de chauffage et son petit format le rendent bien adapté à un nœud alimenté par récupération d'énergie solaire.

Gaz détectables :

- méthane (CH₄) : 0 à 1 000 ppm ;
- propane (C₃H₈) : 0 à 5 000 ppm ;
- autres gaz combustibles (plage indicative : 1 à 10 000 ppm).

Caractéristiques principales (datasheet v2.2) :

| Paramètre | Valeur |
|---|---:|
| Tension de chauffage VH | 2,8 V ± 0,1 V |
| Résistance de chauffage RH | 80 Ω ± 20 Ω |
| Consommation du chauffage | ≤ 80 mW |
| Tension de circuit VC | ≤ 24 V DC (test à 5,0 V) |
| Résistance du matériau sensible RS | 1 à 30 kΩ (5 000 ppm CH₄) |
| Sensibilité R0/Rs | ≥ 2 (5 000 ppm CH₄) |
| Encapsulation | céramique, format MEMS compact |

Avantages pour le projet :

- chauffage alimenté par un rail dédié de 2,8 V, distinct du rail logique 3,3 V ;
- préchauffage court, ce qui rend possibles des mesures intermittentes ;
- très petit format MEMS, favorable à l'intégration dans le boîtier 3D.

Comme pour tout capteur MOS, la mesure est relative : les valeurs brutes (chute de tension sur la résistance de charge RL) doivent être calibrées avec des concentrations connues plutôt qu'interprétées directement comme une concentration précise.

> **Puissance du chauffage à confirmer avant essai prolongé :** à 2,8 V, la loi \(P=V^2/R\) donne 98 mW pour RH = 80 Ω et 131 mW pour RH = 60 Ω. Ces résultats ne concordent pas avec la valeur « ≤ 80 mW » indiquée dans les caractéristiques reprises ci-dessus. Vérifier la révision de la datasheet et les limites du composant ; ne pas alimenter le chauffage directement en 3,3 V.

---

## Développement logiciel

La plateforme peut être programmée depuis l'environnement Arduino ou depuis les outils ST, selon le firmware retenu.

Fonctions prévues :

- initialisation du RAK3172 ;
- activation LoRaWAN ;
- commande du chauffage du GM-402B et préchauffage avant mesure ;
- acquisition périodique des capteurs ;
- conversion et calibration des mesures ;
- gestion des valeurs limites ;
- transmission via OTAA ou ABP ;
- gestion des accusés de réception ;
- configuration des périodes de sommeil ;
- adaptation du taux de transmission ;
- surveillance de la tension de stockage ;
- journalisation des événements.

Des exemples de scripts, d'envoi de données et de visualisation pourront être ajoutés dans ce dépôt lorsque l'application sera implémentée.

---

## Communications LoRaWAN

Le nœud pourra joindre un réseau LoRaWAN en utilisant OTAA ou ABP.

Les informations suivantes devront être définies pour chaque déploiement :

- région LoRaWAN ;
- identifiants OTAA ou clés ABP ;
- classe de terminal ;
- fréquence d'émission ;
- facteur d'étalement ;
- bande passante ;
- cycle de mesure ;
- payload ;
- serveur réseau ;
- application Node-RED ou serveur de visualisation.

Les clés réseau ne doivent jamais être publiées dans ce dépôt. Elles devront être stockées dans un fichier ignoré par Git ou injectées localement lors de la compilation.

---

## Antenne et conception du boîtier

### Antenne

La carte devra intégrer une solution adaptée à la fréquence choisie, généralement 868 MHz en Europe.

Travaux à réaliser :

- étude de l'impédance ;
- choix du type d'antenne ;
- optimisation dans son environnement réel ;
- mesure du diagramme ou de l'adaptation si un équipement est disponible ;
- distance entre l'antenne, le plan de masse, le panneau solaire et les composants sensibles.

### Boîtier

Le boîtier imprimé en 3D devra :

- protéger l'électronique ;
- permettre le passage ou l'intégration de l'antenne ;
- protéger le capteur tout en laissant l'air circuler ;
- faciliter l'orientation du panneau solaire ;
- permettre l'accès aux connecteurs de programmation ;
- intégrer des éventuelles fixations pour le Smart Campus.

---

## Conception PCB

La carte finale sera conçue avec KiCad et réalisée pour l'assemblage du démonstrateur.

Livrables attendus :

- schéma électrique ;
- annotation des composants ;
- liste BOM ;
- routage du PCB ;
- fichiers Gerber ;
- fichier de perçage ;
- fichiers Pick-and-Place ;
- plan de masse ;
- respect de l'intégrité RF ;
- plan d'essai et de programmation ;
- documentation d'assemblage.

Ces fichiers seront ajoutés au dépôt une fois la première révision validée.

---

## Structure du dépôt

```text
.
├── Data_sheet/                 
│   ├── mems--gm-402b--manual-v2_2.pdf
│   ├── bq25570.pdf
│   └── RAK3172.pdf
├── Hardware/
│   ├── schematics/
│   ├── kicad/
│   ├── gerber/
│   ├── bom/
│   └── 3d/
├── Projet SMART CAMPUS_27.pdf  # Sujet du projet
└── README.md

```

---

## Dimensionnement énergétique (calculs pré-essais)

Les valeurs de cette section sont des estimations pour dimensionner le prototype et préparer les essais. Elles ne constituent pas des résultats expérimentaux.

### Réglage du bq25570

Seuils visés pour le bq25570, d'après la datasheet Texas Instruments **SLUSBH2G rev. G**. Les calculs utilisent \(V_{BIAS}=1,21\ \text{V}\) typ. et les équations 2 à 5 de la datasheet.

| Seuil | Cible | Valeur calculée (E96, 1 %) | Rôle |
|---|---:|---:|---|
| VBAT_OV | 3,42 V | 3,465 V | Arrêt de charge ; environ 90 % de la tension nominale de la LIC |
| VBAT_OK_HYST (montant) | 3,42 V | 3,419 V | Réactivation des charges après remontée de la tension |
| VBAT_OK_PROG (descendant) | 2,50 V | 2,511 V | Coupure des charges, au minimum constructeur de la LIC |
| VBAT_UV (interne, non programmable) | 1,95 V typ. | — | Protection interne, sous le seuil de coupure choisi |
| VOUT (buck) | 3,30 V | 3,312 V | Rail régulé destiné au RAK3172 |

Le seuil descendant parfois associé à « 20 % de charge » (0,76 V) n'est pas utilisable : le seuil interne de sous-tension du bq25570 est fixe à environ 1,95 V et la LIC ne doit pas descendre sous 2,5 V. La fenêtre 3,42–2,5 V représente environ 27 J exploitables. À 2,5 V, il reste environ 43 % de l'énergie théorique stockée à 3,8 V ; les 27 J exploitables représentent environ 38 % de cette énergie théorique totale.

#### Matrice de résistances

Les équations utilisées sont :

- \(VBAT\_OV = (3/2)\,V_{BIAS}\,(1+R_{OV2}/R_{OV1})\)
- \(VBAT\_OK\_PROG = V_{BIAS}\,(1+R_{OK2}/R_{OK1})\)
- \(VBAT\_OK\_HYST = V_{BIAS}\,(1+(R_{OK2}+R_{OK3})/R_{OK1})\)
- \(VOUT = V_{BIAS}\,(R_{OUT1}+R_{OUT2})/R_{OUT1}\)

La somme des résistances de chaque pont est maintenue autour de 13 MΩ (plage recommandée : 11–15 MΩ).

| Pont | Résistances E96, 1 % | Somme | Résultat calculé |
|---|---|---:|---|
| OV | R_OV1 = 6,81 MΩ ; R_OV2 = 6,19 MΩ | 13,00 MΩ | VBAT_OV = 3,465 V |
| OK | R_OK1 = 4,64 MΩ ; R_OK2 = 4,99 MΩ ; R_OK3 = 3,48 MΩ | 13,11 MΩ | VBAT_OK_PROG = 2,511 V ; VBAT_OK_HYST = 3,419 V |
| OUT | R_OUT1 = 4,75 MΩ ; R_OUT2 = 8,25 MΩ | 13,00 MΩ | VOUT = 3,312 V |

Hiérarchie obtenue : **1,95 V ≤ 2,511 V < 3,419 V ≤ 3,465 V ≤ 3,8 V**.

### LIC et contraintes d'architecture

| Paramètre | Valeur de dimensionnement |
|---|---:|
| Référence | CDA LIC0613Q3R8106 |
| Capacité | 10 F |
| Tension nominale / surtension | 3,8 V / 4,2 V |
| Tension minimale | 2,5 V |
| ESR à 1 kHz | 1,5 Ω |
| Courant nominal / maximal | 50 mA / 0,3 A |
| Courant de fuite indiqué | 1 µA |
| Énergie utile entre 3,42 V et 2,5 V | \(0,5 \times 10 \times (3,42^2-2,5^2)\) ≈ 27 J |
| Énergie théorique entre 3,8 V et 0 V | \(0,5 \times 10 \times 3,8^2\) ≈ 72 J |

Points de conception à respecter :

- **Panneau solaire :** la marge \(V_{DELTA}\) d'au moins 400 mV conduit à viser un \(V_{OC}\) inférieur ou égal à environ 3,0 V pour le seuil de charge calculé.
- **MPPT :** relier VOC_SAMP à VSTOR pour un point de fonctionnement visé à 80 % de \(V_{OC}\).
- **Chauffage GM-402B :** utiliser un rail dédié de 2,8 V ± 0,1 V, piloté par GPIO. La puissance calculée à cette tension doit être vérifiée par rapport à la limite réelle de la datasheet avant de fixer le temps de chauffe.
- **TX et chauffage :** ne pas les activer simultanément. Le courant de crête estimé atteint environ 134 mA (47 mA heater au cas RH = 60 Ω + 87 mA TX), au-dessus des 110 mA retenus pour le buck. Séquencer mesure, repos, puis transmission.
- **Cold start :** maintenir les charges isolées par MOSFET tant que VBAT_OK n'est pas actif.
- **Rail VOUT :** vérifier expérimentalement la régulation 3,3 V sur toute la plage de tension de la LIC, en particulier près de 2,5 V. La cible VOUT calculée (3,312 V) ne garantit pas à elle seule une régulation lorsque VSTOR est inférieur à la tension de sortie.

### Bilan énergétique estimatif

Le bilan considère que la transmission est décalée de la mesure. L'énergie de chauffe est calculée côté VSTOR à partir du courant fourni au chauffage, de VOUT = 3,312 V et d'un rendement buck de 0,9. À RH = 80 Ω, \(I_H=2,8/80=35\) mA et \(P_{VSTOR}\approx 3,312 \times 35\text{ mA}/0,9=129\) mW, arrondi à 128 mW. À RH = 60 Ω, le courant de chauffage monte à environ 47 mA ; ce cas doit être vérifié contre la limite de puissance du capteur.

| Phase | Durée indicative | Puissance côté VSTOR | Courant de crête indicatif |
|---|---:|---:|---:|
| Chauffage ON (rail 2,8 V) | 45 s (T90 ≈ 40 s selon la Fig. 5 du manuel) ou 15 s (mesure réduite) | ≈ 128 mW à RH = 80 Ω | ≈ 35 mA ; ≈ 47 mA si RH = 60 Ω |
| Mesure ADC, chauffage OFF | < 1 s | Négligeable devant la chauffe | ≈ 1 mA |
| Repos avant émission | ≥ 1 s | Sommeil | 5,8 µA |
| TX LoRa, 25 octets, BW 125 kHz | SF7 : 57 ms ; SF10 : 377 ms ; SF12 : 1,34 s | ≈ 319 mW | ≈ 87 mA |
| Sommeil | Reste de la période | ≈ 21 µW | 5,8 µA |

Pour SF10, l'énergie par cycle est estimée à **environ 5,9 J avec 45 s de chauffe** et **2,0 J avec 15 s de chauffe**. La transmission représente environ 0,12 J à SF10 (0,02 à 0,43 J selon le facteur d'étalement) ; le chauffage domine le budget. Le courant TX seul reste sous 110 mA, mais son cumul avec la chauffe ne le serait pas.

#### Consommation journalière et autonomie théorique sans soleil (SF10)

Les valeurs incluent environ 1,5 à 1,8 J/j de sommeil et sont arrondies. L'autonomie divise les 27 J exploitables de la LIC par la consommation journalière moyenne ; elle ne tient pas compte du vieillissement, de la température ni des pertes supplémentaires du prototype.

| Cadence | Chauffe | Énergie/cycle | Énergie/jour | Puissance moyenne | Autonomie sur 27 J |
|---:|---:|---:|---:|---:|---:|
| 15 min | 45 s | 5,9 J | 568 J | 6,6 mW | 1,1 h |
| 30 min | 45 s | 5,9 J | 285 J | 3,3 mW | 2,3 h |
| 60 min | 45 s | 5,9 J | 143 J | 1,7 mW | 4,5 h |
| 15 min | 15 s | 2,0 J | 198 J | 2,3 mW | 3,3 h |
| 30 min | 15 s | 2,0 J | 100 J | 1,2 mW | 6,5 h |
| 60 min | 15 s | 2,0 J | 51 J | 0,6 mW | 13 h |

#### Recharge solaire requise

- Puissance moyenne à récolter estimée : 0,6 à 6,6 mW selon le scénario.
- Panneau de référence : 44 mW crête (Vmp = 2 V, 22 mA, Voc < 3 V). Avec 5 h équivalentes de soleil, un facteur de déclassement de 0,5 et un rendement de charge de 0,8, l'énergie récupérée est d'environ **317 J/jour**.
- À vérifier en conditions réelles : ensoleillement, orientation, ombrage, rendement de conversion et durée de chauffe.
- Pour viser plus de 6 h d'autonomie théorique : cadence de 30 min avec 15 s de chauffe (≈ 6,5 h) ou de 60 min avec 15 s de chauffe (≈ 13 h). À 60 min avec 45 s de chauffe, l'autonomie estimée n'est que d'environ 4,5 h. La chauffe réduite doit d'abord être validée sur banc pour vérifier la répétabilité de la mesure.

### Hypothèses de calcul

RH = 80 Ω (plage 60–100 Ω), chauffage à 2,8 V depuis VOUT = 3,312 V, rendement buck = 0,9, VSTOR moyen = 3,0 V, sommeil total = 5,8 µA (RAK3172 1,69 µA + bq25570 0,49 µA + fuite LIC 1 µA + LDO 1,6 µA + front-end), TX = 87 mA à 20 dBm, payload LoRaWAN PHY = 25 octets, CR 4/5, préambule 8, BW = 125 kHz. Ces hypothèses et le budget doivent être confrontés aux mesures du prototype ; les mesures de courant et de tension sont décrites ci-dessous.

## Tests et validation

Les validations prévues comprennent :

- vérification du schéma et du routage ;
- test de démarrage du bq25570 et mesure des seuils VBAT_OV, VBAT_OK_HYST et VBAT_OK_PROG ;
- mesure de la régulation VOUT sur la plage de tension de la LIC et vérification du comportement près du seuil bas ;
- mesure des tensions et du courant de charge/décharge du stockage ;
- mesure du rail heater, du courant et de la puissance réels à RH mesurée ; vérification préalable de la limite constructeur ;
- comparaison des durées de chauffe (15 s et 45 s) et validation de la répétabilité de mesure ;
- calibration du capteur ;
- vérification du courant sommeil total et de ses contributions ;
- mesure du courant de réception ;
- mesure du courant d'émission ;
- vérification que le chauffage et le TX sont bien séquencés et que la limite de courant du buck est respectée ;
- test OTAA ou ABP ;
- validation de la portée ;
- démonstration extérieure ;
- mesure de l'énergie consommée par cycle et comparaison au bilan estimatif ;
- mesure de la recharge solaire et analyse de l'autonomie sur plusieurs jours avec les temporisations réelles.

Les seuils, courants, puissances, durées et conditions de mesure seront consignés avec leur incertitude. Les résultats expérimentaux seront ajoutés séparément des estimations présentées dans le [dimensionnement énergétique](#dimensionnement-énergétique), avec captures, tableaux ou graphiques dès qu'ils seront disponibles.

---

## Installation

### Prérequis prévus

- Arduino IDE avec le cœur RAKwireless, ou environnement STM32 compatible ;
- KiCad pour consulter ou modifier les fichiers hardware ;
- outil de terminal série ;
- compte réseau LoRaWAN ;
- chaîne d'alimentation solaire adaptée ;
- chargeur ou alimentation pour les essais.

### Firmware

Le firmware n'est pas encore ajouté au dépôt. Une fois disponible, cette section devra fournir :

```text
git clone https://github.com/Masse690/Projet_Disciplinaire.git
cd Projet_Disciplinaire
```

Puis les instructions exactes d'installation des dépendances, de compilation et de téléversement.

---

## Critères d'évaluation

| Critère | Pondération |
|---|---:|
| Technique : complexité du système | 30 % |
| Applicabilité : maturité et utilité du démonstrateur | 25 % |
| Présentation : qualité, clarté et réponses aux questions | 25 % |
| Consommation : optimisation énergétique | 20 % |

---

## Planning

| Période | Travaux |
|---|---|
| Phase actuelle | Analyse du sujet, composants et architecture |
| À venir | Sélection finale du cas d'application et du capteur |
| À venir | Modélisation et conception de l'antenne |
| À venir | Développement du firmware |
| À venir | Conception PCB sous KiCad |
| Décembre 2026 | Finalisation de la carte électronique |
| Janvier 2027 | Fabrication de la carte |
| À venir | Assemblage avec pochoir et four à fusion |
| À venir | Tests électriques, LoRaWAN et autonomie |
| À venir | Déploiement sur une à deux semaines |

---

## Ressources

- [Sujet du projet](Projet%20SMART%20CAMPUS_27.pdf)
- [Datasheet RAK3172](Data_sheet/RAK3172.pdf)
- [Datasheet bq25570](Data_sheet/bq25570.pdf)
- [Manuel GM-402B](Data_sheet/mems--gm-402b--manual-v2_2.pdf)
- [Page produit Winsen GM-402B](https://www.winsen-sensor.com/sensors/mems-gas-sensor/gm402b.html)
- [Documentation RAK3172](https://docs.rakwireless.com/product-categories/wisduo/rak3172-module/overview/)
- [Documentation Texas Instruments bq25570](https://www.ti.com/product/BQ25570)
- [Exemple de plateforme EDU RAK 2026](https://github.com/DorianDIANA/EDU_RAK_2026)

---

## Démonstration

Des images, vidéos, résultats de portée, graphiques de consommation et données du réseau seront ajoutés après les premiers essais.

## Licence

Licence à définir avant la diffusion publique du projet.