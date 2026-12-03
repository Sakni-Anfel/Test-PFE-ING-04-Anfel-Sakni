# Test-PFE-ING-04-Anfel-Sakni
# Conception d'une montre d'alerte connectée

## 1. Présentation du système

La solution proposée est une montre connectée destinée à détecter les chutes et à transmettre automatiquement des alertes à une plateforme de supervision.

Elle repose sur un ESP32, un accéléromètre basse consommation, un modèle d'IA embarqué, un module GPS et une connectivité LTE Cat-1bis.

### 1.1 Composants matériels

| Composant | Justifications | Bénéfices |
| --- | --- | --- |
| **MCU : ESP32** | 520 Ko SRAM, 2 cœurs, FreeRTOS, flash pour modèle et file d'alertes, Deep Sleep ~10 µA | IA embarquée sans bloquer l'envoi, zéro perte, OTA, bonne autonomie |
| **Accéléromètre 3 axes basse consommation (ex. LIS2DW12)** | Quelques µA, détection de chute libre en matériel, interruption vers l'ESP32, FIFO | Le MCU dort jusqu'à l'événement, fenêtre de mesure pour l'IA |
| **GPS** | Activé seulement pendant l'alerte, repli sur la dernière position | Faible consommation, alerte jamais bloquée |
| **Modem LTE Cat-1bis (ex. A7670E, B20)** | Réseau 4G existant, éteint hors événement | Couverture sûre, envoi rapide |
| **Buzzer + vibreur** | Actifs pendant l'annulation et si l'alerte n'est pas livrée | Retour au patient, attire l'aide |

### 1.2 Connectivité et communications

**LTE Cat-1bis (bande B20 – 800 MHz)**

Il fonctionne sur le réseau 4G existant des opérateurs tunisiens avec une SIM standard, donc la couverture est la plus sûre. Il offre une faible latence (SOS) et gère la mobilité (même modem pour le boîtier d'ambulance).

Compromis : consommation plus élevée, compensée par un modem éteint hors alerte.

Évolution : LTE-M s'il y a une couverture, seul le module change.

**MQTT**

MQTT est utilisé comme protocole de communication entre la montre et la plateforme de supervision. Il permet de transmettre les alertes et les informations de suivi selon un modèle Publish/Subscribe, avec une faible surcharge adaptée aux systèmes IoT.

LTE assure la connexion au réseau mobile, tandis que MQTT assure l'échange des messages avec la plateforme.

## 2. Fonctionnement du système

### 2.1 Fonctionnement normal

La montre fonctionne en mode basse consommation (*Deep Sleep*). L'accéléromètre surveille en permanence les mouvements et réveille l'ESP32 en cas de mouvement suspect ou de chute. Le modèle d'IA embarqué analyse les données pour confirmer la chute.

En cas de confirmation ou d'appui sur le bouton SOS, la montre déclenche une vibration et lance un compte à rebours de 10 secondes permettant l'annulation. Sans annulation, elle récupère la position GPS, enregistre l'alerte dans la mémoire Flash et l'envoie à la plateforme via MQTT. Une confirmation de réception (ACK) permet de supprimer l'alerte de la file d'attente.

### 2.2 Fonctionnement en cas de défaut

En cas d'absence de réseau, les alertes sont conservées en mémoire Flash et les tentatives d'envoi sont répétées toutes les 10 à 15 secondes. Après trois échecs, un SMS est utilisé comme solution de secours.

Si le GPS ne parvient pas à obtenir une position, la dernière position connue est utilisée. En cas de batterie faible, les fonctions non essentielles sont suspendues pour préserver l'autonomie. Enfin, un watchdog matériel permet de redémarrer automatiquement le MCU en cas de blocage, tout en conservant les alertes en attente.

### 2.3 Tableau détaillé des cas de fonctionnement

| Cas | Comportement de la montre |
|---|---|
| **Normal** | Le MCU reste en Deep Sleep ; l'accéléromètre surveille seul un seuil matériel et le réveille par interruption (comme le bouton SOS et un timer de heartbeat). |
| **Alerte (bouton ou chute)** | Vibration et fenêtre d'annulation de 10 s. Si non annulée : lecture GPS, paquet stocké en Flash, envoi MQTT, attente de l'ACK, suppression de la file après l'ACK. Vibration de confirmation « envoyé ». |
| **Pas de réseau (sans alerte)** | Le heartbeat est mis en file. Le modem réessaie avec un délai croissant. Au retour du réseau, envoi dans l'ordre. La plateforme voit l'absence de heartbeat et prévient le gestionnaire. |
| **Alerte sans réseau** | L'alerte est écrite en Flash avant tout envoi (rien n'est perdu). Réessais courts et réguliers (toutes les 10 à 15 s, sans délai croissant, pour ne pas retarder un SOS). Après 3 échecs : repli par SMS vers le numéro de la plateforme, car le SMS passe souvent avec un signal trop faible pour les données. En parallèle : vibration plus buzzer sonore pour attirer l'aide de l'entourage. Si une SIM multi-opérateurs est disponible, le modem bascule sur un autre opérateur. Dès que le réseau revient : envoi MQTT immédiat, ACK, arrêt du buzzer. |
| **Batterie faible (palier 20 %)** | Un message « batterie faible » est envoyé une seule fois, et chaque message suivant porte le drapeau batterie faible. Le gestionnaire FreeRTOS suspend les tâches non essentielles (heartbeat espacé, mesures secondaires). La tâche d'alerte garde la plus haute priorité et passe avant tout autre envoi. |
| **Batterie critique (palier 5 %)** | Dernier message unique vers la plateforme (MQTT, ou SMS en repli) : « batterie critique », dernière position connue, horodatage. La plateforme prévient le gestionnaire et l'aidant, et choisit elle-même l'ambulance la plus proche si une alerte est en cours. Ensuite : sauvegarde de la file en Flash et arrêt propre. Une alerte active garde la priorité sur tout. |
| **Alerte avec batterie faible** | Les fonctions non essentielles sont coupées (heartbeat, mesures secondaires). Le GPS a un délai court, puis repli sur la dernière position connue. L'alerte est envoyée en premier. |
| **GPS sans fix** | Délai maximal, puis envoi avec la dernière position connue et un indicateur « position ancienne ». L'alerte n'est jamais bloquée. |
| **MCU bloqué** | Watchdog matériel : redémarrage automatique. La file en Flash est conservée et les alertes en attente sont renvoyées. |
| **Redémarrage / coupure brutale** | Au démarrage, lecture de la file : tout paquet sans ACK est renvoyé. Les ID uniques évitent les doublons côté plateforme. |

## 3. Estimation de l'autonomie

**Batterie Li-Po : 500 mAh (400 mAh utiles).**

Les valeurs ci-dessous sont des hypothèses de calcul.

### 3.1 Consommation mensuelle estimée

| Poste | Calcul | Consommation par mois |
|---|---:|---:|
| **Veille** (MCU 10 µA + accéléromètre 3 µA + modem éteint 20 µA + régulateur 3 µA) | 0,036 mA × 720 h | ≈ 26 mAh |
| **Heartbeat toutes les 6 h** (0,7 mAh chacun) | 120 × 0,7 mAh | ≈ 84 mAh |
| **Alertes** | 2 × 3 mAh | ≈ 6 mAh |
| **Total** | 26 + 84 + 6 | **≈ 116 mAh/mois** |

### 3.2 Calcul de la consommation d'un heartbeat

Un heartbeat correspond à la consommation suivante :

- Modem : 540 mA × 3 s
- Attente : 24 mA × 12 s
- ESP32 : 40 mA × 15 s

La consommation totale estimée est d'environ **0,7 mAh par heartbeat**.

Les courants sont issus des fiches techniques (ESP32, LIS2DW12, A7670E), tandis que les durées sont supposées.

### 3.3 Estimation de la durée d'autonomie

Avec 400 mAh utiles et une consommation estimée de 116 mAh par mois :

400 ÷ 116 ≈ **3,45 mois**, soit environ 3 mois.

Le heartbeat domine la consommation : avec un heartbeat toutes les heures, l'autonomie tombe à environ **3 semaines**.

L'intervalle est donc un compromis entre la détection rapide d'une montre hors ligne et l'autonomie de la batterie.
## 4. Boîtier intelligent embarqué dans l'ambulance

Chaque ambulance est équipée d'un boîtier de capteurs connecté à la plateforme de supervision AmbuLink. Ce boîtier permet de surveiller la position et certaines conditions de fonctionnement de l'ambulance ainsi que de ses équipements médicaux.

### 4.1 Données collectées

| Donnée | Fonction |
|---|---|
| **Position GPS** | Localisation et suivi des déplacements de l'ambulance |
| **Niveau de carburant** | Surveillance du carburant disponible |
| **Température de la cabine** | Surveillance des conditions thermiques à l'intérieur du véhicule |
| **Température des équipements** | Surveillance des conditions thermiques des équipements médicaux |

### 4.2 Communication et transmission des données

Le boîtier transmet les données collectées à la plateforme de supervision à travers une connectivité **4G ou LoRa**, avec **MQTT** pour l'échange des messages.

Un mécanisme de stockage temporaire (*offline buffering*) est prévu pour conserver les données lorsque la connexion réseau est indisponible. Dès le rétablissement de la connexion, les données en attente sont transmises à la plateforme afin de limiter les pertes d'informations.

### 4.3 Fréquence de mise à jour et consommation énergétique

L'objectif du projet est d'actualiser la position GPS de l'ambulance toutes les **10 secondes** afin de permettre son suivi régulier par la plateforme.

Cette fréquence implique toutefois des activations GPS et des transmissions régulières, ce qui peut augmenter la consommation énergétique du boîtier.

Une optimisation possible consiste à adapter la fréquence des mises à jour selon l'état du véhicule :
- **Ambulance en déplacement :** mise à jour régulière de la position.
- **Ambulance à l'arrêt :** réduction de la fréquence des mises à jour.

Cette adaptation constitue une piste d'optimisation à valider, sans modifier l'objectif initial de mise à jour toutes les 10 secondes.
<img width="1415" height="957" alt="image" src="https://github.com/user-attachments/assets/d0b08b57-f583-40dd-a798-75c7cb87320f" />


