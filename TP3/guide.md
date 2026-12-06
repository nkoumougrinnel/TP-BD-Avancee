# Guide de débutant : Analyse de données avec RStudio
*Ce document retrace pas à pas la réalisation du TP3, pour quelqu'un qui part de zéro en R et en analyse de données.*

## Sommaire

| Partie | Méthode | Question posée | Résultat |
|---|---|---|---|
| **A** | ACP normée | Quelles variables chiffrées vont ensemble ? | Deux grands axes : usage numérique, et âge/dépenses |
| **B** | AFC | Le métier est-il lié à la satisfaction ? | Une tendance (entrepreneurs moins satisfaits, étudiants plus satisfaits), non démontrée |
| **C** | ACP + K-means | Quels **clients** se ressemblent ? | 4 profils de clients |
| **D** | AFC + K-means | Quels **métiers** se ressemblent ? | 3 groupes de métiers |

**Chaque étape suit le même schéma :** la commande, son explication, le résultat obtenu, puis la réponse à la question de l'énoncé.

> 💡 **Si vous fermez RStudio**, R oublie tout ce qui a été calculé. Il faut relancer les commandes depuis le début (elles sont toutes dans `scripts/TP3.Rhistory`). La commande `ls()` affiche ce qui est encore en mémoire.

## 1. Mise en route et environnement

### Le conteneur Docker et le dossier partagé
RStudio tourne dans un **conteneur** : un ordinateur virtuel isolé du PC. Il ne voit pas les dossiers du PC (Documents, Téléchargements...).

Il existe pourtant un **dossier partagé** entre les deux, défini dans `db-environment/docker-compose.yml` :
```
./rstudio/home:/home/rstudio
```
- Côté RStudio : le dossier `/home/rstudio` (le dossier d'accueil de l'onglet *Files*).
- Côté PC : le dossier `db-environment/rstudio/home/`.

**Conséquence :** un fichier déposé d'un côté apparaît de l'autre.
- **Pour faire entrer le CSV dans RStudio :** le copier dans `db-environment/rstudio/home/TP3/` sur le PC. On peut aussi utiliser le bouton **Upload** de l'onglet *Files* de RStudio.
- **Pour récupérer une image exportée depuis RStudio :** elle se trouve directement sur le PC, dans `db-environment/rstudio/home/`. Il n'y a pas besoin de « sortir » du conteneur.

**Le dossier de travail :** `read.csv("jeu_donnees_clients_telecom.csv")` cherche le fichier dans le **dossier de travail** de R. Pour le définir : onglet *Files* → aller dans le dossier `TP3` → *More* → **Set As Working Directory**.

### Installation et chargement des outils (packages)

Pour faire des analyses avancées, R a besoin de « packages » (des extensions).

**1. L'installation (une seule fois par machine) :**
```r
install.packages(c("FactoMineR", "factoextra", "cluster", "dplyr", "ggplot2", "rpart"))
```
- `c(...)` regroupe plusieurs éléments dans une liste : on installe tout d'un coup.

| Package | Rôle dans le TP |
|---|---|
| `FactoMineR` | Le moteur des analyses factorielles : `PCA()` pour l'ACP, `CA()` pour l'AFC |
| `factoextra` | Les graphiques de ces analyses (`fviz_...`) et des groupes K-means |
| `cluster` | Le calcul de la silhouette (choix du nombre de groupes) |
| `ggplot2` | Les graphiques personnalisés |
| `dplyr` | La manipulation de tableaux (pas utilisé dans les parties communes) |
| `rpart` | Les arbres de décision (module complémentaire du groupe 4) |

*Dans notre cas, le conteneur n'avait pas accès à Internet : la commande a échoué avec `cannot download any files`. Mais les packages étaient déjà pré-installés dans l'image, donc ce n'était pas bloquant.*

**2. Le chargement (à chaque session) :**
```r
library(FactoMineR)
```
Installer un package ne suffit pas : il faut l'ouvrir à chaque nouvelle session, comme une application qu'on lance. Si `library()` répond `there is no package called ...`, c'est que le package n'est pas installé.

**À savoir :** un message comme *« The following objects are masked from package:stats »* n'est pas une erreur. Le package contient des fonctions qui portent le même nom que des fonctions de base de R, et ce sont les siennes qui seront utilisées.

## 2. Importation et exploration des données

### Importer le fichier CSV
```r
donnees <- read.csv("jeu_donnees_clients_telecom.csv", na.strings = c("", "NA"))
```
- `donnees <-` : on range le résultat dans une **variable** (une boîte) nommée `donnees`. La flèche `<-` signifie « mettre dans ».
- `read.csv()` : la fonction qui lit un fichier CSV.
- `na.strings = c("", "NA")` : les cases vides et le texte « NA » sont traités comme des **valeurs manquantes** (*NA = Not Available*).

### Explorer et vérifier les données
Avant tout calcul, on vérifie que le tableau a été bien importé.

```r
dim(donnees)                 # dimensions
str(donnees)                 # type de chaque colonne
summary(donnees)             # résumé statistique
colSums(is.na(donnees))      # valeurs manquantes par colonne
sum(duplicated(donnees))     # lignes en double
```
- `dim()` : le nombre de lignes et de colonnes.
- `str()` : le type de chaque colonne : `num` (nombre décimal), `int` (entier) ou `chr` (texte).
- `summary()` : moyenne, médiane, minimum, maximum de chaque variable.
- `is.na()` repère les cases manquantes, et `colSums()` les compte colonne par colonne.
- `duplicated()` repère les lignes identiques à une ligne précédente.

**Résultats :**
- **120 lignes et 12 colonnes** : 120 clients, 12 caractéristiques, comme annoncé dans l'énoncé.
- Les 12 colonnes : l'identifiant `ID_Client`, **7 variables chiffrées** (âge, ancienneté, heures de connexion, volume de données, dépenses, nombre de services, réclamations) et **4 variables texte** (ville, catégorie socioprofessionnelle, type d'abonnement, satisfaction).
- **6 valeurs manquantes au total** :

| Colonne | Valeurs manquantes |
|---|---|
| Volume_donnees_Go_mois | 2 |
| Depenses_FCFA_mois | 2 |
| Nb_reclamations_mois | 1 |
| Ville | 1 |
| Toutes les autres | 0 |

- **Aucun doublon.**

## 3. Partie A : ACP normée

**L'idée :** l'ACP (Analyse en Composantes Principales) résume un tableau de nombres trop large pour être lu d'un coup d'œil. Au lieu de 7 variables, on obtient 2 ou 3 **axes** (des « super-variables ») qui concentrent l'essentiel de l'information. Elle ne fonctionne **que** sur des données chiffrées.

### Étape 1 (A1) : Sélectionner les variables quantitatives
```r
vars_quant <- c("Age", "Anciennete_mois", "Heures_connexion_jour", "Volume_donnees_Go_mois",
                "Depenses_FCFA_mois", "Nb_services", "Nb_reclamations_mois")
X <- donnees[, vars_quant]
```
- `vars_quant` : la liste des 7 colonnes chiffrées.
- `donnees[, vars_quant]` : la règle est `[lignes, colonnes]`. On garde toutes les lignes (rien avant la virgule) et uniquement les colonnes de la liste.
- **On exclut `ID_Client`** : c'est un numéro d'identification, pas une mesure. On exclut aussi les colonnes texte, qui ne sont pas des nombres.

⚠️ Les noms doivent être écrits **exactement** comme dans `str(donnees)` : majuscules et `_` compris.

### Étape 2 (A2) : Traiter les valeurs manquantes
L'ACP ne peut pas calculer avec des cases vides. On remplace chaque valeur manquante par la **moyenne de sa colonne** : c'est l'**imputation par la moyenne**.

```r
imputer_moyenne <- function(x) {
  x[is.na(x)] <- mean(x, na.rm = TRUE)
  return(x)
}
X_prep <- as.data.frame(lapply(X, imputer_moyenne))
```
- `function(x) { ... }` : on crée notre propre fonction. Elle prend une colonne `x`, repère les cases vides (`is.na(x)`) et y met la moyenne.
- `na.rm = TRUE` : calcule la moyenne en ignorant les cases vides. Sans ça, la moyenne vaudrait elle-même `NA`.
- `lapply(X, imputer_moyenne)` : applique la fonction à **chaque** colonne. `as.data.frame()` remet le résultat sous forme de tableau.

**Réponse à la question A2 :**
- Parmi les 7 variables chiffrées, il n'y a que **5 valeurs manquantes** (2 en volume de données, 2 en dépenses, 1 en réclamations), sur 840 cases. C'est moins de 1 %.
- **Stratégie retenue : l'imputation par la moyenne.** Elle est simple et garde les 120 clients.
- **Pourquoi ne pas supprimer les clients incomplets ?** On perdrait jusqu'à 5 clients, et leurs autres informations.
- **Limite :** la moyenne « lisse » les données, puisque les clients imputés sont placés pile au centre de la variable. Avec 5 cases sur 840, l'effet sur l'ACP est négligeable.

### Étape 3 (A3) : Réaliser l'ACP normée
```r
library(FactoMineR)
library(factoextra)
res_acp <- PCA(X_prep, scale.unit = TRUE, graph = FALSE)
```
- `PCA()` réalise l'ACP. Le résultat est rangé dans `res_acp`.
- `scale.unit = TRUE` : c'est ce qui rend l'ACP **normée** (variables centrées-réduites).
- `graph = FALSE` : pas de graphique automatique. On les fera nous-mêmes.

**Réponse à la question A3 : pourquoi centrer-réduire ?**
Les variables n'ont pas la même unité ni la même échelle : des dépenses en milliers de FCFA, un âge en années, des heures de connexion entre 1 et 6. Sans réduction, l'ACP serait dominée par la variable aux plus grands chiffres (les dépenses), uniquement à cause de son unité. **Centrer-réduire** ramène chaque variable à une moyenne de 0 et un écart-type de 1, ce qui donne **le même poids à toutes les variables**.

### Étape 4 (A4) : Valeurs propres et nombre d'axes
```r
print(res_acp$eig)
fviz_eig(res_acp, addlabels = TRUE)
```
- `res_acp$eig` : le tableau des valeurs propres. Le `$` ouvre un « tiroir » de l'objet `res_acp`.
- `fviz_eig()` : le graphique des valeurs propres (*scree plot*, ou « éboulis »).

**Résultat :**

| Axe | Valeur propre | % de variance | % cumulé |
|---|---|---|---|
| 1 | 2,01 | 28,7 | 28,7 |
| 2 | 1,66 | 23,7 | 52,3 |
| 3 | 1,02 | 14,6 | 67,0 |
| 4 | 0,92 | 13,1 | 80,1 |
| 5 | 0,80 | 11,4 | 91,4 |

![Graphique des valeurs propres](images/valeurs_propres.png)

**Réponse à la question A4 : on retient 3 axes (67 % de l'information).**
- **Règle de Kaiser :** on garde les axes dont la valeur propre est supérieure à 1. Une valeur propre de 1 correspond à l'information d'une seule variable de départ. Les axes 1, 2 et 3 dépassent 1, de justesse pour le 3e (1,02).
- **Règle du coude :** la courbe chute fortement jusqu'à l'axe 3, puis s'aplatit.
- Les axes 1 et 2 seuls ne représentent que 52 % : le plan principal laisse de côté près de la moitié de l'information. C'est une limite pour la lecture des graphiques.

### Étape 5 (A5) : Cercle des corrélations, contributions et cos²
```r
fviz_pca_var(res_acp, col.var = "contrib", repel = TRUE)
round(res_acp$var$contrib[, 1:3], 1)
round(res_acp$var$cos2[, 1:3], 2)
```
- `fviz_pca_var()` : le cercle des corrélations. `col.var = "contrib"` colore chaque flèche selon sa contribution.
- `$var$contrib` : la **contribution** de chaque variable à chaque axe, en %. Elle répond à : « qui construit cet axe ? ». Repère : avec 7 variables, la moyenne est de 100 / 7 ≈ 14 %.
- `$var$cos2` : la **qualité de représentation** de chaque variable sur chaque axe, entre 0 et 1. Elle répond à : « cette flèche est-elle fiable sur ce graphique ? ».
- `[, 1:3]` : on garde les 3 axes retenus.

![Cercle des corrélations](images/cercle_correlations.png)

**Comment lire le cercle :**
- **Axe 1 = horizontal, axe 2 = vertical.** Une flèche presque horizontale est liée à l'axe 1, une flèche presque verticale à l'axe 2.
- **Longueur de la flèche :** proche du cercle, la variable est bien représentée. Courte, il faut s'en méfier.
- **Angle entre deux flèches :** petit, les variables sont liées positivement. Angle droit, pas de lien. Opposées, lien négatif.

**Résultats :**

| Variable | Contrib. Axe 1 | Contrib. Axe 2 | Contrib. Axe 3 | cos² Axe 1 | cos² Axe 2 | cos² Axe 3 |
|---|---|---|---|---|---|---|
| Age | 4,3 | **31,0** | 11,7 | 0,09 | **0,51** | 0,12 |
| Anciennete_mois | 0,3 | **14,8** | 2,2 | 0,01 | 0,24 | 0,02 |
| Heures_connexion_jour | **37,1** | 9,7 | 0,2 | **0,74** | 0,16 | 0,00 |
| Volume_donnees_Go_mois | **36,3** | 10,2 | 1,8 | **0,73** | 0,17 | 0,02 |
| Depenses_FCFA_mois | **17,0** | **18,3** | 3,7 | 0,34 | 0,30 | 0,04 |
| Nb_services | 0,3 | 3,1 | **67,8** | 0,01 | 0,05 | **0,69** |
| Nb_reclamations_mois | 4,8 | 12,8 | 12,5 | 0,10 | 0,21 | 0,13 |

**Réponse à la question A5 :**
- **Axe 1 (28,7 %) = l'intensité d'usage numérique.** Il est construit par les heures de connexion (37 %) et le volume de données (36 %), toutes deux très bien représentées (cos² ≈ 0,74). Leurs flèches sont presque confondues : ces deux variables sont **fortement liées** (corrélation de 0,85). Plus on reste connecté, plus on consomme de données.
- **Axe 2 (23,7 %) = le profil âge, ancienneté et dépenses.** Il est construit surtout par l'âge (31 %), puis les dépenses (18 %), l'ancienneté (15 %) et les réclamations (13 %).
- **Les dépenses** sont partagées entre les axes 1 et 2 (flèche en diagonale) : on dépense plus quand on consomme beaucoup **et** quand on est plus âgé (corrélation âge-dépenses : 0,50).
- **Axe 3 (14,6 %) = le nombre de services**, presque à lui seul (68 %). Cette variable n'est liée à aucune autre.
- **Prudence (cos²) :** l'ancienneté (0,25 sur le plan 1-2) et les réclamations (0,31) sont **mal représentées** : leurs flèches sont courtes, et il ne faut pas trop interpréter leur position.

### Étape 6 (A6) : Projection des individus
```r
fviz_pca_ind(res_acp, col.ind = "cos2", repel = FALSE)
```
- Chaque point est un **client**, placé selon ses coordonnées sur les axes 1 et 2.
- `col.ind = "cos2"` : la couleur indique si le client est bien représenté sur ce plan.

![Projection des individus](images/projection_individus.png)

**Réponse à la question A6 :**
- Le nuage est **continu** : on ne voit pas de groupes séparés à l'œil nu. C'est ce qui justifie l'usage de K-means en Partie C.
- **Les oppositions se lisent grâce aux axes :**
  - à **droite**, les clients très connectés et gros consommateurs de données ; à **gauche**, les petits usagers ;
  - en **haut**, les clients plus âgés, plus anciens et qui dépensent plus ; en **bas**, les plus jeunes et récents.
- **Prudence :** en moyenne, les clients ne sont représentés qu'à 48 % sur ce plan, et 32 clients sur 120 ont un cos² inférieur à 0,3. Leur position sur la carte est peu fiable.

### Étape 7 (A7) : Conclusions opérationnelles et limites
**Deux conclusions :**
1. **L'usage numérique est le premier critère qui différencie les clients.** Le temps de connexion et le volume de données vont de pair. Une offre peut donc cibler ces deux dimensions ensemble, par exemple un forfait « gros volume ».
2. **Les dépenses dépendent à la fois de l'usage et du profil (âge, ancienneté).** Les clients plus âgés dépensent plus à usage égal. Pour la stratégie commerciale, les clients sont donc à segmenter selon **deux** dimensions : l'usage et le profil.

**Limites :**
- Le plan 1-2 ne représente que **52 %** de l'information. Les 3 axes retenus en font 67 %.
- Certaines variables (ancienneté, réclamations) et certains clients sont mal représentés.
- Une **corrélation n'est pas une causalité** : l'âge ne *cause* pas forcément des dépenses plus élevées.
- Les données sont **fictives** et portent sur seulement 120 clients.

## 4. Partie B : AFC (Analyse Factorielle des Correspondances)

### ACP ou AFC : quelle différence ?

| | ACP (Partie A) | AFC (Partie B) |
|---|---|---|
| Type de données | Des **nombres** (âge, dépenses...) | Des **catégories** (Étudiant, « Faible »...) |
| Question posée | Quelles variables chiffrées varient ensemble ? Où se placent les clients ? | Quelles catégories **s'attirent** ou **se repoussent** ? |
| Matière première | Le tableau brut (120 clients × 7 variables) | Un **tableau de comptage** (4 catégories × 3 niveaux) |

**Attention :** ni l'ACP ni l'AFC ne forment des groupes. Elles dessinent des **cartes**. Le regroupement est fait ensuite par l'algorithme K-means (Parties C et D).

**Le but ici :** savoir si la satisfaction dépend de la catégorie socioprofessionnelle. On ne peut pas calculer une moyenne de métiers, donc on **compte**.

*Remarque : les deux colonnes utilisées n'ont aucune valeur manquante, donc on travaille directement sur `donnees`, sans nettoyage.*

### Étape 1 (B1) : Construire le tableau de contingence

Un tableau de contingence est un **tableau de comptage croisé** :
- en lignes, les catégories socioprofessionnelles ;
- en colonnes, les niveaux de satisfaction ;
- dans chaque case, le **nombre de clients** qui ont cette combinaison.

Pour le construire à la main, il faudrait parcourir les 120 clients un par un et ajouter +1 dans la bonne case. En R, une seule commande fait tout ce comptage :

```r
tab_afc <- table(donnees$Categorie_socioprofessionnelle, donnees$Satisfaction)
tab_afc
```
**Explication :**
- `donnees$Categorie_socioprofessionnelle` : le `$` signifie « prends la colonne ... du tableau `donnees` ».
- `table(colonne1, colonne2)` : compte les combinaisons. La 1re colonne donne les lignes du tableau, la 2e donne les colonnes.
- `tab_afc` tout seul sur une ligne : affiche le contenu de la variable.
- Astuce : `addmargins(tab_afc)` ajoute les totaux. On doit retrouver 120 au total.

**Résultat obtenu :**

|  | Elevee | Faible | Moyenne | Total |
|---|---|---|---|---|
| Entrepreneur | 4 | 11 | 8 | 23 |
| Etudiant | 9 | 5 | 15 | 29 |
| Fonctionnaire | 5 | 7 | 13 | 25 |
| Salarie_prive | 8 | 11 | 24 | 43 |
| **Total** | **26** | **34** | **60** | **120** |

**Première lecture :** les catégories n'ont pas la même taille (23 entrepreneurs contre 43 salariés du privé). On ne peut donc pas comparer les nombres bruts directement. Il faut passer en **pourcentages** : c'est l'objet de l'étape suivante (les profils).

**Point de vigilance :** certaines cases sont petites (4 ou 5 clients). Une différence de 1 ou 2 clients y change beaucoup les pourcentages. Il faudra rester prudent dans l'interprétation (question B5).

### Étape 2 (B2) : Les profils lignes et colonnes

**Pourquoi des pourcentages ?** Il y a 11 entrepreneurs « Faible » et 11 salariés « Faible ». Même nombre, mais 11 sur 23 entrepreneurs ce n'est pas la même chose que 11 sur 43 salariés. Pour comparer des groupes de tailles différentes, on passe en pourcentages.

**Les commandes :**
```r
round(prop.table(tab_afc, 1) * 100, 1)   # profils lignes
round(prop.table(tab_afc, 2) * 100, 1)   # profils colonnes
round(prop.table(table(donnees$Satisfaction)) * 100, 1)   # profil moyen (référence)
```
**Explication :**
- `prop.table(tab, 1)` : pourcentages calculés **par ligne** (chaque ligne fait 100 %).
- `prop.table(tab, 2)` : pourcentages calculés **par colonne** (chaque colonne fait 100 %).
- `* 100` transforme 0.478 en 47.8, et `round(..., 1)` garde 1 décimale.

#### Que représentent-ils ? (réponse à la question B2)

- **Un profil ligne** est la **répartition de la satisfaction à l'intérieur d'une catégorie**.
  Il se lit : « Parmi les entrepreneurs, 47,8 % sont peu satisfaits. »
- **Un profil colonne** est la **composition d'un niveau de satisfaction selon les catégories**.
  Il se lit : « Parmi les clients peu satisfaits, 32,4 % sont des entrepreneurs. »
- **Le profil moyen** est la répartition de la satisfaction sur **l'ensemble** des 120 clients. C'est la référence.

**L'idée clé :** si la satisfaction ne dépendait pas du métier, tous les profils lignes seraient à peu près égaux au profil moyen. Ce sont donc les **écarts au profil moyen** qui nous intéressent, et c'est exactement ce que l'AFC va mesurer et dessiner.

#### Résultats

**Profils lignes (chaque ligne = 100 %) :**

|  | Elevee | Faible | Moyenne |
|---|---|---|---|
| Entrepreneur | 17.4 | **47.8** | 34.8 |
| Etudiant | **31.0** | 17.2 | 51.7 |
| Fonctionnaire | 20.0 | 28.0 | 52.0 |
| Salarie_prive | 18.6 | 25.6 | 55.8 |
| *Profil moyen (tous les clients)* | *21.7* | *28.3* | *50.0* |

**Profils colonnes (chaque colonne = 100 %) :**

|  | Elevee | Faible | Moyenne | *Poids dans la clientèle* |
|---|---|---|---|---|
| Entrepreneur | 15.4 | **32.4** | 13.3 | *19.2* |
| Etudiant | **34.6** | 14.7 | 25.0 | *24.2* |
| Fonctionnaire | 19.2 | 20.6 | 21.7 | *20.8* |
| Salarie_prive | 30.8 | 32.4 | 40.0 | *35.8* |

*(La dernière colonne donne la part de chaque catégorie parmi les 120 clients, par exemple 23/120 = 19,2 % pour les entrepreneurs. C'est la référence pour lire les profils colonnes.)*

#### Lecture

- **Entrepreneurs** : 47,8 % peu satisfaits contre 28,3 % en moyenne. Ils sont nettement **plus souvent insatisfaits**. Vu par colonne, ils représentent 32,4 % des insatisfaits alors qu'ils ne font que 19,2 % de la clientèle.
- **Étudiants** : 31 % très satisfaits contre 21,7 % en moyenne, et seulement 17,2 % peu satisfaits. Ils sont **plus satisfaits** que la moyenne.
- **Fonctionnaires et salariés du privé** : leurs profils sont proches du profil moyen. Ils ne se distinguent pas.

*Prudence : ces écarts portent sur de petits effectifs (23 entrepreneurs, 29 étudiants). Ce sont des tendances à confirmer, pas des certitudes.*

### Étape 3 (B3) : Réaliser l'AFC et examiner l'inertie

**Les commandes :**
```r
library(FactoMineR)
library(factoextra)

res_afc <- CA(tab_afc, graph = FALSE)
res_afc
print(res_afc$eig)
```
**Explication :**
- `CA()` (*Correspondence Analysis*) est la fonction qui réalise l'AFC. Elle prend le **tableau de comptage** (`tab_afc`), pas le tableau brut des clients.
- `res_afc` tout seul affiche un résumé. La liste numérotée qui suit (`$eig`, `$row`, `$col`...) n'est pas un résultat : c'est le **sommaire** des « tiroirs » rangés dans `res_afc`. On les ouvre avec `$`, par exemple `res_afc$row$coord`.
- `res_afc$eig` donne les valeurs propres de chaque axe, comme en ACP.

**Résultat obtenu :**
```
The chi square of independence between the two variables is equal to 7.439519 (p-value = 0.2821044).

      eigenvalue  percentage of variance  cumulative percentage of variance
dim 1  0.052146          84.11                   84.11
dim 2  0.009850          15.89                  100.00
```

**C'est quoi l'inertie ?** C'est la mesure de l'écart entre les profils des catégories et le profil moyen. Elle vaut 0 si tous les métiers ont la même répartition de satisfaction, c'est-à-dire s'il n'y a aucun lien. Chaque valeur propre est la part de cette inertie portée par un axe.

**Réponse à la question B3 :**
- **Inertie totale = 0,0521 + 0,0098 = 0,062.** C'est le khi-deux divisé par le nombre de clients (7,44 / 120).
- **Axe 1 = 84 % de l'inertie, axe 2 = 16 %.** L'essentiel des différences entre métiers se lit sur l'axe 1.
- **On garde les 2 axes.** Un tableau 4 × 3 ne peut en produire que min(4, 3) − 1 = 2. Ensemble, ils expliquent 100 % : aucune information n'est perdue.
- Les valeurs propres sont petites (0,05) : c'est normal en AFC. La règle « valeur propre > 1 » de l'ACP ne s'applique pas. On lit les pourcentages.

**Le test du khi-deux (première ligne du résultat) :** il vérifie si les écarts entre métiers sont plus grands que ce que le hasard produirait. Ici, la **p-value = 0,28**, donc supérieure au seuil habituel de 0,05. Les écarts observés **pourraient être dus au hasard** : l'AFC décrit des **tendances**, pas un lien démontré. Il faudra s'en souvenir pour B5 et B6.

### Étape 4 (B4) : Interpréter la carte factorielle

**La commande :**
```r
fviz_ca_biplot(res_afc, repel = TRUE, title = "AFC : Catégorie socioprofessionnelle × Satisfaction")
```
- Les **métiers** (lignes du tableau) sont en **bleu**, les **niveaux de satisfaction** (colonnes) en **rouge**.
- `repel = TRUE` évite que les étiquettes se chevauchent.

![Carte de l'AFC](images/afc_biplot.png)

**Comment la lire :**
- Le **centre (0, 0)** représente le profil moyen. Un point proche du centre ne se distingue pas.
- Un métier et un niveau de satisfaction **du même côté, loin du centre**, sont associés.
- On lit d'abord l'**axe 1** (horizontal), qui porte 84 % de l'inertie.

**Réponse à la question B4 :**
- **Axe 1 : opposition insatisfaction / satisfaction.** À droite, **Entrepreneur** est associé à **Faible**. À gauche, **Étudiant** est du côté de **Élevée**.
- **Axe 2 (16 %) :** il sépare **Élevée** (en haut, avec Étudiant) de **Moyenne** (en bas, avec Salarié privé).
- **Fonctionnaire** est proche du centre : son profil est proche de la moyenne.
- La carte confirme les profils de B2 : les entrepreneurs sont plus souvent insatisfaits, les étudiants plus souvent satisfaits.

**Astuce : où retrouver les images exportées depuis RStudio ?** Le dossier de RStudio (`/home/rstudio`) est partagé avec le PC grâce au `docker-compose.yml` (ligne `./rstudio/home:/home/rstudio`). Une image enregistrée dans RStudio se retrouve donc directement sur le PC, dans `db-environment/rstudio/home/`. Pas besoin de « sortir » du conteneur.

### Étape 5 (B5) : Vérifier les effectifs et la qualité de représentation

**Les commandes :**
```r
round(res_afc$row$cos2, 3)      # qualité de représentation des métiers
round(res_afc$col$cos2, 3)      # qualité de représentation des niveaux de satisfaction
round(res_afc$row$contrib, 1)   # contribution des métiers à chaque axe (en %)
```
- `$row` = les lignes (métiers), `$col` = les colonnes (satisfaction).
- **cos²** (entre 0 et 1) : quelle part de l'écart du point au centre est visible sur l'axe. Plus il est proche de 1, plus la position du point est fiable.
- **contrib** : la part de l'axe « fabriquée » par ce point. Repère : avec 4 métiers, la moyenne est de 25 %.

**Résultats :**

| Métier | Effectif | cos² Axe 1 | cos² Axe 2 | contrib Axe 1 | contrib Axe 2 |
|---|---|---|---|---|---|
| Entrepreneur | 23 | **0.968** | 0.032 | **67.2** | 11.6 |
| Etudiant | 29 | **0.788** | 0.212 | **30.9** | **43.9** |
| Fonctionnaire | 25 | 0.006 | 0.994 | 0.0 | 4.5 |
| Salarie_prive | 43 | 0.201 | 0.799 | 1.9 | **40.0** |

| Satisfaction | cos² Axe 1 | cos² Axe 2 |
|---|---|---|
| Elevee | 0.513 | 0.487 |
| Faible | **0.999** | 0.001 |
| Moyenne | 0.710 | 0.290 |

**Réponse à la question B5 :**
- **L'axe 1 est construit par Entrepreneur (67 %) et Étudiant (31 %).** Ces deux points sont bien représentés sur cet axe (cos² de 0,97 et 0,79). « Faible » l'est parfaitement (0,999). L'opposition Entrepreneur/Faible ↔ Étudiant est donc **fiable sur la carte**.
- **Fonctionnaire et Salarié privé sont proches du centre** : on ne les interprète pas.
- ⚠️ **Piège :** le Fonctionnaire a un cos² de 0,994, mais une contribution nulle. Le cos² indique la **direction** du point, pas son **importance**. Il faut toujours le lire avec la contribution.
- ⚠️ **Effectifs :** les associations reposent sur peu de clients (23 entrepreneurs, dont 11 « Faible » ; seulement 4 dans la case Entrepreneur × Élevée). Avec la p-value de 0,28 vue en B3, ce sont des **tendances**, pas des certitudes.

### Étape 6 (B6) : Conclusion prudente

Pas de commande ici : c'est une étape de **rédaction**. Il faut formuler ce qu'on a trouvé sans dire plus que ce que les données prouvent.

**Pourquoi une association n'est pas une causalité :**
- **Une autre variable peut expliquer le lien** (un « facteur de confusion »). Les entrepreneurs ont peut-être un autre type d'abonnement, habitent une ville moins bien couverte, ou font plus de réclamations. L'AFC ne croise que 2 variables : elle ne peut pas trancher.
- **Le lien lui-même n'est pas démontré** : p-value = 0,28 et petits effectifs.

**Conclusion :**
> L'AFC met en évidence une **tendance** : les entrepreneurs sont plus souvent associés à une satisfaction faible, et les étudiants à une satisfaction élevée. Les fonctionnaires et les salariés du privé ont un profil proche de la moyenne.
>
> Cette association **ne démontre pas une causalité** : l'AFC ne croise que deux variables, et d'autres facteurs (type d'abonnement, ville, qualité de service, réclamations) pourraient expliquer ces différences. De plus, le test du khi-deux n'est pas significatif (p = 0,28) et certains effectifs sont faibles.
>
> Pour CamerDigital, il s'agit donc d'une **piste à vérifier** : par exemple, interroger un échantillon plus large d'entrepreneurs sur les causes de leur insatisfaction, avant de lancer une offre dédiée.

## 5. Partie C : ACP + K-means (regrouper les clients)

**L'idée :** la projection des individus de l'ACP est un nuage brouillon, où l'œil ne voit pas de groupes. On confie ce tri à **K-means**, un algorithme d'apprentissage **non supervisé** : il forme seul des groupes de clients proches sur la carte.

**Comment fonctionne K-means (exemple avec k = 3) :**
1. Il place 3 centres au hasard.
2. Chaque client rejoint le centre le plus proche.
3. Chaque centre se déplace au milieu de son groupe.
4. Il répète les étapes 2 et 3 jusqu'à ce que plus rien ne bouge.

**Pourquoi travailler sur les coordonnées de l'ACP plutôt que sur les données brutes ?** Elles résument l'essentiel en éliminant le bruit, elles sont déjà à la même échelle, et les axes ont un sens connu, ce qui facilite l'interprétation.

### Étape 1 (C1) : Extraire les coordonnées des clients

**La commande :**
```r
coord_ind <- res_acp$ind$coord[, 1:2]
head(coord_ind)
dim(coord_ind)
```
**Explication :**
- `res_acp$ind$coord` : les coordonnées des **individus** (clients) sur les axes de l'ACP.
- `[, 1:2]` : toutes les lignes (les 120 clients), uniquement les colonnes 1 et 2 (les axes 1 et 2).
- `dim()` affiche bien `120 2`.

**Résultat (extrait) :**
```
       Dim.1      Dim.2
1 -1.0974791 -0.8334593
2  1.1508338  1.0201199
3 -1.6858332  0.9322875
```
Le client 2, par exemple, est à droite sur l'axe 1 (usage numérique élevé) et en haut sur l'axe 2 (profil âge/dépenses élevé).

**Choix et limites :**
- On garde **2 axes**, comme le demande l'énoncé, alors que l'ACP en retenait 3. Cela permet de dessiner les groupes en 2D, et l'axe 3 ne portait presque que `Nb_services`. La contrepartie : on travaille sur **52 %** de l'information au lieu de 67 %.
- L'identifiant `ID_Client` n'est **pas** dans les coordonnées : K-means ne doit pas regrouper les clients selon leur numéro.

### Étape 2 (C2) : Appliquer K-means avec plusieurs initialisations

**La commande :**
```r
set.seed(123)
km3 <- kmeans(coord_ind, centers = 3, nstart = 25)
km3$size
km3$centers
```
**Explication :**
- `set.seed(123)` : K-means part d'un tirage au hasard. Fixer la « graine » rend ce hasard **reproductible** : on obtient les mêmes groupes à chaque exécution.
- `centers = 3` : 3 groupes, à titre d'essai. Le nombre définitif est choisi en C3.
- `nstart = 25` : les **plusieurs initialisations** demandées. R lance K-means 25 fois avec des départs différents et garde le meilleur résultat. Un seul départ peut tomber sur un mauvais découpage.
- `km3$size` : le nombre de clients par groupe. `km3$centers` : la position du centre de chaque groupe sur la carte.

**Résultat :**
```
Taille :   44   35   41
       Dim.1   Dim.2
1     0.47    1.10
2     1.18   -1.13
3    -1.51   -0.22
```
Les 3 groupes ont des tailles équilibrées et des centres bien distincts sur la carte. Leur interprétation est faite en C4, une fois le nombre de groupes choisi.

### Étape 3 (C3) : Choisir le nombre de groupes k avec la silhouette

**L'idée de la silhouette :** pour chaque client, on compare sa distance à **son groupe** et sa distance au **groupe voisin**. Le score va de −1 à 1 :
- proche de **1** : le client est bien classé ;
- proche de **0** : il est à la frontière entre deux groupes ;
- **négatif** : il serait mieux dans l'autre groupe.

La **silhouette moyenne** note la qualité du découpage. On teste k = 2 à 6 et on compare les notes.

**Les commandes :**
```r
library(cluster)
distances <- dist(coord_ind)

sil_moy <- c()
for (k in 2:6) {
  set.seed(123)
  km <- kmeans(coord_ind, centers = k, nstart = 25)
  sil <- silhouette(km$cluster, distances)
  sil_moy <- c(sil_moy, mean(sil[, 3]))
}
data.frame(k = 2:6, silhouette = round(sil_moy, 3))
plot(2:6, sil_moy, type = "b", xlab = "Nombre de groupes k", ylab = "Silhouette moyenne",
     main = "Choix du nombre de groupes (silhouette)")
```
**Explication :**
- `dist()` calcule les distances entre tous les clients, deux à deux.
- `for (k in 2:6) { ... }` est une **boucle** : le bloc est répété pour k = 2, 3, 4, 5, 6. À chaque tour, on lance K-means, on calcule la silhouette de chaque client (3e colonne de `sil`), puis on ajoute la moyenne à la liste `sil_moy`.

⚠️ **Piège rencontré :** une faute de frappe (`means` au lieu de `mean`) a arrêté la boucle. Ensuite, en la retapant, la ligne `sil <- silhouette(...)` a été oubliée. R a alors réutilisé l'ancienne variable `sil` restée en mémoire, et toutes les silhouettes valaient 0,326. **Une variable reste en mémoire tant qu'on ne la remplace pas** : des résultats identiques sont le signe d'un bug. Pour éviter ça, mieux vaut écrire le code dans un script (*File → New File → R Script*) et l'exécuter avec **Ctrl+Entrée**.

**Résultats :**

| k | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|
| Silhouette moyenne | 0,326 | 0,333 | **0,343** | 0,342 | 0,352 |

![Silhouette moyenne selon k](images/silhouette.png)

*Attention à l'axe vertical : il ne va que de 0,326 à 0,352. Le graphique donne l'impression de grands écarts, alors qu'ils sont minuscules.*

**Taille des groupes pour k = 4 :**
```r
set.seed(123)
km4 <- kmeans(coord_ind, centers = 4, nstart = 25)
km4$size     # 25 22 44 29
```

**Réponse à la question C3 : on retient k = 4.**
- Les silhouettes sont toutes très proches (écart maximal de 0,026). Le critère ne départage donc pas nettement les valeurs de k, et on choisit aussi selon l'**interprétabilité**.
- **k = 4 est un pic local** : il fait mieux que k = 3, et k = 5 n'apporte rien de plus.
- **k = 6** a la meilleure note, mais le gain est négligeable (+0,009). Il découperait les 120 clients en petits groupes d'environ 20, moins fiables et plus difficiles à exploiter.
- Les 4 groupes ont des **tailles équilibrées** (22 à 44 clients) : aucun groupe n'est anecdotique.

**Limite :** une silhouette autour de 0,34 indique une **structure faible**. L'échelle habituelle : plus de 0,5 pour des groupes clairs, de 0,25 à 0,5 pour une structure faible. Les groupes se touchent, ce qui confirme le nuage « brouillon » de la Partie A. Les frontières entre groupes sont donc en partie arbitraires.

### Étape 4 (C4) : Visualiser les groupes et comparer leurs moyennes

**1. La carte des groupes :**
```r
fviz_cluster(km4, data = coord_ind, geom = "point", ellipse.type = "convex",
             main = "Groupes de clients (K-means, k = 4) sur le plan de l'ACP")
```
- Une couleur par groupe. `geom = "point"` : des points sans étiquettes. `ellipse.type = "convex"` : le contour de chaque groupe.

![Groupes K-means sur le plan de l'ACP](images/kmeans_groupes.png)

La carte montre **où** sont les groupes, mais pas **qui** ils sont. Pour ça, on calcule le client « moyen » de chaque groupe.

**2. Les moyennes par groupe :**
```r
X_groupes <- X_prep
X_groupes$Groupe <- km4$cluster
round(aggregate(. ~ Groupe, data = X_groupes, FUN = mean), 1)
round(colMeans(X_prep), 1)   # moyenne de tous les clients, pour comparer
```
- `X_groupes$Groupe <- km4$cluster` : on **ajoute une colonne** contenant le numéro de groupe de chaque client.
- `aggregate(. ~ Groupe, ..., FUN = mean)` : la moyenne de chaque variable (`.` = toutes les colonnes), groupe par groupe (`~ Groupe`).
- `colMeans()` : la moyenne de chaque colonne sur l'ensemble des clients.

**Résultats** (↑ / ↓ = au-dessus / en dessous de la moyenne générale) :

| | Groupe 1 | Groupe 2 | Groupe 3 | Groupe 4 | **Tous** |
|---|---|---|---|---|---|
| Effectif | 25 | 22 | 44 | 29 | 120 |
| Âge | 25,6 ↓ | 24,3 ↓ | 36,4 ↑ | 40,4 ↑ | 32,9 |
| Ancienneté (mois) | 25,8 ↓ | 22,2 ↓ | 36,0 ↑ | 36,8 ↑ | 31,5 |
| Heures de connexion par jour | 2,1 ↓ | **5,0** ↑ | 2,3 ↓ | 4,6 ↑ | 3,3 |
| Données (Go par mois) | 16,3 ↓ | **46,0** ↑ | 18,1 ↓ | 40,8 ↑ | 28,3 |
| Dépenses (FCFA par mois) | **8 648** ↓ | 12 168 ↓ | 15 268 ↑ | **18 676** ↑ | 14 144 |
| Nombre de services | 2,4 | 2,4 | 2,7 | 2,6 | 2,5 |
| Réclamations par mois | 0,4 ↓ | 0,7 | 0,9 | **1,6** ↑ | 0,9 |

**Lecture :**
- **Groupe 1** : jeunes, clients récents, peu connectés, ceux qui dépensent le moins.
- **Groupe 2** : jeunes, clients récents, les plus gros consommateurs de données, mais qui dépensent moins que la moyenne.
- **Groupe 3** : plus âgés, anciens clients, peu connectés, dépenses un peu au-dessus de la moyenne. C'est le plus grand groupe.
- **Groupe 4** : les plus âgés, gros consommateurs, ceux qui dépensent le plus, et ceux qui réclament le plus (près de 2 fois la moyenne).
- Le **nombre de services** ne distingue pas les groupes. C'est logique : cette variable était portée par l'axe 3, qui n'est pas utilisé ici.

**Lien avec la carte :** l'axe 1 sépare les petits usagers (groupes 1 et 3, à gauche) des gros usagers (groupes 2 et 4, à droite). L'axe 2 sépare les jeunes et récents (groupes 1 et 2, en bas) des âgés, anciens et dépensiers (groupes 3 et 4, en haut). Les 4 groupes correspondent aux **4 coins** de la carte.

### Étape 5 (C5) : Nommer les profils

**La règle de l'énoncé : « sans inventer de caractéristiques ».** Chaque mot du nom doit s'appuyer sur un chiffre du tableau de C4.
- On ne peut **pas** écrire « étudiants » : la profession n'a pas servi au calcul. On sait seulement que ces clients sont **jeunes**.
- On ne peut **pas** écrire « mécontents » : les réclamations ne mesurent pas la satisfaction.

| Groupe | Nom | Justification (chiffres de C4) |
|---|---|---|
| 1 (25 clients) | **Jeunes petits consommateurs** | 25,6 ans, 2,1 h/jour, 16 Go, la plus petite dépense (8 648 FCFA) |
| 2 (22 clients) | **Jeunes connectés à petit budget** | 24,3 ans, le plus gros usage (5 h, 46 Go), mais une dépense sous la moyenne (12 168 FCFA) |
| 3 (44 clients) | **Clients fidèles à usage modéré** | 36,4 ans, 36 mois d'ancienneté, faible usage (2,3 h, 18 Go), dépense un peu au-dessus de la moyenne |
| 4 (29 clients) | **Gros consommateurs à forte valeur, exigeants** | 40,4 ans, usage élevé (4,6 h, 41 Go), la plus grosse dépense (18 676 FCFA), le plus de réclamations (1,6) |

**Limites :**
- La silhouette est faible (0,34) : les groupes se touchent. Les noms décrivent des **tendances moyennes**, pas chaque client.
- Seuls 2 axes ont été utilisés (52 % de l'information).
- Les données sont fictives, et les groupes sont petits (22 à 44 clients).

## 6. Partie D : AFC + K-means (regrouper les catégories socioprofessionnelles)

**L'idée :** on applique la même recette qu'en Partie C, mais sur la carte de l'**AFC**.

| | Partie C | Partie D |
|---|---|---|
| Carte de départ | ACP | AFC |
| Points regroupés | 120 **clients** | 4 **catégories socioprofessionnelles** |
| Question posée | Quels clients se ressemblent ? | Quels métiers ont un rapport à la satisfaction similaire ? |

On ne regroupe que les **lignes** (les métiers). On ne les mélange pas avec les colonnes (les niveaux de satisfaction), qui forment un autre ensemble de points.

### Étapes 1 et 2 (D1, D2) : Reprendre l'AFC et extraire les coordonnées des métiers

D1 consiste à réutiliser l'objet `res_afc` créé en Partie B.

**La commande :**
```r
coord_csp <- res_afc$row$coord
round(coord_csp, 3)
```
- `res_afc$row$coord` : les coordonnées des **lignes** de l'AFC (les métiers), sur les 2 axes. Ces 2 axes contiennent 100 % de l'inertie : rien n'est perdu à cette étape.

**Résultat :**

| Métier | Dim 1 | Dim 2 |
|---|---|---|
| Entrepreneur | **0,428** | 0,077 |
| Etudiant | **-0,258** | 0,134 |
| Fonctionnaire | -0,004 | -0,046 |
| Salarie_prive | -0,053 | -0,105 |

On retrouve la carte de B4 : Entrepreneur loin à droite, Étudiant à gauche, Fonctionnaire et Salarié privé près du centre.

### Étape 3 (D3) : Appliquer K-means aux métiers

Avec 4 points, on ne peut tester que k = 2 ou k = 3 (k = 4 ferait un groupe par métier).

**Les commandes :**
```r
set.seed(123)
km_csp2 <- kmeans(coord_csp, centers = 2, nstart = 25)
km_csp2$cluster

set.seed(123)
km_csp3 <- kmeans(coord_csp, centers = 3, nstart = 25)
km_csp3$cluster

d_csp <- dist(coord_csp)
mean(silhouette(km_csp2$cluster, d_csp)[, 3])
mean(silhouette(km_csp3$cluster, d_csp)[, 3])
```
- C'est la même démarche qu'en C2 et C3, appliquée aux 4 métiers (`coord_csp`).
- `$cluster` affiche le **groupe de chaque métier** : c'est ce que demande D3.

**Résultats :**

| k | Groupes obtenus | Silhouette moyenne |
|---|---|---|
| 2 | {Entrepreneur} / {Étudiant, Fonctionnaire, Salarié privé} | 0,43 |
| 3 | {Entrepreneur} / {Étudiant} / {Fonctionnaire, Salarié privé} | 0,38 |

**Choix : k = 3.**
- La silhouette favorise k = 2, mais elle est **biaisée** : un métier seul dans son groupe reçoit 0 par convention. Avec k = 3, deux métiers sont seuls, ce qui fait baisser la moyenne. Pourtant, la paire Fonctionnaire + Salarié privé obtient environ **0,75**, ce qui est excellent.
- k = 2 rangerait l'Étudiant avec les métiers « moyens », alors que son profil est différent (voir D4).

**Visualisation des groupes :**
```r
df_csp <- data.frame(coord_csp, Metier = rownames(coord_csp), Groupe = factor(km_csp3$cluster))
ggplot(df_csp, aes(Dim.1, Dim.2, colour = Groupe, label = Metier)) +
  geom_hline(yintercept = 0, linetype = 2) + geom_vline(xintercept = 0, linetype = 2) +
  geom_point(size = 4) + geom_text(vjust = -1.2, show.legend = FALSE) +
  labs(title = "K-means (k = 3) sur les catégories socioprofessionnelles (plan de l'AFC)",
       x = "Dim 1 (84,1 %)", y = "Dim 2 (15,9 %)") +
  expand_limits(x = c(-0.35, 0.55), y = c(-0.15, 0.2)) +
  theme_minimal()
```
- `data.frame(...)` regroupe dans un tableau les coordonnées, le nom du métier et son groupe.
- `ggplot(...)` dessine un point par métier, avec une couleur par groupe. Chaque `+` ajoute un élément : les axes en pointillés, les points, les étiquettes, le titre.
- `factor()` indique que le groupe est une **catégorie**, pour avoir 3 couleurs distinctes au lieu d'un dégradé.
- `expand_limits(...)` élargit les axes pour que les étiquettes ne soient pas coupées au bord.
- ⚠️ Le `+` doit être en **fin** de ligne, sinon R croit que la commande est terminée.

![K-means sur les métiers](images/afc_kmeans.png)

### Étape 4 (D4) : Interpréter les regroupements

**Retour au tableau de contingence (profils lignes, en %) :**

| Groupe | Métier | Élevée | Faible | Moyenne |
|---|---|---|---|---|
| 3 | Entrepreneur | 17,4 | **47,8** | 34,8 |
| 1 | Étudiant | **31,0** | 17,2 | 51,7 |
| 2 | Fonctionnaire | 20,0 | 28,0 | 52,0 |
| 2 | Salarié privé | 18,6 | 25,6 | 55,8 |
| | *Profil moyen* | *21,7* | *28,3* | *50,0* |

**Réponse à la question D4 :**
- **Groupe « Entrepreneur »** : isolé à droite sur l'axe 1, avec 47,8 % de satisfaction faible contre 28,3 % en moyenne. C'est le profil le plus éloigné.
- **Groupe « Étudiant »** : isolé à gauche, avec 31 % de satisfaction élevée et seulement 17,2 % de faible.
- **Groupe « Fonctionnaire + Salarié privé »** : deux métiers proches du centre, avec des profils presque identiques entre eux et proches du profil moyen.

L'algorithme retrouve donc la lecture de la carte AFC : une opposition Entrepreneur ↔ Étudiant, et un bloc « dans la moyenne ».

### Étape 5 (D5) : Ce qu'apporte l'algorithme, ce qui est perdu

**Ce que K-means ajoute à l'AFC :**
- Une **décision explicite et reproductible** : au lieu de dire « ces points ont l'air proches » à l'œil, on obtient un groupe chiffré pour chaque métier (`$cluster`).
- Un **critère de qualité** (la silhouette), qui permet de justifier le nombre de groupes.
- Des groupes directement **exploitables** : par exemple, traiter ensemble fonctionnaires et salariés du privé dans une même offre.

**Ce qui est perdu en réduisant aux deux premiers axes :**
- Ici, **rien** : un tableau 4 × 3 n'a que 2 axes, qui contiennent 100 % de l'inertie. Pour un tableau plus grand (par exemple Ville × Abonnement), garder 2 axes ferait perdre une partie de l'information. Deux modalités pourraient alors sembler proches sur la carte tout en étant différentes sur les axes ignorés.
- Le passage aux groupes efface les **nuances** : on ne voit plus que l'Étudiant est surtout « Élevée » et l'Entrepreneur surtout « Faible ». Il faut revenir aux profils pour le dire.
- **Les effectifs disparaissent** : K-means traite les 4 métiers comme 4 points de même importance, alors que les salariés du privé sont 43 et les entrepreneurs 23.

**Limites de cette analyse :**
- Regrouper 4 points est un exercice très limité : les groupes se lisent presque à l'œil, et l'algorithme sert surtout à **confirmer** la lecture de l'AFC.
- Les associations de départ ne sont **pas significatives** (khi-deux, p = 0,28). Les groupes décrivent des tendances, pas un lien démontré, et encore moins une causalité.
