# Rapport final
# Points chauds de température de surface dans les zones urbaines du canton de Genève

*Prénom Nom · Géoinformatique II · UNIL · décembre 2026*

## 1. Question

Où se situent, en été, les zones les plus chaudes dans les secteurs urbanisés du canton de Genève, et quelles caractéristiques du territoire (végétation, bâti, population, distance aux espaces verts et à l'eau, altitude) leur sont associées ? Le projet décrit des **associations** entre variables, pas des relations de cause à effet. *(Ajouter ici 1–2 phrases de contexte avec une référence sur les îlots de chaleur urbains.)*

## 2. Données et méthode

**Variable à expliquer.** Température de surface issue de trois scènes Landsat 8/9 Collection 2 Level-2 (24 juin, 11 août et 19 août 2023, passage vers 12 h 20 heure locale). Les pixels nuageux sont masqués, la température est convertie en °C, puis moyennée par cellule de 100 m, puis sur les trois dates.

**Variables explicatives.** NDVI (Landsat), fraction de canopée 2023, fraction de bâtiments hors sol (SITG), population par hectare (OFS, STATPOP 2023, en log), distance au plus proche espace vert de plus de 0,5 ha (SITG), distance à l'eau (lac, Rhône, Arve) et altitude moyenne (swisstopo, swissALTI3D).

**Unité d'analyse.** Cellules de 100 m alignées sur les hectares STATPOP. Au total 24 186 cellules sont conservées (au moins 50 % dans le canton, au plus 50 % d'eau, aucune valeur manquante). La modélisation porte sur les **8 808 cellules urbaines** (au moins 10 % de bâti ou au moins un habitant).

**Modèles.** Une régression linéaire (variables centrées-réduites, coefficients en °C par écart-type) et une forêt aléatoire (500 arbres, hyperparamètres choisis par validation croisée). Comme des cellules voisines se ressemblent, l'espace est découpé en blocs de 2,5 km : 36 blocs pour l'apprentissage (4 363 cellules), 10 pour calibrer les intervalles (1 698 cellules) et 16 pour le test (2 747 cellules). Les performances sont mesurées sur ces blocs de test, jamais vus à l'apprentissage. Les résidus sont examinés avec l'indice de Moran (8 plus proches voisins, 999 permutations). Chaque pas du traitement est automatisé et reproductible (`preprocessing.py`, notebook maître, graine fixe).

## 3. Résultats

### Où sont les zones les plus chaudes ?

La température moyenne des cellules urbaines est de 39,7 °C (écart-type 2,7 °C, de 28,4 à 53,6 °C). Les cellules les plus fraîches se trouvent le long du lac et des cours d'eau et dans les secteurs arborés ; les plus chaudes sont regroupées en amas.

![Température de surface moyenne, été 2023](figures/01_temperature_urbaine.png)

Nous appelons « point chaud » une cellule urbaine dans les 10 % les plus chauds, soit au-dessus de 42,8 °C (environ 880 cellules).

![Points chauds](figures/09_points_chauds.png)

Les points chauds forment des amas nets dans le nord-ouest de l'agglomération et autour de Carouge. Par commune (communes d'au moins 20 cellules urbaines), la part de cellules en point chaud est la plus élevée à Satigny (38 %, 118 cellules sur 311), Meyrin (35 %, 169 sur 483), Chancy (35 %, 18 sur 52, échantillon petit), Carouge (33 %, 69 sur 212) et Vernier (21 %). Le centre de Genève est moins touché (Genève-Plainpalais : 17 %). Ces amas correspondent probablement à des zones d'activités à grandes surfaces minérales, mais ce point n'a pas été testé ici : il faudrait croiser avec une couche d'affectation du sol.

### À quoi sont-ils associés ?

Dans la régression, les associations suivantes sont significatives, toutes les autres variables étant égales par ailleurs (coefficient en °C pour une augmentation d'un écart-type) :

| Variable | Coefficient (°C) | Intervalle à 95 % |
|---|---|---|
| NDVI | −1,84 | [−1,95 ; −1,73] |
| Canopée | −0,52 | [−0,61 ; −0,42] |
| Bâti | −0,53 | [−0,61 ; −0,46] |
| Population (log) | +0,02 | [−0,04 ; +0,08], non significatif |
| Distance au parc | −0,19 | [−0,26 ; −0,13] |
| Distance à l'eau | +0,49 | [+0,41 ; +0,57] |
| Altitude | +0,26 | [+0,18 ; +0,34] |

La végétation (NDVI) est de loin la variable la plus fortement associée à une température plus basse, puis la distance à l'eau (plus on est loin de l'eau, plus la température est élevée). La forêt aléatoire donne le même classement : NDVI, distance à l'eau et canopée sont les trois variables dont le mélange dégrade le plus les prédictions.

![Importance des variables](figures/04_importance_variables.png)

**Deux précautions de lecture.** (1) Le coefficient du bâti est négatif, alors que, pris seul, le bâti est positivement corrélé à la température : le signe s'inverse parce que le bâti et le NDVI sont fortement liés. Les coefficients mesurent l'apport de chaque variable « à autres variables égales » et ne doivent pas être lus comme des effets isolés. Il en va de même pour la distance au parc et l'altitude, dont le signe n'est pas intuitif. (2) La population n'apporte rien de plus une fois la végétation et le bâti connus.

### Qualité des prédictions

| Modèle | R² | RMSE (°C) | MAE (°C) |
|---|---|---|---|
| Référence (moyenne) | −0,02 | 2,61 | 1,93 |
| Régression linéaire | 0,53 | 1,77 | 1,29 |
| Forêt aléatoire | 0,60 | 1,63 | 1,23 |

*Performances sur les 2 747 cellules des 16 blocs de test.* La forêt aléatoire explique environ 60 % de la variation de température, contre 53 % pour la régression, et réduit l'erreur typique de 2,6 à 1,6 °C par rapport à la moyenne seule. Il n'y a pas de signe de surapprentissage (R² d'apprentissage de la régression : 0,52). Le résultat est stable d'une date à l'autre : en utilisant une seule scène à la fois, le R² de la forêt vaut 0,50 (24 juin), 0,57 (11 août) et 0,56 (19 août).

### Incertitudes

- **Forêt aléatoire :** l'intervalle de prédiction à 90 % est de ±2,5 °C (méthode conforme, calibrée sur des blocs distincts). Sur les blocs de test, 89,6 % des cellules tombent dans l'intervalle, ce qui correspond à l'objectif de 90 %.
- **Régression linéaire :** l'intervalle analytique est de ±3,1 °C et contient 93,8 % des cellules du test, ce qui est plus prudent que nécessaire.
- **Lecture :** une fourchette de 5 °C de large (pour une dispersion totale de 2,7 °C) place une cellule dans une plage, pas à un degré près. Les cartes de température prédite doivent être lues comme des tendances spatiales.

![Température prédite](figures/07_prediction_rf.png)

## 4. Limites

- **Autocorrélation spatiale des résidus.** L'indice de Moran des résidus est de 0,56 pour la régression et 0,62 pour la forêt sur les blocs de test (p = 0,001). Les erreurs se regroupent dans l'espace : une part de la structure spatiale n'est pas capturée (nature des surfaces et des toitures, activités, vent, etc.). Conséquences : les p-values et intervalles de confiance de la régression sont trop optimistes, car l'information indépendante est inférieure à 8 808 cellules ; les mesures de performance par blocs, elles, restent valables.
- **Évaluation sur peu de blocs.** Les 62 blocs de 2,5 km donnent 16 blocs de test : le R² de 0,60 dépend en partie de ce tirage et n'a pas été répété sur plusieurs découpages.
- **Température de surface, pas de l'air.** Mesure d'une seule heure de la journée (environ 12 h 20), sur trois jours d'une seule année ; elle ne dit rien de la chaleur nocturne ni du confort thermique.
- **Résolution.** Les pixels Landsat de 30 m sont moyennés sur des cellules de 100 m ; les pixels mixtes (toit, arbre, route) brouillent la mesure.
- **Choix de définition.** Seuil « urbain » (10 % de bâti ou un habitant), parcs de plus de 0,5 ha, seuil des points chauds au 90e centile : d'autres choix donneraient d'autres chiffres.
- **Associations, pas causalité.** Les variables explicatives sont liées entre elles (NDVI, canopée, bâti) et n'épuisent pas les facteurs possibles.

## 5. Conclusion

En été 2023, les points chauds des zones urbaines genevoises sont regroupés en amas dans le nord-ouest et autour de Carouge, alors que les abords du lac et des cours d'eau et les secteurs végétalisés sont plus frais. La végétation (NDVI, canopée) et la proximité de l'eau sont les caractéristiques les plus fortement associées à la température de surface ; la population, elle, n'apporte pas d'information supplémentaire. Un modèle de forêt aléatoire explique environ 60 % de la variation sur des secteurs inconnus, avec une incertitude de ±2,5 °C. Il reste une forte structure spatiale non expliquée, qui limite la précision cellule par cellule et invite à compléter l'analyse (type de surfaces, affectation du sol, plusieurs découpages de validation).

## Sources

*(Compléter avec les URL et dates de téléchargement du tableau de la section 2 du notebook.)*

- USGS, Landsat 8-9 OLI/TIRS Collection 2 Level-2 (scènes du 24.06, 11.08 et 19.08.2023, path/row 196/028).
- SITG, canton de Genève : limite du canton, lac Rhône Arve, équipements et espaces publics, bâtiments hors sol, canopée 2023.
- Office fédéral de la statistique, STATPOP 2023 (hectares).
- swisstopo, swissALTI3D.
