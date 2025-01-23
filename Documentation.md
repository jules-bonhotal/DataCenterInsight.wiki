# Projet

L'objectif de ce projet est d'offrir une visualisation interactive sur un sujet avec un enjeu environnemental majeur, et qui nous concerne indirectement : la consommation électrique d'un data center. Nous souhaitions pouvoir observer facilement l'évolution de plusieurs métriques énergétiques au cours du temps, et notamment constater l'impact du CPU, de la RAM, et du GPU sur la consommation en générale - ce dernier étant de plus en plus utilisé dans l'entraînement et l'inférence de modèles génératifs.

Ce projet s'inscrit également dans le cadre du cours de [Data Visualization](https://lyondataviz.github.io/teaching/lyon1-m2/2024/), enseigné par [M. Tabard Aurélien](https://tabard.fr/). [Lien de la formation Master II Data Science.](https://offre-de-formations.univ-lyon1.fr/parcours-1404/m2-data-science.html)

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

## Outils utilisés

- ChatGPT et Claude pour le code.