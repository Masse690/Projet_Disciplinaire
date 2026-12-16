# Projet Smart Campus

Projet de terminal connecté intelligent développé dans le cadre du **Projet Disciplinaire M2** à l'Université Côte d'Azur.

Ce dépôt rassemble les documents de conception d'un nœud IoT alimenté par récupération d'énergie solaire. Le démonstrateur associera un module LoRaWAN RAK3172, un gestionnaire d'énergie bq25570, un stockage d'énergie de type supercondensateur lithium-ion (LIC) et un capteur de gaz MEMS MiCS-5524 (SGX Sensortech) pour surveiller un environnement du campus.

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
- stockage de l'énergie dans une supercapacité lithium-ion (LIC) ;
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
   |      +--> LIC CDA 10 F / 3,8 V (VBAT, ~27 J exploitables)
   |      |
   |      +--> buck interne -> VOUT 3,3 V (net PWR)
   +------+
      |
      v
+---------------------+
| RAK3172 / STM32WL  |<--> antenne LoRa 868 MHz
+---------------------+
      |
      +--> capteur de gaz MiCS-5524 (analogique)
             chauffage : PWR -> R2 27 ohm -> heater -> 2N7002 (low-side, GPIO)
             mesure    : Rs -> RL 1 kohm -> GND, chute de tension lue par l'ADC
```

Aucun convertisseur dédié au capteur : le heater est alimenté depuis le rail 3,3 V commun à travers une résistance série (voir [Capteur de gaz MiCS-5524](#capteur-de-gaz-mics-5524)).

---

## Équipe


| Nom              | Rôle                           |
| ---------------- | ------------------------------ |
| Noé Massé        | Électronique, capteurs, réseau |
| Alec Passolunghi | Conception PCB, boîtier 3D     |
| Matis Chevreaux  | Antenne, Firmware              |


**Encadrement :** 

- Fabien Ferrero — Université Côte d'Azur / CNRS / LEAT
- Dorian Diana — Université Côte d'Azur / LEAT

---

## Cas d'application

Le sujet propose l'utilisation d'au moins un capteur spécifique au projet. Le dépôt comprend désormais la datasheet du capteur de gaz MiCS-5524 (SGX Sensortech), qui remplace le GM-402B initialement envisagé.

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


| Mode      | Valeur indicative      |
| --------- | ----------------------: |
| Sleep     | 1,69 µA                |
| Réception | 5,22 mA                |
| Émission  | environ 87 mA à 20 dBm |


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

### Capteur de gaz MiCS-5524

Le **MiCS-5524** (SGX Sensortech, datasheet 1084 rev 6) est un capteur de gaz MEMS à couche sensible MOS : une micro-plaquette chauffante est usinée sur un substrat silicium et recouverte d'un matériau semi-conducteur dont la conductivité varie en présence de gaz. Il remplace le GM-402B initialement prévu, avec une consommation de chauffage similaire (76 mW contre ≤ 80 mW) et un format encore plus compact (5 × 7 × 1,55 mm).

Gaz détectables (alimentation continue du heater, 25 °C, 50 %HR) :


| Gaz                      | Plage          |
| ------------------------ | --------------: |
| Monoxyde de carbone (CO) | 1 à 1 000 ppm  |
| Éthanol (C₂H₆OH)         | 10 à 500 ppm   |
| Hydrogène (H₂)           | 1 à 1 000 ppm  |
| Ammoniac (NH₃)           | 1 à 500 ppm    |
| Méthane (CH₄)            | &gt; 1 000 ppm |


Caractéristiques principales (datasheet 1084 rev 6) :


| Paramètre                                            | Valeur             |
| ---------------------------------------------------- | ------------------: |
| Tension de chauffage VH                              | 2,4 V typ.         |
| Courant de chauffage IH                              | 32 mA typ.         |
| Puissance de chauffage PH                            | 76 mW (71 à 81 mW) |
| Résistance de chauffage RH                           | 74 Ω (66 à 82 Ω)   |
| Puissance max du heater (à ne pas dépasser)          | 88 mW              |
| Puissance max de la couche sensible                  | 8 mW               |
| Résistance en air R0                                 | 100 à 1 500 kΩ     |
| Facteur de sensibilité S60 (Rs air / Rs à 60 ppm CO) | 1,2 à 50           |
| Résistance de charge RL                              | ≥ 820 Ω (minimum)  |
| Température de fonctionnement                        | −30 à +85 °C       |
| Humidité relative                                    | 5 à 95 %RH         |


#### Circuit de chauffage (sans convertisseur dédié)

Le heater n'a besoin que de 2,4 V : il est alimenté depuis le rail commun PWR (VOUT 3,3 V) à travers une **résistance série R2 = 27 Ω**, et commuté par un **NMOS 2N7002 en low-side** piloté par un GPIO. La datasheet recommande 5 V + 82 Ω ; le principe est identique, adapté au rail 3,3 V disponible.

```text
PWR (VOUT 3,31 V)
   |
   +---[R2 27 ohm]--- Heater (Rh1-Rh2, R_H 74 ohm) --- Drain 2N7002 --- Source --- GND
                                                        Grille ^ --- GPIO "HEAT_EN"
   +---[Rs (100 kohm - 1,5 Mohm)]---+---[RL 1 kohm]--- GND
                                    |
                                    +---> entrée ADC : V = PWR * RL / (RL + Rs)
```

Vérification du point de chauffage à VOUT = 3,312 V :


| RH (Ω)    | IH (mA) | VH (V) | PH (mW) |
| ---------: | -------: | ------: | -------: |
| 66 (mini) | 35,6    | 2,35   | 83,7    |
| 74 (typ)  | 32,8    | 2,43   | 79,6    |
| 82 (maxi) | 30,4    | 2,49   | 75,7    |


La puissance reste dans la fenêtre 71–81 mW (typ.) et sous la limite absolue de 88 mW pour toute la tolérance de RH. Le 2N7002 ajoute quelques ohms (R\_DS\_on à V\_GS = 3,3 V) : la chute est inférieure à 0,2 V à 33 mA, à confirmer sur la fiche du composant retenu (un équivalent logic-level type BSS138 est une alternative si la marge est trop juste). GPIO haut = chauffage ; au reset ou pendant le cold-start (GPIO en haute impédance), le heater est éteint par défaut.

Comme pour tout capteur MOS, la mesure est relative : les valeurs brutes (chute de tension sur RL) doivent être calibrées avec des concentrations connues plutôt qu'interprétées directement comme une concentration précise. R0 étant très élevée (100 kΩ à 1,5 MΩ), la tension sur RL en air reste faible (2 à 33 mV avec RL = 1 kΩ) ; une valeur de RL plus grande (10 à 100 kΩ, toujours ≥ 820 Ω) pourra être retenue après essais pour améliorer la dynamique.

Précautions de la datasheet : brasage refusion en atmosphère neutre sans vapeurs de flux ; ne pas exposer aux solvants organiques, vapeurs de silicone ou fumée de cigarette (empoisonnement de la couche sensible) ; manipulation sous protection ESD ; placer le capteur dans un boîtier filtré le protégeant de l'eau et de la poussière.

> **Point de vigilance KiCad :** sur le schéma actuel, le condensateur C4 100 nF est en **série** dans la voie de mesure : il bloque la composante continue et rend la mesure de Rs impossible. Le placer en parallèle (nœud de mesure vers GND, filtrage) ou le supprimer, et vérifier que le signal part bien d'une entrée ADC.

---

## Développement logiciel

La plateforme peut être programmée depuis l'environnement Arduino ou depuis les outils ST, selon le firmware retenu.

Fonctions prévues :

- initialisation du RAK3172 ;
- activation LoRaWAN ;
- commande du chauffage du MiCS-5524 via le NMOS 2N7002 (GPIO HEAT\_EN) et préchauffage avant mesure ;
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
│   ├── mics-5524.pdf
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


| Seuil                                | Cible       | Valeur calculée (E96, 1 %) | Rôle                                                            |
| ------------------------------------ | -----------: | --------------------------: | --------------------------------------------------------------- |
| VBAT\_OV                             | 3,42 V      | 3,465 V                    | Arrêt de charge ; environ 90 % de la tension nominale de la LIC |
| VBAT\_OK\_HYST (montant)             | 3,42 V      | 3,419 V                    | Réactivation des charges après remontée de la tension           |
| VBAT\_OK\_PROG (descendant)          | 2,50 V      | 2,511 V                    | Coupure des charges, au minimum constructeur de la LIC          |
| VBAT\_UV (interne, non programmable) | 1,95 V typ. | —                          | Protection interne, sous le seuil de coupure choisi             |
| VOUT (buck)                          | 3,30 V      | 3,312 V                    | Rail régulé PWR (RAK3172 + capteur)                             |


Le seuil descendant parfois associé à « 20 % de charge » (0,76 V) n'est pas utilisable : le seuil interne de sous-tension du bq25570 est fixe à environ 1,95 V et la LIC ne doit pas descendre sous 2,5 V. La fenêtre 3,42–2,5 V représente environ 27 J exploitables. À 2,5 V, il reste environ 43 % de l'énergie théorique stockée à 3,8 V ; les 27 J exploitables représentent environ 38 % de cette énergie théorique totale.

#### Matrice de résistances

Les équations utilisées sont :

- \(VBAT\_OV = (3/2)\,V_{BIAS}\,(1+R_{OV2}/R_{OV1})\)
- \(VBAT\_OK\_PROG = V_{BIAS}\,(1+R_{OK2}/R_{OK1})\)
- \(VBAT\_OK\_HYST = V_{BIAS}\,(1+(R_{OK2}+R_{OK3})/R_{OK1})\)
- \(VOUT = V_{BIAS}\,(R_{OUT1}+R_{OUT2})/R_{OUT1}\)

La somme des résistances de chaque pont est maintenue autour de 13 MΩ (plage recommandée : 11–15 MΩ).


| Pont | Résistances E96, 1 %                                   | Somme    | Résultat calculé                                    |
| ---- | ------------------------------------------------------ | --------: | --------------------------------------------------- |
| OV   | R\_OV1 = 6,81 MΩ ; R\_OV2 = 6,19 MΩ                    | 13,00 MΩ | VBAT\_OV = 3,465 V                                  |
| OK   | R\_OK1 = 4,64 MΩ ; R\_OK2 = 4,99 MΩ ; R\_OK3 = 3,48 MΩ | 13,11 MΩ | VBAT\_OK\_PROG = 2,511 V ; VBAT\_OK\_HYST = 3,419 V |
| OUT  | R\_OUT1 = 4,75 MΩ ; R\_OUT2 = 8,25 MΩ                  | 13,00 MΩ | VOUT = 3,312 V                                      |


Hiérarchie obtenue : **1,95 V ≤ 2,511 V &lt; 3,419 V ≤ 3,465 V ≤ 3,8 V**.

### LIC et contraintes d'architecture


| Paramètre                            | Valeur de dimensionnement                      |
| ------------------------------------ | ----------------------------------------------: |
| Référence                            | CDA LIC0613Q3R8106                             |
| Capacité                             | 10 F                                           |
| Tension nominale / surtension        | 3,8 V / 4,2 V                                  |
| Tension minimale                     | 2,5 V                                          |
| ESR à 1 kHz                          | 1,5 Ω                                          |
| Courant nominal / maximal            | 50 mA / 0,3 A                                  |
| Courant de fuite indiqué             | 1 µA                                           |
| Énergie utile entre 3,42 V et 2,5 V  | \(0,5 \times 10 \times (3,42^2-2,5^2)\) ≈ 27 J |
| Énergie théorique entre 3,8 V et 0 V | \(0,5 \times 10 \times 3,8^2\) ≈ 72 J          |


Points de conception à respecter :

- **Panneau solaire :** la marge \(V_{DELTA}\) d'au moins 400 mV conduit à viser un \(V_{OC}\) inférieur ou égal à environ 3,0 V pour le seuil de charge calculé.
- **MPPT :** relier VOC\_SAMP à VSTOR pour un point de fonctionnement visé à 80 % de \(V_{OC}\).
- **Chauffage MiCS-5524 :** pas de LDO ni de convertisseur dédié ; heater alimenté depuis VOUT (PWR 3,3 V) à travers R2 = 27 Ω, commuté par un NMOS 2N7002 en low-side piloté par GPIO. Puissance obtenue : 76 à 84 mW selon RH (66–82 Ω), dans la fenêtre 71–88 mW de la datasheet. Ne jamais supprimer R2 : à 3,3 V directs, le heater dépasserait largement sa limite (P = V²/R).
- **TX et chauffage :** ne pas les activer simultanément. Le courant de crête estimé atteint environ 120 mA côté VOUT (33 mA heater + 87 mA TX), au-dessus des 110 mA retenus pour le buck. Séquencer mesure, repos, puis transmission.
- **Cold start :** le GPIO de commande du heater étant en haute impédance au démarrage, le 2N7002 maintient le chauffage éteint tant que le firmware ne le commande pas.
- **Pass-mode du buck :** lorsque VSTOR passe sous \~3,4 V, VOUT suit VSTOR et descend jusqu'à 2,5 V ; la puissance de chauffe chute alors (45 à 65 mW) et les spécifications du capteur ne sont plus garanties en fin de décharge. Ne pas interpréter les mesures faites près du seuil bas.
- **Rail VOUT :** vérifier expérimentalement la régulation 3,3 V sur toute la plage de tension de la LIC, en particulier près de 2,5 V. La cible VOUT calculée (3,312 V) ne garantit pas à elle seule une régulation lorsque VSTOR est inférieur à la tension de sortie.

### Bilan énergétique estimatif

Le bilan considère que la transmission est décalée de la mesure. Le chauffage est alimenté depuis VOUT = 3,312 V à travers R2 = 27 Ω : à RH = 74 Ω, \(I_H = 3,312/101 = 33\) mA, \(P_{heater} \approx 80\) mW et la puissance ramenée côté VSTOR vaut \(3,312 \times 33\text{ mA}/0,9 \approx 121\) mW. À RH = 66 Ω, le courant monte à 35,6 mA (83,7 mW dans le heater, sous la limite absolue de 88 mW).


| Phase                                       | Durée indicative                                                        | Puissance côté VSTOR          | Courant de crête indicatif     |
| ------------------------------------------- | -----------------------------------------------------------------------: | -----------------------------: | ------------------------------: |
| Chauffage ON (VOUT -&gt; 27 Ω -&gt; 2N7002) | 45 s ou 15 s (à valider : T90 non spécifié dans la datasheet MiCS-5524) | ≈ 121 mW à RH = 74 Ω          | ≈ 33 mA ; ≈ 36 mA si RH = 66 Ω |
| Mesure ADC, chauffage OFF                   | &lt; 1 s                                                                | Négligeable devant la chauffe | ≈ 1 mA                         |
| Repos avant émission                        | ≥ 1 s                                                                   | Sommeil                       | ≈ 4,2 µA                       |
| TX LoRa, 25 octets, BW 125 kHz              | SF7 : 57 ms ; SF10 : 377 ms ; SF12 : 1,34 s                             | ≈ 320 mW                      | ≈ 87 mA                        |
| Sommeil                                     | Reste de la période                                                     | ≈ 13 µW (4,2 µA)              | ≈ 4,2 µA                       |


Le courant de sommeil a baissé par rapport à la version avec LDO (5,8 µA -&gt; 4,2 µA : RAK3172 1,69 µA + bq25570 0,49 µA + fuite LIC 1 µA + front-end). En revanche, le pont de mesure du capteur reste alimenté en continu : avec R0 entre 100 kΩ et 1,5 MΩ, il consomme 2 à 33 µA (0,6 à 9,4 J/jour selon le composant réel). Cette valeur, mesurée sur prototype, devra être ajoutée au bilan ; si elle s'avère pénalisante, le pont sera alimenté par un GPIO plutôt que directement depuis PWR.

Pour SF10, l'énergie par cycle est estimée à **environ 5,6 J avec 45 s de chauffe** et **1,9 J avec 15 s de chauffe**. La transmission représente environ 0,12 J à SF10 (0,02 à 0,43 J selon le facteur d'étalement) ; le chauffage domine le budget. Le courant TX seul reste sous 110 mA, mais son cumul avec la chauffe ne le serait pas (≈ 120 mA).

#### Consommation journalière et autonomie théorique sans soleil (SF10)

Les valeurs incluent environ 1,1 J/j de sommeil et sont arrondies. L'autonomie divise les 27 J exploitables de la LIC par la consommation journalière moyenne ; elle ne tient pas compte du vieillissement, de la température, du courant du pont de mesure ni des pertes supplémentaires du prototype.


| Cadence | Chauffe | Énergie/cycle | Énergie/jour | Puissance moyenne | Autonomie sur 27 J |
| -------: | -------: | -------------: | ------------: | -----------------: | ------------------: |
| 15 min  | 45 s    | 5,6 J         | 534 J        | 6,2 mW            | 1,2 h              |
| 30 min  | 45 s    | 5,6 J         | 268 J        | 3,1 mW            | 2,4 h              |
| 60 min  | 45 s    | 5,6 J         | 134 J        | 1,6 mW            | 4,8 h              |
| 15 min  | 15 s    | 1,9 J         | 186 J        | 2,2 mW            | 3,5 h              |
| 30 min  | 15 s    | 1,9 J         | 94 J         | 1,1 mW            | 6,9 h              |
| 60 min  | 15 s    | 1,9 J         | 47 J         | 0,5 mW            | 13,6 h             |


#### Recharge solaire requise

- Puissance moyenne à récolter estimée : 0,5 à 6,2 mW selon le scénario.
- Panneau de référence : 44 mW crête (Vmp = 2 V, 22 mA, Voc &lt; 3 V). Avec 5 h équivalentes de soleil, un facteur de déclassement de 0,5 et un rendement de charge de 0,8, l'énergie récupérée est d'environ **317 J/jour**.
- Ce panneau couvre tous les scénarios sauf « 15 min à 45 s de chauffe » (534 J/jour). Les scénarios 30 min/45 s (268 J) et 15 min/15 s (186 J) passent avec une marge d'environ 15 à 40 %.
- À vérifier en conditions réelles : ensoleillement, orientation, ombrage, rendement de conversion et durée de chauffe.
- Pour viser plus de 6 h d'autonomie théorique : cadence de 30 min avec 15 s de chauffe (≈ 6,9 h) ou de 60 min avec 15 s de chauffe (≈ 13,6 h). À 60 min avec 45 s de chauffe, l'autonomie estimée est d'environ 4,8 h. La chauffe réduite doit d'abord être validée sur banc pour vérifier la répétabilité de la mesure.

### Hypothèses de calcul

RH = 74 Ω (plage 66–82 Ω), chauffage alimenté depuis VOUT = 3,312 V via R2 = 27 Ω (sans LDO), chute du 2N7002 négligée (&lt; 0,2 V à 33 mA, à confirmer), rendement buck = 0,9, VSTOR moyen = 3,0 V, sommeil total = 4,2 µA hors pont de mesure (RAK3172 1,69 µA + bq25570 0,49 µA + fuite LIC 1 µA + front-end), TX = 87 mA à 20 dBm, payload LoRaWAN PHY = 25 octets, CR 4/5, préambule 8, BW = 125 kHz. Ces hypothèses et le budget doivent être confrontés aux mesures du prototype ; les mesures de courant et de tension sont décrites ci-dessous.

## Tests et validation

Les validations prévues comprennent :

- test de démarrage du bq25570 et mesure des seuils VBAT\_OV, VBAT\_OK\_HYST et VBAT\_OK\_PROG ;
- mesure de la régulation VOUT sur la plage de tension de la LIC et vérification du comportement près du seuil bas ;
- mesure des tensions et du courant de charge/décharge du stockage ;
- mesure de RH réelle du heater, puis vérification de VH, IH et PH dans la fenêtre 71–88 mW avec R2 = 27 Ω ;
- vérification de l'état OFF du 2N7002 (courant de fuite du heater) et de la chute V\_DS à l'état ON ;
- validation de la commande GPIO : heater éteint au reset et pendant le cold-start ;
- comparaison des durées de chauffe (15 s et 45 s) et validation de la répétabilité de mesure (T90 non spécifié pour le MiCS-5524) ;
- mesure du courant du pont de mesure (R0 réelle) et mise à jour du bilan ;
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


| Critère                                                  | Pondération |
| -------------------------------------------------------- | -----------: |
| Technique : complexité du système                        | 30 %        |
| Applicabilité : maturité et utilité du démonstrateur     | 25 %        |
| Présentation : qualité, clarté et réponses aux questions | 25 %        |
| Consommation : optimisation énergétique                  | 20 %        |


---

## Planning


| Période        | Travaux                                                                   |
| -------------- | ------------------------------------------------------------------------- |
| Phase actuelle | Analyse du sujet, composants et architecture ; capteur retenu : MiCS-5524 |
| À venir        | Sélection finale du cas d'application                                     |
| À venir        | Modélisation et conception de l'antenne                                   |
| À venir        | Développement du firmware                                                 |
| À venir        | Conception PCB sous KiCad                                                 |
| Décembre 2026  | Finalisation de la carte électronique                                     |
| Janvier 2027   | Fabrication de la carte                                                   |
| À venir        | Assemblage avec pochoir et four à fusion                                  |
| À venir        | Tests électriques, LoRaWAN et autonomie                                   |
| À venir        | Déploiement sur une à deux semaines                                       |


---

## Ressources

- [Sujet du projet](Projet%20SMART%20CAMPUS_27.pdf)
- [Datasheet RAK3172](Data_sheet/RAK3172.pdf)
- [Datasheet bq25570](Data_sheet/bq25570.pdf)
- [Datasheet MiCS-5524 (SGX Sensortech)](Data_sheet/mics-5524.pdf)
- [Site SGX Sensortech](https://www.sgxsensortech.com/)
- [Documentation RAK3172](https://docs.rakwireless.com/product-categories/wisduo/rak3172-module/overview/)
- [Documentation Texas Instruments bq25570](https://www.ti.com/product/BQ25570)
- [Exemple de plateforme EDU RAK 2026](https://github.com/DorianDIANA/EDU_RAK_2026)

---

## Démonstration

Des images, vidéos, résultats de portée, graphiques de consommation et données du réseau seront ajoutés après les premiers essais.

## Licence

Licence à définir avant la diffusion publique du projet.