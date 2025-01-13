# Wiki : Data‐Server Viz

# Planning (Avancement)

## Séance du 18/12/2024 (Rédaction : AUMASSON Yanis)

### Done

- Préprocessing des données :  AUMASSON Yanis et HANAMPATRA Gernido
	- Correction des valeurs nulles du semestres du semestre 2 (S2)
	- Agrégation du S1 et S2 par minutes, heures, jours, semaines. (cf : preprocessing_S1.ipynb et preprocessing_S2.ipynb)
	- Reformatage et stockage dans des JSON.

- Maquettage : KOCHKAR Baya et BONHOTAL Jules
	- Création d'une maquette sur la visualisation "calendrier" puis sélection d'un intervalle spécifique

### Todo

- Agréger (heures, "energia" : moyenne si instantané / cumulé si cumulatif)
- Trouver un moyen d'agréger les autres (KWh, W)
- Graph unités d'energie (maquette)
- Ecrire README.md de présentation du projets (fonctionnement, utilisation, ...)
- Réfléchier au calcul du prix et rajouter la colonne

## Séance du 07/01/2025 (Rédaction : HANAMPATRA Gernido)

### Done

- Prétraitement des données : HANAMPATRA Gernido
	- Correction du calcul pour l'agrégation des kWh pour chaque échelle.
	- Ajout du prix associé à la consommation en USD/kWh pour chaque échelle.

- Déploiement du site sur GitHub Pages : AUMASSON Yanis

- Line charts : AUMASSON Yanis
	- Pour les mesures suivantes : Voltage, Current, Power, Frequency, Active Energy, Temperature, Power Factor

- Ecriture d'une fonction pour filtrer les données en fonction d'une plage de dates (pour les minutes, heures, jours) : KOCHKAR Baya

- Interface et logique JS du sélecteur de mesures (Voltage, Current, Power, Frequency, Active Energy, Temperature, Power Factor, Consommation %) : BONHOTAL Jules

- Interface pour la sélection d'une timeframe : BONHOTAL Jules
	- Interface sous forme de Calendar Map
	- Interface sous forme de timeline pour une sélection plus précise
	- Interface sous forme d'horloge pour une sélection par tranche d'heures/minutes etc.

### Todo

- Filtrer les données par semaine (numéro entre 1 et 52)
- Finaliser les interfaces de sélection de timeframes (corriger bugs)
- Finaliser les line charts (tester sur les nouvelles données, rajouter un tooltip pour avoir les valeurs exactes, améliorations diverses)
- Faire les visualisations suivantes : 
	- Pie chart, Graphique de couche et Graphique de rank pour le % des consos (CPU, RAM, GPU)
	- Graphe de corrélation
	- Visualiser la consommation en kWh par une couleur sur la Calendar Map.
- Merger les visualisations de chacun pour avoir un site fonctionnel

## Séance du 12/01/2025 (Rédaction : HANAMPATRA Gernido)

### Done 

- Line charts tooltip + s'adaptent au timeframe sélectionné : AUMASSON Yanis
- Refactoring du code et modification du css (week, clock and timeframe selection) : BONHOTAL Jules
- Graphique en couche et pie chart qui s'adapte au timeframe : KOCHKAR Baya
- Correction de bugs : HANAMPATRA Gernido 

<img width="1453" alt="Sélection de métriques" src="https://github.com/user-attachments/assets/3929528a-33de-483a-b9b9-967a18f35739" />
<img width="1453" alt="Sélection du timeframe" src="https://github.com/user-attachments/assets/da6b17e7-4dcc-46d1-b403-dbcef9723940" />
<img width="982" alt="Linecharts des différentes mesures" src="https://github.com/user-attachments/assets/7f89b599-6232-48ce-a8a4-84142fcbed19" />
<img width="405" alt="Pourcentage de consommation kWh CPU, RAM, GPU" src="https://github.com/user-attachments/assets/474288f6-f9fa-40ff-baed-c5cec6b6de53" />
<img width="569" alt="Pie chart de conommation CPU, RAM, GPU" src="https://github.com/user-attachments/assets/02079029-ca34-451e-a844-75f9e2aad569" />

On a décidé d'enlever les métriques Power (W) et Power Factor (FP).

### Todo

- Récupérer le bon fichier .json en fonction de l'ordre de grandeur du timeframe (minutes, heures, jours, semaines)
- Adapter les axes des graphes au timeframe sélectionné
- Rajouter les unités sur les graphes
- Visualiser la consommation en kWh par une couleur sur la Calendar Map.
- Modifier le css
- Adapter le graphique en couche en fonction du timeframe.

# Documentation

## Données

### Description

[Données énergétiques d'un data serveur](https://ieee-dataport.org/open-access/data-server-energy-consumption-dataset)

Les données proviennent d'un data serveur situé en Equateur. Les dimensions suivantes ont été mesurées chaque seconde à partir de la 18 semaines de 2021 : 
 
- Voltage (V)
- Currennt (A)
- Power (PA) - Watts (W)
- Frecuency - Hertz (Hz)
- Active Energy - kilowatts per hour (KWh)
- Power factor - Adimentional
- ESP32 temperature - Centigrade Degrees (°C)
- CPU consumption - Percentage (%)
- CPU power consumption - Percentage (%)
- CPU temperature - Centigrade Degrees (°C)
- GPU consumption - Percentage (%)
- GPU power consumption - Percentage (%)
- GPU temperature - Centigrade Degrees (°C)
- RAM memory consumption - Percentage (%)
- RAM memory power consumption - Percentage (%)

Pour calculer le prix associé à la consommation électrique en Equateur pour l'année 2021, nous avons utilisé cette [source de données](https://worldpopulationreview.com/country-rankings/cost-of-electricity-by-country).

### Prétraitement des données

Les données faisant plus de 1.5GB, il est nécessaire de les prétraiter.

Nous avons donc agréger chacune des mesures par minute, heure, jour, et semaine en les moyennant.

Pour la consommation électrique (Active Energy), on multiplie la valeur par l'unité de temps convertie en heure.

Désormais, la mesure "fecha_servidor" vaut soit un timestamp pour les minutes, heures et jours. Soit un numéro de semaine pour les semaines.

Nous avons rajouté une mesure "cost" qui donne le coût estimé en USD à chaque échelle de temps (minute, heure, jour, semaine) à partir de ces [valeurs](https://worldpopulationreview.com/country-rankings/cost-of-electricity-by-country).