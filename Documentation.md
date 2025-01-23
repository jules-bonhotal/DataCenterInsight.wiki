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