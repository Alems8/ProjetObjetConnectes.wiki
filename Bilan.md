# Bilan

### Points Positifs :
- **Apprentissages Techniques :**  
  - Nous avons appris à établir une communication entre différents dispositifs via Bluetooth.  
  - Nous avons acquis des compétences dans la gestion de multiples capteurs et actuateurs.  
  - Nous avons intégré ces éléments dans un environnement restreint, simulant une maison réelle.

- **Objectifs Atteints :**  
  - Le modèle fonctionnel de maison connectée a été réalisé avec succès, intégrant divers capteurs pour des cas d’utilisation concrets.  
  - Nous avons démontré que ces capteurs, lorsqu’ils sont utilisés correctement, peuvent améliorer significativement le quotidien :  
    - Le **capteur de température** peut aider à réduire les émissions en optimisant le fonctionnement du chauffage, maintenant la température constante de manière efficace.  
    - Le **capteur de gaz** pourrait potentiellement sauver des vies en détectant la présence de gaz à un stade précoce, essentiel dans des environnements fermés comme une cuisine.  

- **Accessibilité Améliorée :**  
  - L’intégration des commandes vocales dans l’application mobile élargit l'accessibilité du système, permettant à un plus grand nombre d'utilisateurs d’interagir facilement avec la maison connectée.

---

### Points Négatifs :
- **Problèmes Techniques :**  
  - **Lecteur NFC :**  
    - Le lecteur NFC original n’était pas compatible, nécessitant un remplacement.  
    - L’intégration de la carte STM32 Nucleo dans l’Arduino IDE a ajouté une complexité supplémentaire.  
  - **Module Bluetooth :**  
    - La connexion Bluetooth était instable, provoquant des déconnexions fréquentes qui nécessitaient de débrancher et rebrancher le module.

- **Limitations Matérielles :**  
  - **Problèmes d’Alimentation :**  
    - Le système ne disposait pas d’une puissance suffisante pour inclure tous les capteurs et actuateurs prévus.  
    - Par conséquent, le capteur à ultrasons, destiné à détecter une approche devant la porte et allumer une lumière, a dû être retiré.  

- **Limitations Fonctionnelles :**  
  - L’application mobile ne reçoit pas de données en retour pour afficher des informations telles que les relevés des capteurs.  
