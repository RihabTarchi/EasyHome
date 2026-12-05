# 🏠 EasyHome — Maison connectée répartie en Java

EasyHome simule une maison connectée : des capteurs envoient leurs mesures à un serveur central, qui commande automatiquement les appareils selon des règles. Un tableau de bord Swing permet de superviser et de piloter la maison à distance.

## ✨ Fonctionnalités
- Capteurs simulés : lumière, température, humidité, pluie (valeur forçable au clavier)
- Météo réelle de Sfax via l'API [Open-Meteo](https://open-meteo.com/)
- Règles automatiques « SI … ALORS … » : ajout, modification, suppression
- Mode automatique ou manuel
- Commande à distance : climatiseur, fenêtre, lampe, ventilateur
- Détection des capteurs hors ligne (aucune mesure depuis plus de 10 s)
- Journal et diffusion des événements en direct

## 🧩 Technologies réparties

| Technologie | Rôle | Pourquoi ce choix |
|---|---|---|
| **Socket UDP** | Capteurs → serveur | Messages courts et fréquents ; une perte est compensée par la mesure suivante |
| **RMI** | Tableau de bord ↔ serveur et appareils | Appel de méthodes distantes (`allumer()`, `ajouterRegle()`…) |
| **JMS (ActiveMQ)** | Serveur → abonnés | Publication des événements sur un Topic, sans connaître les abonnés |

Autres : Java 25, Swing, Maven, API HTTP externe.


## 📁 Organisation des packages

```
src/main/java/easyhome/
├── capteur/    CapteurSimule, CapteurMeteoReel
├── common/     Appareil, MaisonService (interfaces RMI), Mesure, Regle, Constantes
├── serveur/    ServeurCentral, RecepteurUDP, MoteurRegles, BrokerJms, PublieurEvenements...
└── dashboard/  DashboardMaison, AbonneEvenements
```

## 🚀 Lancement

Lancer les classes **dans cet ordre**. Les arguments se saisissent dans *Run → Edit Configurations → Program arguments*.

| Ordre | Classe | Arguments |
|---|---|---|
| 1 | `easyhome.serveur.ServeurCentral` | aucun |
| 2 | `easyhome.dashboard.DashboardMaison` | aucun |
| 3 | `easyhome.capteur.CapteurSimule` | `TEMPERATURE salon` |
| 3 | `easyhome.capteur.CapteurSimule` | `LUMIERE salon` |
| 3 | `easyhome.capteur.CapteurSimule` | `HUMIDITE cuisine` |
| 3 | `easyhome.capteur.CapteurSimule` | `PLUIE jardin` |
| 4 | `easyhome.capteur.CapteurMeteoReel` (Internet requis) | aucun |

Créer une configuration d'exécution par capteur. Pour forcer une valeur, taper un nombre dans la console du capteur puis Entrée.



## Ports

| Port | Usage | Transport |
|---|---|---|
| 5000 | Mesures des capteurs (sockets UDP programmés dans le projet) | UDP |
| 1099 | Registry RMI | TCP (utilisé par RMI, sans code de socket) |
| 61616 | Broker JMS (ActiveMQ) | TCP (utilisé par JMS, sans code de socket) |

##  Démonstration étape par étape

### Étape 1 — Démarrage du serveur et du tableau de bord
Le tableau de bord est connecté, les règles par défaut sont chargées, les appareils sont au repos.
![Connexion](captures/connexion.png)

![Connexion](captures/01-connexion.png)

### Étape 2 — Démarrage des capteurs
Les quatre capteurs apparaissent « en ligne » (réception UDP).

![Capteurs](captures/02-capteurs.png)

### Étape 3 — Déclenchement des règles automatiques
Température 36 °C, lumière 80 lux, humidité 85 %, pluie 60 % : le climatiseur, la lampe et le ventilateur s'allument, la fenêtre se ferme.

![Règles automatiques](captures/03-regles-auto.png)

### Étape 4 — Mode manuel
Le mode automatique est décoché ; le climatiseur est éteint et la fenêtre ouverte depuis le tableau de bord (RMI).

![Mode manuel](captures/04-mode-manuel.png)

### Étape 5 — Ajout d'une règle
Retour en mode automatique, puis ajout de `SI TEMPERATURE > 33 °C ALORS Ventilateur → ALLUMER`.

![Ajout d'une règle](captures/05-ajout-regle.png)

### Étape 6 — Journal
Historique des actions, récupéré par RMI.

![Journal](captures/06-journal.png)

### Étape 7 — Événements en direct (JMS)
Les mêmes événements, reçus par abonnement au Topic.

![JMS](captures/07-jms.png)

### Étape 8 — Capteur hors ligne
Le capteur de température est arrêté : après 10 secondes, il passe à « HORS LIGNE ».

![Hors ligne](captures/08-hors-ligne.png)

### Étape 9 — Météo extérieure (API Open-Meteo)
CapteurMeteoReel interroge l'API une fois par minute pour Sfax (latitude 34.74, longitude 10.76), puis renvoie la dernière mesure connue au serveur en UDP toutes les 2 s, avec le lieu exterieur. Le cadre « Météo extérieure » affiche la température, l'humidité, les nuages, le vent et les précipitations. Ces valeurs ne déclenchent pas les règles.

![Météo extérieure](captures/09-meteo.png)

## ⚠️ Limites et pistes d'amélioration
- *Événements en direct limités au poste local :* l'adresse du broker JMS étant fixée à tcp://localhost:61616, un tableau de bord lancé sur une autre machine ne reçoit pas les événements. Amélioration : rendre cette adresse configurable.
- *Absence de persistance :* les règles ajoutées ou modifiées et le journal sont conservés en mémoire, et donc perdus à l'arrêt du serveur. Amélioration : les enregistrer dans un fichier ou une base de données.
- *Météo à titre informatif :* les données extérieures sont affichées, mais ne déclenchent aucune règle. Amélioration : les intégrer au moteur de règles.
- *Sécurité non prise en charge :* les échanges ne sont ni authentifiés ni chiffrés. Amélioration : ajouter une authentification et le chiffrement SSL/TLS.

## 👥 Auteurs
- Rihab Tarchi — [@RihabTarchi](https://github.com/RihabTarchi)
- Emna Zayen  — [@EmnaZayen](https://github.com/emnazayen8-ops)
