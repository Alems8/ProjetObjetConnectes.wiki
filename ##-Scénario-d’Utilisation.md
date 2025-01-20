1. **Surveillance de l'environnement :**  
   - Le capteur de température et le capteur de gaz surveillent les variations et détectent les anomalies.  
   - Les LEDs s’allument pour signaler des alertes comme la présence de gaz.

2. **Interaction via Bluetooth :**  
   - L’utilisateur peut contrôler les dispositifs à distance via une application mobile connectée par Bluetooth.  

3. **Contrôle d’accès NFC :**  
   - L’utilisation d’un tag NFC permet de verrouiller ou déverrouiller la porte.  
   - Le servo-moteur agit selon les commandes reçues.  

### Implémentation Technique
- **Arduino IDE :**
  - Le projet comporte deux fichiers de code principaux :
    1. Un fichier pour l’Arduino Uno, responsable de la gestion des capteurs (température, gaz) et des LEDs.
    2. Un fichier pour la Nucleo F411-RE, utilisé pour le contrôle du NFC et du servo-moteur pour la porte.
  - Chaque fichier est documenté pour faciliter la compréhension et la maintenance.

- **MIT App Inventor :**
  - L’application mobile, développée avec MIT App Inventor, permet de :
    - Recevoir les données des capteurs via Bluetooth.
    - Envoyer des commandes pour interagir avec le système (par exemple, activer/désactiver des fonctionnalités).

**Vidéo de démonstration :** Une vidéo est incluse pour présenter toutes les fonctionnalités en action.