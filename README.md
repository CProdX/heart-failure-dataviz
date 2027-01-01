# Présentation du jeu de données

Mortalité des patients en insuffisance cardiaque

Projet Data Visualisation, ESIEA 4A, décembre 2026

## 1. Thème d'analyse

Quels facteurs cliniques sont associés à la mortalité des patients atteints d'insuffisance cardiaque ?

On compare les patients décédés pendant la période de suivi avec les survivants, à partir de leur âge, de leurs résultats d'examens et de leurs pathologies.

## 2. Source des données

| Élément | Détail |
|---|---|
| Nom | Heart Failure Clinical Records |
| Diffuseur | UCI Machine Learning Repository (University of California, Irvine), jeu de données n° 519 |
| Lien | https://archive.ics.uci.edu/dataset/519/heart+failure+clinical+records |
| Licence | Creative Commons Attribution 4.0 (CC BY 4.0) |
| Fichier utilisé | [heart_failure_clinical_records_dataset.csv](data/heart_failure_clinical_records_dataset.csv) |

### Collecte

Les données viennent des dossiers médicaux de patients hospitalisés au Faisalabad Institute of Cardiology et à l'Allied Hospital de Faisalabad (Pendjab, Pakistan), entre avril et décembre 2015.

- 299 patients, dont 105 femmes et 194 hommes, âgés de 40 à 95 ans.
- Tous souffrent d'insuffisance cardiaque sévère (dysfonction systolique du ventricule gauche, classes NYHA III ou IV).
- Le suivi dure de 4 à 285 jours selon les patients, environ 130 jours en moyenne.

### Publications de référence

Ahmad T., Munir A., Bhatti S.H., Aftab M., Raza M.A. (2017). Survival analysis of heart failure patients: A case study. PLoS ONE 12(7): e0181001. C'est l'article d'origine, qui décrit la collecte.

Chicco D., Jurman G. (2020). Machine learning can predict survival of patients with heart failure from serum creatinine and ejection fraction alone. BMC Medical Informatics and Decision Making 20, 16. Les auteurs ont réutilisé les données et les ont mises à disposition sur UCI.

### Pourquoi on peut considérer ces données comme réelles

La source est institutionnelle : UCI publie le jeu de données, produit par une équipe universitaire. Les hôpitaux, la période, la population et les critères d'inclusion sont documentés, et deux articles à comité de lecture décrivent la collecte et l'exploitation des données. Elles sont anonymisées à la source, sans aucun identifiant de patient.

## 3. Description du jeu de données

Le fichier compte 299 lignes (une ligne par patient) et 13 colonnes. On y relève 96 décès pendant le suivi, soit un taux de mortalité global de 32,1 %. Il respecte le minimum demandé : plus de 50 lignes, au moins 3 dimensions et au moins 2 mesures.

| Champ | Description | Unité ou valeurs | Qualification dans Tableau |
|---|---|---|---|
| Age | Âge du patient | années, de 40 à 95 | Mesure (moyenne) |
| Sex | Sexe | 0 = femme, 1 = homme | Dimension |
| Smoking | Fumeur | 0 = non, 1 = oui | Dimension |
| Anaemia | Anémie (baisse des globules rouges) | 0 = non, 1 = oui | Dimension |
| Diabetes | Diabète | 0 = non, 1 = oui | Dimension |
| High Blood Pressure | Hypertension | 0 = non, 1 = oui | Dimension |
| Ejection Fraction | Pourcentage de sang éjecté par le cœur à chaque battement | % | Mesure (moyenne) |
| Serum Creatinine | Créatinine dans le sang (fonction rénale) | mg/dL | Mesure (moyenne) |
| Serum Sodium | Sodium dans le sang | mEq/L | Mesure (moyenne) |
| Creatinine Phosphokinase | Enzyme CPK dans le sang | mcg/L | Mesure (médiane) |
| Platelets | Plaquettes sanguines | kiloplaquettes/mL | Mesure (médiane) |
| Time | Durée de suivi | jours | Masqué (voir section 4) |
| Death Event | Décès pendant le suivi | 0 = survivant, 1 = décédé | Mesure (somme), avec une copie en dimension |

## 4. Transformations des données

Le fichier CSV n'a pas été modifié. Toutes les opérations ont été faites dans Tableau Desktop, au niveau de la source de données, sans changer la signification des valeurs.

| Opération | Détail | Justification |
|---|---|---|
| Conversion en dimensions | Sex, Smoking, Anaemia, Diabetes, High Blood Pressure | Ces codes 0/1 sont stockés comme des nombres. Les additionner n'a pas de sens : ils servent à regrouper les patients. |
| Alias | 0/1 remplacés par non/oui, femme/homme, survivant/décédé | Lecture plus facile pour l'utilisateur. |
| Duplication de Death Event | Death Event (mesure) et Death Event (Statut) (dimension) | La mesure sert à calculer le taux. La dimension donne les libellés Survivant et Décédé. |
| Agrégations par défaut | Moyenne pour Age, Ejection Fraction, Serum Creatinine et Serum Sodium. Médiane pour CPK et Platelets. | La somme n'a pas de sens ici. La moyenne convient car une ligne est un patient. La médiane limite l'effet des valeurs extrêmes de CPK et de Platelets. |
| Formats | Unités ajoutées (ans, %, mg/dL, mEq/L, mcg/L) | Chaque valeur affichée porte son unité. |
| Classes | Tranche d'âge (ans) : classes de 10 ans | Chaque tranche compte au moins 6 patients. |
| Champ calculé | Taux de mortalité = `SUM([Death Event]) / COUNT([Death Event])` | Ratio calculé au niveau agrégé : somme des décès divisée par somme des patients, et non moyenne de ratios. |
| Calcul de table | Taux global = `TOTAL(SUM([Death Event])) / TOTAL(COUNT([Death Event]))` | Donne la mortalité globale de référence, qui suit les filtres. |
| Champ calculé | Ejection Fraction (category) : moins de 30 %, 30 à 44 %, 45 % et plus | Seuils cliniques de sévérité. |
| Champ calculé | Serum Creatinine (level) : 1,5 mg/dL ou moins, plus de 1,5 mg/dL | Seuil d'insuffisance rénale. |
| Champ calculé | Serum Sodium (level) : `IF [Serum Sodium] <= 135 THEN "Basse (≤135 mEq/L)" ELSE "Normale (>135 mEq/L)" END` | Seuil usuel de sodium bas dans le sang (hyponatrémie). Les deux groupes comptent 99 et 200 patients. |
| Masquage de Time | Champ masqué | Ce champ peut tromper : un patient décédé arrête son suivi, donc une durée courte va avec un décès. Un analyste pourrait en conclure à tort qu'un suivi court augmente le risque. |
| Dossiers | Examens, Mortalité, Pathologies, Patient | Aide un nouvel analyste à retrouver les champs. |
| Commentaires | Description et unité de chaque champ | Visibles au survol des champs. |

## 5. Contenu du classeur Tableau

Le classeur est disponible ici : [Projet.twbx](Projet.twbx). Il s'ouvre avec Tableau Desktop et contient les données.

Toutes les conclusions ci-dessous portent sur les 299 patients de l'échantillon. Elles décrivent ces patients et ne se généralisent pas à d'autres populations. Le classeur contient trois feuilles de types différents. Le filtre Sex est affiché et s'applique aux trois. Le ratio Taux de mortalité sert dans les trois graphiques, et le calcul de table Taux global donne la ligne de référence des graphiques 1 et 2.

### Graphique 1 : courbe, âge et mortalité

**Question :** l'âge augmente-t-il le risque de décès ?

![Courbe du taux de mortalité par tranche d'âge](images/1_age.png)

**Conclusion :** dans cet échantillon de 299 patients en insuffisance cardiaque sévère, le taux de décès pendant le suivi augmente avec l'âge. Il est d'environ 25 % avant 60 ans et dépasse 68 % chez les 80 à 89 ans (19 patients), pour une moyenne globale de 32 %.

### Graphique 2 : barres, sodium et mortalité

**Question :** le taux de sodium dans le sang est-il associé au risque de décès ?

![Barres du taux de mortalité selon le sodium](images/2_sodium.png)

Ce graphique a été redessiné en Python à partir du même fichier CSV. Les deux autres sont des captures de Tableau.

**Conclusion :** dans cet échantillon, le taux de décès est de 48,5 % chez les 99 patients dont le sodium est inférieur ou égal à 135 mEq/L, contre 24,0 % chez les 200 autres, pour une moyenne globale de 32,1 %.

### Graphique 3 : table de surbrillance, fraction d'éjection et créatinine

**Question :** quel est le risque quand on combine les deux facteurs ?

![Table de surbrillance selon la fraction d'éjection et la créatinine](images/3_fraction_creatinine.png)

**Conclusion :** dans cet échantillon, les patients qui ont une fraction d'éjection sévère (moins de 30 %) ou une créatinine élevée (plus de 1,5 mg/dL) sont décédés dans au moins 54 % des cas, et dans 73 % des cas quand ils cumulent les deux (22 patients). Ceux qui n'ont aucun des deux facteurs sont décédés dans 14 % à 19 % des cas.

## 6. Limites de l'analyse

- Les patients sont tous en insuffisance cardiaque sévère et viennent de deux hôpitaux pakistanais. Les résultats ne valent pas pour la population générale, ni pour d'autres hôpitaux.
- L'échantillon est petit (299 patients). Certains groupes sont très réduits : 6 patients de 90 ans et plus, 11 patients dans une case de la heatmap.
- La mortalité mesurée est celle du suivi, dont la durée va de 4 à 285 jours selon les patients. Ce n'est pas une mortalité annuelle.
- Les champs Smoking, Diabetes, Anaemia et High Blood Pressure ne figurent pas dans les trois graphiques. Dans cet échantillon, le taux de décès varie peu avec le tabagisme (31 % chez les fumeurs, 33 % chez les non-fumeurs) et le diabète (32 % dans les deux cas).
- Les graphiques montrent des associations entre des facteurs et le décès. Ils ne prouvent pas de lien de cause à effet.
