# Auteurs

- BONHOTAL Jules - jules.bonhotal@etu.univ-lyon1.fr
- KOCHKAR Sherine Baya - sherine-baya.kochkar@etu.univ-lyon1.fr
- AUMASSON Yanis - yanis.aumasson@etu.univ-lyon1.fr
- HANAMPATRA Gernido - gernido.hanampatra@etu.univ-lyon1.fr

# Planning (Cahier d'Avancement)

[Document de Cadrage](https://github.com/jules-bonhotal/Projet-DataViz/blob/main/Document_de_Cadrage_DataViz.pdf)

## Séance du 18/12/2024 (Rédaction : AUMASSON Yanis)

### Done

- Préprocessing des données :  AUMASSON Yanis et HANAMPATRA Gernido
	- Correction des valeurs nulles du semestres du semestre 2 (S2)
	- Agrégation du S1 et S2 par minutes, heures, jours, semaines. (cf : preprocessing_S1.ipynb et preprocessing_S2.ipynb)
	- Reformatage et stockage dans des JSON.

- Maquettage : KOCHKAR Baya et BONHOTAL Jules
	- Création d'une maquette sur la visualisation "calendrier" puis sélection d'un intervalle spécifique

Esquisse Canvas.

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

- Filtrage des données par plages de dates, heures, minutes et semaines : Kochkar Baya
- Mise en place de plusieurs fonctions permettant de filtrer les données en fonction de critères temporels. 
   Ces fonctionnalités incluent :

      - Plages horaires : Filtrage précis des données selon des heures spécifiques, 
      -  Plages minutées : Filtrage  des intervalles au niveau des minutes .
      - Filtrage hebdomadaire : Gestion des semaines avec la possibilité de sélectionner les données selon leur numéro de semaine dans l’année. 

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
- Implémentation des graphiques + s'adaptent au timeframe sélectionné : KOCHKAR Baya

        - Graphiques en secteurs (Pie Charts) pour visualiser les métriques  notamment le CPU, la RAM et le GPU.
        - Graphiques de couches .
        - La matrice de corrélation.
        - modification du css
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

## Séance du 13/01/2025 (Rédaction : HANAMPATRA Gernido)

### Done 

- Modification du CSS pour avoir toutes les visualisations sur une même page, et la sélection de timeframe sur une page à part (acessible en appuyant sur un bouton), dans l'idée de pouvoir voir toutes les visus en même temps sans scroller.
- Rajout des unités sur les graphes
- Ajout d'une matrice de corrélation
- Mise à jour du graphe de corrélation et du graphe en couche en fonction du timeframe

Nous avons décidé d'abandonner la sélection du bon fichier .json en fonction de la granularité de notre sélection temporelle, au même titre que la coloration de la Calendar Map en fonction du kWh qui sert actuellement de sélecteur temporel.

Nous pensons que ces ajouts modifieraient beaucoup trop la structure actuelle du code, or il ne nous reste qu'un jour pour finaliser le projet, après cela aucun ajout de fonctionnalités n'étant toléré.

![image](https://github.com/user-attachments/assets/51775673-38f7-4318-b56e-5b5baaaf749b)
![image](https://github.com/user-attachments/assets/e9aa1ca9-4b22-4341-a32a-718ded30a061)

## Séance du 14/01/2025 : Présentation orale du projet et retour

### Todo

- Modifier le CSS pour avoir la sélection temporelle et les graphes sur la même page, quitte à scroller un peu, car jongler entre la sélection et les graphes était rébarbatif.
- Retravailler sur les labels des axes pour qu'ils soient visibles lorsque l'on change de timeframe.
- Ajuster les couleurs de la matrice de corrélation pour qu'elles soient sur une plage MinMax globale.

## Séance du 20/01/2025

### Done

- Les tâches mentionnées ci-dessus

Pour la plage MinMax globale, nous avons décidé d'échelonner la plage de couleurs sur le minimum moyen et le maximum moyen de l'année 2021 en considérant chaque couple de variables.

![image](https://github.com/user-attachments/assets/f79d2e37-2d32-46ab-a87e-ac7f59ce714e)

## Séance du 23/01/2025 : Rendu Final

- Mise à jour du README et du Wiki
- Refactoring du code