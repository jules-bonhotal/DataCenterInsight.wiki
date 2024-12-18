# Wiki : Data-Server Viz

### Séance du 18/12/2024

- Préprocessing des données :  AUMASSON Yanis et HANAMPATRA Gernido
	- Correction des valeurs nulles du semestres du semestre 2 (S2)
	- Agrégation du S1 et S2 par minutes, heures, jours, semaines. (cf : preprocessing_S1.ipynb et preprocessing_S2.ipynb)
	- Reformatage et stockage dans des JSON.

- Maquettage : KOCHKAR Baya et BONHOTAL Jules
	- Création d'une maquette sur la visualisation "calendrier" puis sélection d'un intervalle spécifique

#### Todo : 
- Agréger (heures, "energia" : moyenne si instantané / cumulé si cumulatif)
- Trouver un moyen d'agréger les autres (KWh, W)
- Graph unités d'energie (maquette)
- Ecrire README.md de présentation du projets (fonctionnement, utilisation, ...)
- Réfléchier au calcul du prix et rajouter la colonne
