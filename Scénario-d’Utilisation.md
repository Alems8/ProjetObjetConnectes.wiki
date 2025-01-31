## Introduction

Cette section détaille le fonctionnement de notre maquette *Maison Connectée*. Nous avons divisé cette analyse en trois parties principales :
1. **La conception et la fabrication de la maquette**, expliquant le processus de création du modèle physique de la maison.
2. **La configuration Arduino**, où nous expliquons comment les capteurs, les actuateurs, et la communication Bluetooth ont été intégrés et câblés.
3. **L'application mobile**, développée pour interagir avec le système à distance.

Chaque partie est accompagnée de descriptions des sous-systèmes et d’une démonstration vidéo pour illustrer les fonctionnalités.

---

## Création du Modèle de la Maison

Pour réaliser la maquette de la maison, nous avons utilisé **Inkscape** afin de concevoir chaque pièce qui compose la structure finale. Une fois les designs finalisés, nous avons découpé les différentes pièces à l’aide d’un **laser cutter**.

### **Matériaux et Assemblage**
- **Matériau utilisé:** Bois d’une épaisseur de 3 mm.
- **Découpe:** Réalisée avec un laser cutter pour assurer une précision optimale.
- **Assemblage:** Toutes les pièces ont été fixées ensemble à l’aide de colle pour garantir une structure solide.

Les fichiers **Inkscape** permettant de reproduire cette maquette sont fournis dans ce dépôt et peuvent être utilisés directement pour recréer la structure.



### Configuration Arduino

Pour gérer les différents capteurs et dispositifs, plusieurs bibliothèques ont été utilisées. Chaque bibliothèque joue un rôle clé dans l'intégration des fonctionnalités de la maquette.

#### Bibliothèques utilisées :
1. **<Wire.h>**  
   - Fournit une interface pour la communication I2C entre l’Arduino et le capteur MCP9808 (température).

2. **"Seeed_MCP9808.h"**  
   - Bibliothèque dédiée au capteur de température MCP9808. Elle permet de lire les données de température avec précision.

3. **<SoftwareSerial.h>**  
   - Utilisée pour configurer une communication série avec le module Bluetooth HC05.

4. **<Servo.h>**  
   - Permet de contrôler le servo-moteur utilisé pour le verrouillage/déverrouillage de la porte.

5. **"nfc_utils.h", "rfal_nfc.h", "rfal_rfst25r3911.h", "ndef_class.h"**  
   - Ensemble de bibliothèques nécessaires pour la gestion des fonctionnalités NFC avec le lecteur X-NUCLEO-NFC05A1. Ces bibliothèques facilitent la lecture des tags NFC et l’envoi de commandes pour interagir avec le système.

#### NFC + Servo Subsystem

**Fonctionnalité :**  
Ce sous-système vérifie l’accès et contrôle le mécanisme de verrouillage/déverrouillage de la porte.

**Comportement :**  
- Lorsque le tag NFC correct est placé devant le lecteur, celui-ci :  
  1. Reconnaît l’identifiant du tag.
  2. Envoie une commande au servo-moteur pour déverrouiller la porte.
- La porte reste déverrouillée pendant **10 secondes**, après quoi elle se verrouille automatiquement.

**Fonctionnement :**  
- La carte Nucleo F411-RE scanne périodiquement la zone de détection pour la présence d’un tag NFC.
- Si un tag est détecté :  
  1. Son identifiant est lu.  
  2. Il est comparé à un identifiant préenregistré dans le système.  
  3. Si l’identifiant correspond, une commande est envoyée au servo-moteur pour déverrouiller la porte.

**Schéma :**  
<img src="https://github.com/user-attachments/assets/8e0e2903-b522-491c-9f8e-952e3ae353ef" alt="NFC + Servo Subsystem" width="300"/>  
*Figure 1 : Sub-système NFC et servo-moteur.*


#### Capteur de Gaz (MQ5)

**Fonctionnalité :**  
Le capteur MQ5 surveille l’environnement pour détecter la présence de gaz inflammables.

**Comportement :**  
- Si une concentration de gaz dépasse le seuil défini :  
  1. Une LED rouge s’allume pour avertir visuellement l’utilisateur.  
  2. Un buzzer émet un son d’alerte pour renforcer le signal.  
  3. Les données sont également envoyées via Bluetooth à l’application mobile, permettant une consultation à distance.

**Fonctionnement :**  
- L’Arduino Uno effectue une lecture continue des données provenant du capteur MQ5.  
- Lorsque le seuil prédéfini est dépassé :  
  1. La LED rouge est activée.  
  2. Une commande est envoyée pour activer le buzzer.  
  3. Les valeurs sont transmises à l’application mobile pour notifier l’utilisateur.

**Schéma :**  
<img src="https://github.com/user-attachments/assets/1947e827-77a8-4bcc-bfe5-e591ea0d4355" alt="Schéma MQ5" width="450" />
<br>
*Figure 2 : Sub-système de détection de gaz avec le capteur MQ5.*

#### Capteur de Température (MCP9808)

**Fonctionnalité :**  
Le capteur MCP9808 surveille la température ambiante et agit comme un déclencheur pour un radiateur dans un scénario réel.

**Comportement :**  
- Si la température mesurée est inférieure à une valeur seuil définie par l’utilisateur :  
  1. Le système simule l’activation d’un radiateur en allumant une LED verte.  
  2. Les données de température sont également envoyées via Bluetooth à l’application mobile pour consultation.

**Fonctionnement :**  
- L’Arduino Uno effectue une lecture périodique des données provenant du capteur MCP9808.  
- Lorsque la température mesurée est inférieure à la valeur seuil définie :  
  1. Une commande est envoyée pour activer la LED verte.  
  2. Cette LED verte représente un radiateur dans la maquette.  
- Les données de température actuelles sont transmises à l’application mobile.

**Schéma :**  
<img src="https://github.com/user-attachments/assets/aba5ee0b-c193-4fcb-9154-f7b093ef4f64" alt="Schéma MCP9808" width="300" />
<img src="https://github.com/user-attachments/assets/7cf5951f-2d5c-4f47-8710-3110fed52ccd" alt="Led vert allumé" width="300" />
<br>
*Figure 3: Sub-système de surveillance de la température avec le capteur MCP9808.*

#### Normal LEDs

**Fonctionnalité :**  
Les LEDs normales sont utilisées pour éclairer la maquette de la maison et peuvent être activées ou désactivées via l’application mobile.

**Comportement :**  
- Lorsque l’Arduino Uno reçoit une commande via Bluetooth :  
  1. La commande contient le nom de la LED (RGB ou une LED spécifique).  
  2. Elle indique l’état demandé (`ON` ou `OFF`).  
  3. L’Arduino transmet l’action à la LED correspondante.

**Fonctionnement :**  
- L’application mobile envoie des commandes spécifiques, comme `LED_Cuisine 1` ou `LED_Cuisine 2`, pour contrôler l’état des LEDs.  
- L’Arduino interprète ces commandes et active ou désactive la LED demandée.
- L'application permet de changer les couleurs des leds RGB à volonté et de façon simplifiée`.

**Schéma :**  
<img src="https://github.com/user-attachments/assets/3cf47f3f-9487-4ceb-ae22-b28ae6b9d86d" alt="LED RGB off" width="300"/>   
<img src="https://github.com/user-attachments/assets/00147d4b-3a8d-422f-8c21-8625daf8b4c0" alt="LED RGB off" width="300"/>
<img src="https://github.com/user-attachments/assets/50e4a30a-7a60-448f-921d-9a81f7dfd8c5" alt="LED RGB off" width="300"/>
<br>
*Figure 4: Sub-système d'éclairage normal avec LEDs.*

### Configuration App Mobile

L'application a été conçue à l'aide de **MIT APPINVENTOR2** qui permet de créer des applications mobiles par assemblage de blocs. Ces blocs une fois assemblés sont traduits en java pour pouvoir être exécutés. 

Notre application se constitue essentiellement d'une:
- page de connexion utilisateur
- page dédiée à l'éclairage
- page dédiée à la température, l'humidité et la qualité de l'air (pour le capteur de gaz).

Pour pouvoir communiquer avec notre module Arduino, notre application devra obligatoirement établir une connexion à partir du module bluetooth HC05 pour maintenir la communication. 
Une fois connectée, le fonctionnement dépendra de l'action que vous aimeriez poser.

#### Connexion Bluetooth

**Fonctionnalité**
La connexion bluetooth permet d'établir la communication entre l'application mobile et le module Arduino afin d'effectuer des commandes à distances.

**Comportement**
- Se placer sur une des pages de l'application
- Accédez à la liste des appareils connectés et sélectionnez "HC-05"
- La page de choix se fermera et l'état passera à "connecté"
- Sur le module, la lumière va se stabiliser

**Fonctionnement**
- Les échanges de données entre l'application et les modules se fera via cette connexion.
- La connexion se fait en utilisant l'état de connexion bluetooth du téléphone, veuillez à ce qu'aucune application ne soit déjà connectée à votre module HC-05.
- Sur un des pages, sélectionnez parmi la liste des appareils disponibles "HC-05".
- Vérifiez que le message "Déconnecté" du départ se change en "Connecté" pour la confirmation de connexion.
- Il est possible de le faire sur n'importe quelle page.

#### Etat des LEDS/ Commande vocale

**Fonctionnalité**
Nous avons des Leds simples pour éclairer la maison et des leds RGB qui changent de couleur selon le bon vouloir de l'utilisateur.

**Comportement**
- Si l'utilisateur clique sur le bouton switch "ON/OFF" de la led :
> 1. L’application mobile envoie des commandes spécifiques, comme `LED_Cuisine 1` ou `LED_Cuisine 2` à l'arduino
> 2. L'état correspondant est associé à cette commande
> 3. Arduino la transmet à la led qui va s'exécuter

- Si l'utilisateur clique sur le bouton vocal :
> 1. L'utilisateur dira par exemple "Allume cuisine" ou "Eteindre cuisine" selon l'état qu'il souhaite observer.
> 2. Cette parole sera traduite sous forme de texte et associée à la commande correspondante à un clic de bouton.
Notons que dans l'exemple le nom de la LED "Cuisine" est bien spécifiée pour éviter les ambiguités en cas de multiples LEDs. Il est aussi possible d'allumer et d'éteindre l'ensemble via les demandes "Allume tout" et "Eteindre tout"
> 3. Après avoir été associé au cas de _Clique sur le bouton_ switch de la LED correspondante, les étapes suivantes sont semblables au premier cas.

<img src="https://github.com/user-attachments/assets/dc6a4e59-00b3-4fd4-8444-a063ee8bc048" width="300"></img>

Il serait bon de noter que la couleur du bouton switch de la led correspondante est directement associée à l'état actuel de la led (vert -> ON)

- Si l'utilisateur aimerait changer de couleur:
> 1. Se positionner sur l'image pour le choix de couleurs
> 2. bouger le cercle présent au centre de l'image jusqu'à la couleur souhaitée (Voir le carré juste à droite)
> 3. valider le choix de couleur et observer les Leds s'allumer.

<img src="https://github.com/user-attachments/assets/abf04a1b-d208-4ded-b6dd-b230447f2e8e" width="300"></src>

**Fonctionnement**
- Les données reçues par l'application sont traduites et transmises au module bluetooth
- Les modules concernés exécutent les commandes correspondantes.

#### Affichage des données

**Fonctionnalité**
Permettre à l'utilisateur de connaitre les différents paramètres de sa maison en temps réel.

**Comportement**
- Les données reçues via le HC-05 sont affichées sur la page
- L'utilisateur peut modifier le seuil de température à respecter via la barre de jaugeage présente afin de déclencher ou pas le radiateur ici simulé par une led verte

**Fonctionnement**
- L’Arduino Uno effectue une lecture périodique des données provenant des capteurs MCP9808 et MQ5 pour la température et la teneur en gaz de l'air.
- L’Application reçoit ces informations via le bluetooth et les affiche.
- L'application permet aussi d'établir le seuil de température à atteindre en modifiant le positionnement de la barre
- Cette donnée sera traduite et retransmise à l'Arduino pour traitement.

<img src="https://github.com/user-attachments/assets/b200c62a-518c-4d50-8e8b-6cf49c24ec14" width="300"></img>

#### Création de la palette de couleurs pour les leds RGB

- Prendre une image avec le maximum de couleurs possibles
- Au centre généralement blanc de cette image, placer le curseur qui peut juste être une balle mobile et qui devra être mobile uniquement sur cette image
- A chaque mouvement de la balle, récupérer son positionnement et sa couleur de fond.
- La couleur de fond sera affichée juste à côté pour permettre à l'utilisateur de mieux visualiser son choix.
- Les coordonnées recueillies quant à elles, seront séparées par nos soins à l'aide d'une virgule et traitées en arrière plan.
- Lorsque l'utilisateur valide son choix, les coordonnées sont traduites sous la forme "255,255,255" et sont envoyées aux leds concernées via le module Bluetooth.
- La led reçoit la commande et s'illumine de la couleur choisie.

## Vidéo Démonstration

La vidéo ci-dessous montre toutes les fonctionnalités principales en action :  
- Détection de gaz et alerte visuelle.
- Lecture de la température et activation des LEDs en fonction du seuil.
- Contrôle NFC pour verrouiller/déverrouiller la porte.
- Interaction via l’application mobile.

Vidéo Démonstrative: https://youtu.be/he0EV3SXBvs


---

### Résumé des Fonctionnalités Démontrées
1. Surveillance des capteurs (gaz et température) avec alertes visuelles.
2. Contrôle à distance des LEDs via l’application mobile.
3. Utilisation du NFC pour le contrôle d’accès.