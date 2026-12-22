📘 JpFuncs : Extension pour OpenOffice - LibreOffice Calc
==================================================================

JpFuncs ajoute des fonctions de calcul matriciel, de texte, de recherche, de combinatoire et basées sur des expressions à OpenOffice - LibreOffice Calc. Les fonctions sont appelées depuis les cellules comme les formules Calc standard.

Les paramètres ne sont pas supposés être optionnels : le fichier Python expose des signatures à parité fixe.

* * *

📚 Liste des fonctions
--------------------

1.  [`JPSEQUENCE`](#JPSEQUENCE)
2.  [`JPUNIQUE`](#JPUNIQUE)
3.  [`JPTEXTSPLIT`](#JPTEXTSPLIT)
4.  [`JPTEXTJOIN`](#JPTEXTJOIN)
5.  [`JPPERMUTE`](#JPPERMUTE)
6.  [`JPREGEXTEST`](#JPREGEXTEST)
7.  [`JPREGEXEXTRACT`](#JPREGEXEXTRACT)
8.  [`JPREGEXREPLACE`](#JPREGEXREPLACE)
9.  [`JPREGEXSPLIT`](#JPREGEXSPLIT)
10. [`JPREGEXFIND`](#JPREGEXFIND)
11. [`JPTRANSPOSE`](#JPTRANSPOSE)
12. [`JPFILTER`](#JPFILTER)
13. [`JPSORT`](#JPSORT)
14. [`JPSORTBY`](#JPSORTBY)
15. [`JPVSTACK`](#JPVSTACK)
16. [`JPHSTACK`](#JPHSTACK)
17. [`JPEXPAND`](#JPEXPAND)
18. [`JPTAKE`](#JPTAKE)
19. [`JPDROP`](#JPDROP)
20. [`JPCOLS`](#JPCOLS)
21. [`JPROWS`](#JPROWS)
22. [`JPTOCOL`](#JPTOCOL)
23. [`JPTOROW`](#JPTOROW)
24. [`JPWRAPROWS`](#JPWRAPROWS)
25. [`JPWRAPCOLS`](#JPWRAPCOLS)
26. [`JPFLATTEN`](#JPFLATTEN)
27. [`JPXLOOKUP`](#JPXLOOKUP)
28. [`JPXMATCH`](#JPXMATCH)
29. [`JPCHOOSE`](#JPCHOOSE)
30. [`JPTEXTBEFORE`](#JPTEXTBEFORE)
31. [`JPTEXTAFTER`](#JPTEXTAFTER)
32. [`JPCONCAT`](#JPCONCAT)
33. [`JPARRAYTOTEXT`](#JPARRAYTOTEXT)
34. [`JPMAP`](#JPMAP)
35. [`JPREDUCE`](#JPREDUCE)
36. [`JPSCAN`](#JPSCAN)
37. [`JPMAKEARRAY`](#JPMAKEARRAY)

Liste des fonctions – aperçu
----------------------------

Fonction

Catégorie

Description

[`JPSEQUENCE`](#JPSEQUENCE)

Matrices · Nombres

Génère une matrice numérique remplie séquentiellement, ligne par ligne. Les valeurs sont renvoyées sous forme de nombres à virgule flottante.

[`JPUNIQUE`](#JPUNIQUE)

Matrices · Valeurs uniques

En mode ligne (byColumn=FALSE), compare des lignes entières et conserve leur première occurrence, ou uniquement les lignes apparaissant une seule fois. En mode colonne (TRUE), effectue cette opération indépendamment dans chaque colonne.

[`JPTEXTSPLIT`](#JPTEXTSPLIT)

Texte · Matrices

Découpe le texte en une matrice. Les délimiteurs de ligne sont appliqués avant les délimiteurs de colonne. Chaque argument délimiteur peut être une chaîne ou une liste de chaînes ; les délimiteurs sont appliqués séquentiellement. Si ignoreEmpty est TRUE, les champs vides ou composés uniquement d'espaces sont supprimés de chaque ligne.

[`JPTEXTJOIN`](#JPTEXTJOIN)

Texte · Concaténation

Réunit les valeurs d'une matrice dans l'ordre ligne par ligne, en insérant le délimiteur entre les valeurs. Si ignoreEmpty est TRUE, les valeurs vides ou composées uniquement d'espaces sont ignorées.

[`JPPERMUTE`](#JPPERMUTE)

Combinatoire · Matrices

Aplatit la matrice source et exclut les cellules vides ou None, puis génère des combinaisons ou des arrangements. mode="C" génère des combinaisons ; mode="P" génère des permutations/arrangements. repeat active la répétition. size définit la longueur de chaque résultat.

[`JPREGEXTEST`](#JPREGEXTEST)

Texte · Expressions régulières

Renvoie TRUE si l'expression régulière trouve au moins une correspondance dans le texte. Renvoie FALSE pour une expression régulière invalide ou une erreur.

[`JPREGEXEXTRACT`](#JPREGEXEXTRACT)

Texte · Expressions régulières

Extrait les correspondances d'une expression régulière. returnMode=0 renvoie le groupe de capture demandé pour l'occurrence spécifiée ; 1 et 2 renvoient toutes les correspondances sous forme de matrice à une colonne. captureGroup=0 sélectionne la correspondance complète. Renvoie une cellule vide en cas d'absence de correspondance ou d'erreur.

[`JPREGEXREPLACE`](#JPREGEXREPLACE)

Texte · Expressions régulières

Remplace les correspondances d'une expression régulière. maxReplacements=0 remplace toutes les occurrences ; une valeur positive limite le nombre de remplacements. Renvoie une chaîne vide en cas d'erreur.

[`JPREGEXSPLIT`](#JPREGEXSPLIT)

Texte · Expressions régulières

Découpe le texte à l'aide d'une expression régulière et renvoie les morceaux sur une seule ligne. maxSplits=0 signifie aucune limite. ignoreEmpty=TRUE supprime les morceaux vides ou composés uniquement d'espaces. Renvoie une cellule vide en cas d'erreur.

[`JPREGEXFIND`](#JPREGEXFIND)

Texte · Expressions régulières

Renvoie la position (base 1) du début de l'occurrence demandée. Renvoie 0 si aucune correspondance n'est trouvée ou en cas d'erreur.

[`JPTRANSPOSE`](#JPTRANSPOSE)

Matrices · Réorganisation

Échange les lignes et les colonnes. Les lignes de longueur inégale sont complétées par des chaînes vides avant la transposition.

[`JPFILTER`](#JPFILTER)

Matrices · Filtrage

Filtre les lignes de la matrice. Pour chaque ligne, seul le premier élément de la ligne include correspondante détermine si elle est conservée (conversion en valeur booléenne Python). Si include a moins de lignes que array, le traitement s'arrête à la dernière ligne de include. Renvoie ifEmpty si aucune ligne n'est conservée.

[`JPSORT`](#JPSORT)

Matrices · Tri

Trie les lignes selon la colonne sélectionnée, ou les colonnes selon la ligne sélectionnée lorsque byCol=TRUE. Les indices commencent à 1. Un sortOrder négatif inverse l'ordre ; les autres valeurs trient par ordre croissant. Les clés sont ordonnées par type : valeurs None, nombres, puis texte (insensible à la casse).

[`JPSORTBY`](#JPSORTBY)

Matrices · Tri

Trie les lignes de array à l'aide de clés externes. La première colonne de byArray fournit une clé par ligne. Si le nombre de clés ne correspond pas au nombre de lignes, la matrice d'origine est renvoyée sous forme rectangulaire.

[`JPVSTACK`](#JPVSTACK)

Matrices · Empilement

Empile verticalement les matrices fournies. Les lignes sont complétées par des chaînes vides afin que toutes les lignes aient la largeur maximale.

[`JPHSTACK`](#JPHSTACK)

Matrices · Empilement

Empile les matrices horizontalement. Si une matrice a moins de lignes que la plus haute, des cellules vides sont insérées pour ses lignes manquantes.

[`JPEXPAND`](#JPEXPAND)

Matrices · Expansion

Étend la matrice jusqu'au nombre de lignes et de colonnes demandé au minimum. Les dimensions existantes ne sont jamais réduites. Les nouvelles cellules sont remplies avec padWith. Une dimension négative renvoie une matrice 1×1 contenant padWith.

[`JPTAKE`](#JPTAKE)

Matrices · Extraction

Prend des lignes et des colonnes. Une valeur positive conserve les premières lignes/colonnes ; une valeur négative conserve les dernières ; zéro conserve toute la dimension. Le résultat est renvoyé sous forme de matrice rectangulaire.

[`JPDROP`](#JPDROP)

Matrices · Extraction

Supprime des lignes et des colonnes. Une valeur positive supprime depuis le début ; une valeur négative supprime depuis la fin ; zéro ne supprime rien.

[`JPCOLS`](#JPCOLS)

Matrices · Sélection

Sélectionne des colonnes selon les numéros fournis. La numérotation commence à 1. Les indices peuvent être passés sous forme de scalaire ou de matrice/liste. Un indice hors limites produit une cellule vide à cet emplacement.

[`JPROWS`](#JPROWS)

Matrices · Sélection

Sélectionne des lignes dans l'ordre des numéros de ligne fournis. La numérotation commence à 1. Les indices hors limites sont ignorés.

[`JPTOCOL`](#JPTOCOL)

Matrices · Conversion

Convertit une matrice en une seule colonne. Par défaut, parcourt ligne par ligne. scanByColumn=TRUE parcourt colonne par colonne. ignore=1 ou 3 supprime les valeurs None et les chaînes vides ; les modes 2 et 3 sont documentés pour les erreurs, mais le code n'implémente pas de détection réelle des cellules d'erreur.

[`JPTOROW`](#JPTOROW)

Matrices · Conversion

Convertit une matrice en une seule ligne. Le parcours se fait ligne par ligne par défaut, ou colonne par colonne si scanByColumn=TRUE. ignore=1 ou 3 supprime les valeurs None et les chaînes vides ; les erreurs ne sont pas explicitement détectées.

[`JPWRAPROWS`](#JPWRAPROWS)

Matrices · Réorganisation

Aplatit la matrice ligne par ligne et répartit les valeurs en lignes de wrapCount éléments. La dernière ligne est complétée avec padWith. Si wrapCount est nul ou négatif, ou si l'entrée est vide, renvoie une cellule contenant padWith.

[`JPWRAPCOLS`](#JPWRAPCOLS)

Matrices · Réorganisation

Aplatit la matrice ligne par ligne et répartit les valeurs en colonnes de wrapCount éléments. Les colonnes incomplètes sont complétées avec padWith.

[`JPFLATTEN`](#JPFLATTEN)

Matrices · Conversion

Aplatit la matrice en une seule colonne. byCol=FALSE parcourt ligne par ligne ; byCol=TRUE parcourt colonne par colonne. Les lignes de longueur inégale sont complétées par des chaînes vides avant le parcours.

[`JPXLOOKUP`](#JPXLOOKUP)

Recherche · Correspondance

Recherche lookupValue dans lookupArray aplatie et renvoie la ligne de même indice de returnArray. La comparaison exacte de texte est insensible à la casse. Les modes approximatifs choisissent le meilleur candidat inférieur ou supérieur comparable. searchMode=-1 inverse le parcours pour la correspondance exacte/joker ; les modes binaires 2 et -2 ne sont pas implémentés comme recherches binaires dans le code.

[`JPXMATCH`](#JPXMATCH)

Recherche · Position

Renvoie la position (base 1) de la valeur recherchée dans la matrice aplatie. Renvoie 0 si aucune correspondance n'est trouvée. Les modes de correspondance et de recherche sont les mêmes que pour JPXLOOKUP.

[`JPCHOOSE`](#JPCHOOSE)

Recherche · Sélection

Sélectionne une valeur dans la séquence values. L'indice commence à 1. Si l'indice est hors limites, renvoie le texte "Err Index" ; en cas d'exception, renvoie "Exception".

[`JPTEXTBEFORE`](#JPTEXTBEFORE)

Texte · Extraction

Renvoie la partie du texte avant l'occurrence du délimiteur demandée. Un instanceNum positif compte depuis le début ; un négatif compte depuis la fin ; zéro renvoie ifNotFound. matchMode=0 est sensible à la casse ; toute autre valeur ignore la casse. Si matchEnd=TRUE et qu'aucun délimiteur n'est trouvé, renvoie le texte entier.

[`JPTEXTAFTER`](#JPTEXTAFTER)

Texte · Extraction

Renvoie la partie du texte après l'occurrence du délimiteur demandée. Un instanceNum positif compte depuis le début ; un négatif compte depuis la fin ; zéro renvoie ifNotFound. matchMode=0 est sensible à la casse ; toute autre valeur ignore la casse. Si matchEnd=TRUE et qu'aucun délimiteur n'est trouvé, renvoie une chaîne vide.

[`JPCONCAT`](#JPCONCAT)

Texte · Concaténation

Concatène toutes les valeurs de la matrice dans l'ordre ligne par ligne sans insérer de délimiteur. Les valeurs None sont ignorées.

[`JPARRAYTOTEXT`](#JPARRAYTOTEXT)

Texte · Conversion

Convertit une matrice en texte. format=0 produit une représentation simplifiée : les colonnes sont séparées par des virgules et les lignes par des points-virgules. format=1 ajoute des accolades, entoure chaque valeur de guillemets et double les guillemets internes.

[`JPMAP`](#JPMAP)

Calcul matriciel · Expressions

Évalue une expression pour chaque élément de la matrice et préserve la forme de la matrice. La variable x représente la valeur courante. Une erreur d'évaluation pour un élément produit une chaîne vide à cette position.

[`JPREDUCE`](#JPREDUCE)

Calcul matriciel · Agrégation

Parcourt les valeurs de la matrice ligne par ligne et met à jour un accumulateur. Les variables disponibles sont acc (valeur accumulée) et x (élément courant). Renvoie l'accumulateur final dans une matrice 1×1 ; une erreur renvoie une cellule vide.

[`JPSCAN`](#JPSCAN)

Calcul matriciel · Parcours intermédiaire

Effectue la même accumulation que JPREDUCE, mais renvoie chaque valeur intermédiaire en préservant la forme d'origine de la matrice. Les variables disponibles sont acc et x. En cas d'erreur, renvoie une matrice 1×1 vide.

[`JPMAKEARRAY`](#JPMAKEARRAY)

Calcul matriciel · Génération

Construit une matrice en évaluant une expression pour chaque paire de coordonnées ligne/colonne. row et col commencent à 1. Les dimensions doivent être positives et le nombre total de cellules ne doit pas dépasser 100 000 ; sinon, renvoie une matrice vide (ou une matrice 1×1 vide si la limite est dépassée).


## JPSEQUENCE
------------------

Matrices · Nombres

### Syntaxe

    JPSEQUENCE(rows, cols, start, step)

### Paramètres

*   **rows** : Nombre de lignes à générer.
*   **cols** : Nombre de colonnes à générer.
*   **start** : Première valeur de la séquence.
*   **step** : Incrément ajouté pour chaque cellule.

### Description

Génère une matrice numérique remplie séquentiellement, ligne par ligne. Les valeurs sont renvoyées sous forme de nombres à virgule flottante.

### Exemple

    =JPSEQUENCE(3, 4, 1, 0.5)

### Comportement / résultat

    1   1.5   2   2.5
    3   3.5   4   4.5
    5   5.5   6   6.5

## JPUNIQUE
----------------

Matrices · Valeurs uniques

### Syntaxe

    JPUNIQUE(range, byColumn, exactlyOnce)

### Paramètres

*   **range** : Plage ou matrice source.
*   **byColumn** : FALSE : déduplique les lignes. TRUE : traite chaque colonne indépendamment.
*   **exactlyOnce** : FALSE : conserve la première occurrence. TRUE : ne conserve que les éléments/lignes apparaissant exactement une fois.

### Description

En mode ligne (byColumn=FALSE), compare des lignes entières et conserve leur première occurrence, ou uniquement les lignes apparaissant une seule fois. En mode colonne (TRUE), effectue cette opération indépendamment dans chaque colonne.

### Exemple

    =JPUNIQUE(A1:A10, FALSE, FALSE)

### Comportement / résultat

    Renvoie une seule occurrence de chaque ligne distincte.

## JPTEXTSPLIT
-------------------

Texte · Matrices

### Syntaxe

    JPTEXTSPLIT(text, colDelim, rowDelim, ignoreEmpty)

### Paramètres

*   **text** : Texte à découper.
*   **colDelim** : Un délimiteur de colonne ou une liste de délimiteurs.
*   **rowDelim** : Un délimiteur de ligne ou une liste ; une valeur vide signifie aucun délimiteur de ligne.
*   **ignoreEmpty** : TRUE pour supprimer les champs vides ou composés uniquement d'espaces.

### Description

Découpe le texte en une matrice. Les délimiteurs de ligne sont appliqués avant les délimiteurs de colonne. Chaque argument délimiteur peut être une chaîne ou une liste de chaînes ; les délimiteurs sont appliqués séquentiellement. Si ignoreEmpty est TRUE, les champs vides ou composés uniquement d'espaces sont supprimés de chaque ligne.

### Exemple

    =JPTEXTSPLIT("a,b,c", ",", "", FALSE)

### Comportement / résultat

    a | b | c

## JPTEXTJOIN
------------------

Texte · Concaténation

### Syntaxe

    JPTEXTJOIN(delimiter, ignoreEmpty, range)

### Paramètres

*   **delimiter** : Texte inséré entre les valeurs.
*   **ignoreEmpty** : TRUE pour ignorer les cellules vides ou composées uniquement d'espaces.
*   **range** : Plage ou matrice à traiter.

### Description

Réunit les valeurs d'une matrice dans l'ordre ligne par ligne, en insérant le délimiteur entre les valeurs. Si ignoreEmpty est TRUE, les valeurs vides ou composées uniquement d'espaces sont ignorées.

### Exemple

    =JPTEXTJOIN(" - ", TRUE, A1:C2)

### Comportement / résultat

    Valeurs de la plage réunies avec « - ».

## JPPERMUTE
-----------------

Combinatoire · Matrices

### Syntaxe

    JPPERMUTE(range, mode, size, repeat)

### Paramètres

*   **range** : Plage ou matrice source, aplatie avant traitement.
*   **mode** : "C" pour les combinaisons ou "P" pour les arrangements/permutations.
*   **size** : Nombre d'éléments dans chaque résultat.
*   **repeat** : TRUE permet la répétition des éléments.

### Description

Aplatit la matrice source et exclut les cellules vides ou None, puis génère des combinaisons ou des arrangements. mode="C" génère des combinaisons ; mode="P" génère des permutations/arrangements. repeat active la répétition. size définit la longueur de chaque résultat.

### Exemple

    =JPPERMUTE(A1:A4, "C", 2, FALSE)

### Comportement / résultat

    Produit les combinaisons de 2 éléments parmi les valeurs non vides.

## JPREGEXTEST
-------------------

Texte · Expressions régulières

### Syntaxe

    JPREGEXTEST(textvalue, pattern, caseSensitive)

### Paramètres

*   **textvalue** : Texte à tester.
*   **pattern** : Expression régulière prise en charge par le module re de Python.
*   **caseSensitive** : TRUE pour une correspondance sensible à la casse ; FALSE pour ignorer la casse.

### Description

Renvoie TRUE si l'expression régulière trouve au moins une correspondance dans le texte. Renvoie FALSE pour une expression régulière invalide ou une erreur.

### Exemple

    =JPREGEXTEST(A1, "^[A-Z]{2}[0-9]+$", TRUE)

### Comportement / résultat

    TRUE si A1 commence par deux lettres majuscules suivies d'un ou plusieurs chiffres.

## JPREGEXEXTRACT
----------------------

Texte · Expressions régulières

### Syntaxe

    JPREGEXEXTRACT(textvalue, pattern, returnMode, occurrence, captureGroup, caseSensitive)

### Paramètres

*   **textvalue** : Texte source.
*   **pattern** : Expression régulière.
*   **returnMode** : 0 : occurrence demandée ; 1 ou 2 : toutes les correspondances dans une colonne.
*   **occurrence** : Numéro de correspondance, à partir de 1 ; utilisé en mode 0.
*   **captureGroup** : Numéro du groupe de capture ; 0 sélectionne la correspondance complète.
*   **caseSensitive** : TRUE est sensible à la casse ; FALSE ignore la casse.

### Description

Extrait les correspondances d'une expression régulière. returnMode=0 renvoie le groupe de capture demandé pour l'occurrence spécifiée ; 1 et 2 renvoient toutes les correspondances sous forme de matrice à une colonne. captureGroup=0 sélectionne la correspondance complète. Renvoie une cellule vide en cas d'absence de correspondance ou d'erreur.

### Exemple

    =JPREGEXEXTRACT(A1, "([A-Z]+)-([0-9]+)", 0, 1, 2, TRUE)

### Comportement / résultat

    Extrait le deuxième groupe capturant de la première correspondance.

## JPREGEXREPLACE
----------------------

Texte · Expressions régulières

### Syntaxe

    JPREGEXREPLACE(textvalue, pattern, replacement, maxReplacements, caseSensitive)

### Paramètres

*   **textvalue** : Texte à modifier.
*   **pattern** : Expression régulière à rechercher.
*   **replacement** : Texte de remplacement ; les références de groupe suivent les règles de re.sub.
*   **maxReplacements** : 0 pour toutes les occurrences ; sinon le nombre maximal de remplacements.
*   **caseSensitive** : TRUE est sensible à la casse ; FALSE ignore la casse.

### Description

Remplace les correspondances d'une expression régulière. maxReplacements=0 remplace toutes les occurrences ; une valeur positive limite le nombre de remplacements. Renvoie une chaîne vide en cas d'erreur.

### Exemple

    =JPREGEXREPLACE(A1, "[0-9]+", "#", 0, TRUE)

### Comportement / résultat

    Remplace chaque séquence de chiffres par #.

## JPREGEXSPLIT
--------------------

Texte · Expressions régulières

### Syntaxe

    JPREGEXSPLIT(textvalue, pattern, maxSplits, caseSensitive, ignoreEmpty)

### Paramètres

*   **textvalue** : Texte à découper.
*   **pattern** : Expression régulière utilisée comme délimiteur.
*   **maxSplits** : 0 pour des découpages illimités ; sinon le nombre maximal de découpages.
*   **caseSensitive** : TRUE est sensible à la casse ; FALSE ignore la casse.
*   **ignoreEmpty** : TRUE pour supprimer les morceaux vides ou composés uniquement d'espaces.

### Description

Découpe le texte à l'aide d'une expression régulière et renvoie les morceaux sur une seule ligne. maxSplits=0 signifie aucune limite. ignoreEmpty=TRUE supprime les morceaux vides ou composés uniquement d'espaces. Renvoie une cellule vide en cas d'erreur.

### Exemple

    =JPREGEXSPLIT(A1, "[,;]+", 0, FALSE, TRUE)

### Comportement / résultat

    Découpe A1 sur une ou plusieurs virgules ou points-virgules.

## JPREGEXFIND
--------------------

Texte · Expressions régulières

### Syntaxe

    JPREGEXFIND(textvalue, pattern, occurrence, caseSensitive)

### Paramètres

*   **textvalue** : Texte à rechercher.
*   **pattern** : Expression régulière.
*   **occurrence** : Numéro de correspondance à trouver, à partir de 1.
*   **caseSensitive** : TRUE est sensible à la casse ; FALSE ignore la casse.

### Description

Renvoie la position (base 1) du début de l'occurrence demandée. Renvoie 0 si aucune correspondance n'est trouvée ou en cas d'erreur.

### Exemple

    =JPREGEXFIND(A1, "[0-9]+", 1, TRUE)

### Comportement / résultat

    Renvoie la position du premier chiffre (ou 0).

## JPTRANSPOSE
--------------------

Matrices · Réorganisation

### Syntaxe

    JPTRANSPOSE(array)

### Paramètres

*   **array** : Matrice à transposer.

### Description

Échange les lignes et les colonnes. Les lignes de longueur inégale sont complétées par des chaînes vides avant la transposition.

### Exemple

    =JPTRANSPOSE(A1:C3)

### Comportement / résultat

    La première colonne devient la première ligne, etc.

## JPFILTER
-----------------

Matrices · Filtrage

### Syntaxe

    JPFILTER(array, include, ifEmpty)

### Paramètres

*   **array** : Matrice à filtrer.
*   **include** : Matrice d'inclusion ; le premier élément de chaque ligne est utilisé comme indicateur.
*   **ifEmpty** : Valeur renvoyée dans une matrice 1×1 si aucune ligne n'est conservée ou si une entrée est vide.

### Description

Filtre les lignes de la matrice. Pour chaque ligne, seul le premier élément de la ligne include correspondante détermine si elle est conservée (conversion en valeur booléenne Python). Si include a moins de lignes que array, le traitement s'arrête à la dernière ligne de include. Renvoie ifEmpty si aucune ligne n'est conservée.

### Exemple

    =JPFILTER(A2:C6, D2:D6, "Aucun résultat")

### Comportement / résultat

    Conserve les lignes dont la cellule correspondante de la colonne D est évaluée comme vraie.

## JPSORT
---------------

Matrices · Tri

### Syntaxe

    JPSORT(array, sortIndex, sortOrder, byCol)

### Paramètres

*   **array** : Matrice à trier.
*   **sortIndex** : Numéro de colonne (ou de ligne si byCol=TRUE), à partir de 1.
*   **sortOrder** : Négatif pour un ordre décroissant ; sinon croissant.
*   **byCol** : TRUE pour trier les colonnes ; FALSE pour trier les lignes.

### Description

Trie les lignes selon la colonne sélectionnée, ou les colonnes selon la ligne sélectionnée lorsque byCol=TRUE. Les indices commencent à 1. Un sortOrder négatif inverse l'ordre ; les autres valeurs trient par ordre croissant. Les clés sont ordonnées par type : valeurs None, nombres, puis texte (insensible à la casse).

### Exemple

    =JPSORT(A2:C6, 2, 1, FALSE)

### Comportement / résultat

    Trie les lignes selon la deuxième colonne, par ordre croissant.

## JPSORTBY
-----------------

Matrices · Tri

### Syntaxe

    JPSORTBY(array, byArray, sortOrder)

### Paramètres

*   **array** : Matrice dont les lignes doivent être triées.
*   **byArray** : Matrice de clés ; le premier élément de chaque ligne est utilisé.
*   **sortOrder** : Négatif pour un ordre décroissant ; sinon croissant.

### Description

Trie les lignes de array à l'aide de clés externes. La première colonne de byArray fournit une clé par ligne. Si le nombre de clés ne correspond pas au nombre de lignes, la matrice d'origine est renvoyée sous forme rectangulaire.

### Exemple

    =JPSORTBY(A2:C6, D2:D6, 1)

### Comportement / résultat

    Trie A2:C6 selon les clés de D2:D6.

## JPVSTACK
-----------------

Matrices · Empilement

### Syntaxe

    JPVSTACK(arrays)

### Paramètres

*   **arrays** : Collection de matrices à empiler verticalement.

### Description

Empile verticalement les matrices fournies. Les lignes sont complétées par des chaînes vides afin que toutes les lignes aient la largeur maximale.

### Exemple

    =JPVSTACK(A1:B2, D1:E3)

### Comportement / résultat

    Place la deuxième matrice sous la première.

## JPHSTACK
-----------------

Matrices · Empilement

### Syntaxe

    JPHSTACK(arrays)

### Paramètres

*   **arrays** : Collection de matrices à placer côte à côte.

### Description

Empile les matrices horizontalement. Si une matrice a moins de lignes que la plus haute, des cellules vides sont insérées pour ses lignes manquantes.

### Exemple

    =JPHSTACK(A1:B3, D1:E2)

### Comportement / résultat

    Place la deuxième matrice à droite de la première.

## JPEXPAND
-----------------

Matrices · Expansion

### Syntaxe

    JPEXPAND(array, rows, cols, padWith)

### Paramètres

*   **array** : Matrice à étendre.
*   **rows** : Nombre minimal de lignes demandé.
*   **cols** : Nombre minimal de colonnes demandé.
*   **padWith** : Valeur utilisée pour remplir les nouvelles cellules.

### Description

Étend la matrice jusqu'au nombre de lignes et de colonnes demandé au minimum. Les dimensions existantes ne sont jamais réduites. Les nouvelles cellules sont remplies avec padWith. Une dimension négative renvoie une matrice 1×1 contenant padWith.

### Exemple

    =JPEXPAND(A1:B2, 4, 3, 0)

### Comportement / résultat

    Garantit au moins 4 lignes et 3 colonnes, en remplissant les nouvelles cellules avec 0.

## JPTAKE
---------------

Matrices · Extraction

### Syntaxe

    JPTAKE(array, rows, cols)

### Paramètres

*   **array** : Matrice source.
*   **rows** : Lignes à conserver : positif depuis le début, négatif depuis la fin, zéro pour toutes.
*   **cols** : Colonnes à conserver : positif depuis le début, négatif depuis la fin, zéro pour toutes.

### Description

Prend des lignes et des colonnes. Une valeur positive conserve les premières lignes/colonnes ; une valeur négative conserve les dernières ; zéro conserve toute la dimension. Le résultat est renvoyé sous forme de matrice rectangulaire.

### Exemple

    =JPTAKE(A1:D10, 3, -2)

### Comportement / résultat

    Conserve les trois premières lignes et les deux dernières colonnes.

## JPDROP
---------------

Matrices · Extraction

### Syntaxe

    JPDROP(array, rows, cols)

### Paramètres

*   **array** : Matrice source.
*   **rows** : Lignes à supprimer : positif depuis le début, négatif depuis la fin.
*   **cols** : Colonnes à supprimer : positif depuis le début, négatif depuis la fin.

### Description

Supprime des lignes et des colonnes. Une valeur positive supprime depuis le début ; une valeur négative supprime depuis la fin ; zéro ne supprime rien.

### Exemple

    =JPDROP(A1:D10, 2, 1)

### Comportement / résultat

    Supprime les deux premières lignes et la première colonne.

## JPCOLS
---------------

Matrices · Sélection

### Syntaxe

    JPCOLS(array, colNumbers)

### Paramètres

*   **array** : Matrice source.
*   **colNumbers** : Numéros de colonne à sélectionner, à partir de 1.

### Description

Sélectionne des colonnes selon les numéros fournis. La numérotation commence à 1. Les indices peuvent être passés sous forme de scalaire ou de matrice/liste. Un indice hors limites produit une cellule vide à cet emplacement.

### Exemple

    =JPCOLS(A1:D5, {1;3;4})

### Comportement / résultat

    Renvoie les colonnes 1, 3 et 4 dans cet ordre.

## JPROWS
---------------

Matrices · Sélection

### Syntaxe

    JPROWS(array, rowNumbers)

### Paramètres

*   **array** : Matrice source.
*   **rowNumbers** : Numéros de ligne à sélectionner, à partir de 1.

### Description

Sélectionne des lignes dans l'ordre des numéros de ligne fournis. La numérotation commence à 1. Les indices hors limites sont ignorés.

### Exemple

    =JPROWS(A1:D10, {3;1;5})

### Comportement / résultat

    Renvoie les lignes 3, 1 puis 5.

## JPTOCOL
----------------

Matrices · Conversion

### Syntaxe

    JPTOCOL(array, ignore, scanByColumn)

### Paramètres

*   **array** : Matrice à convertir.
*   **ignore** : 0 : tout conserver ; 1 : ignorer les blancs ; 2 : ignorer les erreurs (non explicitement détectées par le code) ; 3 : blancs et erreurs.
*   **scanByColumn** : TRUE pour parcourir colonne par colonne ; FALSE pour parcourir ligne par ligne.

### Description

Convertit une matrice en une seule colonne. Par défaut, parcourt ligne par ligne. scanByColumn=TRUE parcourt colonne par colonne. ignore=1 ou 3 supprime les valeurs None et les chaînes vides ; les modes 2 et 3 sont documentés pour les erreurs, mais le code n'implémente pas de détection réelle des cellules d'erreur.

### Exemple

    =JPTOCOL(A1:C3, 1, FALSE)

### Comportement / résultat

    Renvoie les valeurs non vides dans une colonne, ligne par ligne.

## JPTOROW
----------------

Matrices · Conversion

### Syntaxe

    JPTOROW(array, ignore, scanByColumn)

### Paramètres

*   **array** : Matrice à convertir.
*   **ignore** : 0 : tout conserver ; 1 : ignorer les blancs ; 2 : ignorer les erreurs (sans détection explicite) ; 3 : blancs et erreurs.
*   **scanByColumn** : TRUE pour parcourir colonne par colonne.

### Description

Convertit une matrice en une seule ligne. Le parcours se fait ligne par ligne par défaut, ou colonne par colonne si scanByColumn=TRUE. ignore=1 ou 3 supprime les valeurs None et les chaînes vides ; les erreurs ne sont pas explicitement détectées.

### Exemple

    =JPTOROW(A1:C3, 0, TRUE)

### Comportement / résultat

    Renvoie toutes les valeurs sur une ligne, en lisant chaque colonne successivement.

## JPWRAPROWS
-------------------

Matrices · Réorganisation

### Syntaxe

    JPWRAPROWS(array, wrapCount, padWith)

### Paramètres

*   **array** : Matrice source.
*   **wrapCount** : Nombre d'éléments par ligne.
*   **padWith** : Valeur de remplissage pour la dernière ligne.

### Description

Aplatit la matrice ligne par ligne et répartit les valeurs en lignes de wrapCount éléments. La dernière ligne est complétée avec padWith. Si wrapCount est nul ou négatif, ou si l'entrée est vide, renvoie une cellule contenant padWith.

### Exemple

    =JPWRAPROWS(A1:A7, 3, "-")

### Comportement / résultat

    Répartit les sept valeurs en lignes de trois éléments ; la dernière est complétée par « - ».

## JPWRAPCOLS
-------------------

Matrices · Réorganisation

### Syntaxe

    JPWRAPCOLS(array, wrapCount, padWith)

### Paramètres

*   **array** : Matrice source.
*   **wrapCount** : Nombre d'éléments par colonne.
*   **padWith** : Valeur de remplissage pour la dernière colonne.

### Description

Aplatit la matrice ligne par ligne et répartit les valeurs en colonnes de wrapCount éléments. Les colonnes incomplètes sont complétées avec padWith.

### Exemple

    =JPWRAPCOLS(A1:A7, 3, "-")

### Comportement / résultat

    Répartit les valeurs en colonnes de trois éléments.

## JPFLATTEN
------------------

Matrices · Conversion

### Syntaxe

    JPFLATTEN(array, byCol)

### Paramètres

*   **array** : Matrice source.
*   **byCol** : TRUE pour parcourir colonne par colonne ; FALSE pour parcourir ligne par ligne.

### Description

Aplatit la matrice en une seule colonne. byCol=FALSE parcourt ligne par ligne ; byCol=TRUE parcourt colonne par colonne. Les lignes de longueur inégale sont complétées par des chaînes vides avant le parcours.

### Exemple

    =JPFLATTEN(A1:C3, TRUE)

### Comportement / résultat

    Renvoie toutes les cellules dans une colonne, colonne par colonne.

## JPXLOOKUP
------------------

Recherche · Correspondance

### Syntaxe

    JPXLOOKUP(lookupValue, lookupArray, returnArray, ifNotFound, matchMode, searchMode)

### Paramètres

*   **lookupValue** : Valeur à rechercher.
*   **lookupArray** : Matrice de recherche, aplatie ligne par ligne.
*   **returnArray** : Matrice dont la ligne de même indice est renvoyée.
*   **ifNotFound** : Valeur renvoyée si aucune correspondance n'est trouvée ou si l'indice est absent de returnArray.
*   **matchMode** : 0 : exact ; -1 : exact ou meilleur candidat inférieur ; 1 : exact ou meilleur candidat supérieur ; 2 : caractères génériques \* et ?.
*   **searchMode** : 1 : du premier au dernier ; -1 : du dernier au premier pour les modes exact/générique. Les valeurs 2 et -2 n'effectuent pas de recherche binaire.

### Description

Recherche lookupValue dans lookupArray aplatie et renvoie la ligne de même indice de returnArray. La comparaison exacte de texte est insensible à la casse. Les modes approximatifs choisissent le meilleur candidat inférieur ou supérieur comparable. searchMode=-1 inverse le parcours pour la correspondance exacte/joker ; les modes binaires 2 et -2 ne sont pas implémentés comme recherches binaires dans le code.

### Exemple

    =JPXLOOKUP("Paul", A2:A10, B2:D10, "Absent", 0, 1)

### Comportement / résultat

    Recherche « Paul » dans A2:A10 et renvoie la ligne correspondante de B2:D10.

## JPXMATCH
-----------------

Recherche · Position

### Syntaxe

    JPXMATCH(lookupValue, lookupArray, matchMode, searchMode)

### Paramètres

*   **lookupValue** : Valeur à rechercher.
*   **lookupArray** : Matrice de recherche, aplatie ligne par ligne.
*   **matchMode** : 0 : exact ; -1 : meilleur candidat inférieur ; 1 : meilleur candidat supérieur ; 2 : caractères génériques \* et ?.
*   **searchMode** : 1 : du premier au dernier ; -1 : du dernier au premier pour exact/générique. 2 et -2 ne déclenchent pas de recherche binaire.

### Description

Renvoie la position (base 1) de la valeur recherchée dans la matrice aplatie. Renvoie 0 si aucune correspondance n'est trouvée. Les modes de correspondance et de recherche sont les mêmes que pour JPXLOOKUP.

### Exemple

    =JPXMATCH("Paul", A2:A10, 0, 1)

### Comportement / résultat

    Renvoie la position de « Paul » dans la plage aplatie, ou 0.

## JPCHOOSE
-----------------

Recherche · Sélection

### Syntaxe

    JPCHOOSE(indexNum, values)

### Paramètres

*   **indexNum** : Indice de la valeur à renvoyer, à partir de 1.
*   **values** : Séquence de valeurs parmi lesquelles choisir.

### Description

Sélectionne une valeur dans la séquence values. L'indice commence à 1. Si l'indice est hors limites, renvoie le texte "Err Index" ; en cas d'exception, renvoie "Exception".

### Exemple

    =JPCHOOSE(2, A1:C1)

### Comportement / résultat

    Renvoie le deuxième élément de la séquence fournie.

## JPTEXTBEFORE
---------------------

Texte · Extraction

### Syntaxe

    JPTEXTBEFORE(textvalue, delimiter, instanceNum, matchMode, matchEnd, ifNotFound)

### Paramètres

*   **textvalue** : Texte source.
*   **delimiter** : Délimiteur littéral à trouver.
*   **instanceNum** : Occurrence : positif depuis le début, négatif depuis la fin ; zéro est invalide.
*   **matchMode** : 0 : sensible à la casse ; toute autre valeur : insensible à la casse.
*   **matchEnd** : TRUE pour traiter la fin du texte comme une correspondance lorsque le délimiteur est absent.
*   **ifNotFound** : Valeur renvoyée si le délimiteur/l'occurrence est manquant ou en cas d'erreur.

### Description

Renvoie la partie du texte avant l'occurrence du délimiteur demandée. Un instanceNum positif compte depuis le début ; un négatif compte depuis la fin ; zéro renvoie ifNotFound. matchMode=0 est sensible à la casse ; toute autre valeur ignore la casse. Si matchEnd=TRUE et qu'aucun délimiteur n'est trouvé, renvoie le texte entier.

### Exemple

    =JPTEXTBEFORE("alpha-beta-gamma", "-", -1, 0, FALSE, "N/A")

### Comportement / résultat

    Renvoie « alpha-beta ».

## JPTEXTAFTER
--------------------

Texte · Extraction

### Syntaxe

    JPTEXTAFTER(textvalue, delimiter, instanceNum, matchMode, matchEnd, ifNotFound)

### Paramètres

*   **textvalue** : Texte source.
*   **delimiter** : Délimiteur littéral à trouver.
*   **instanceNum** : Occurrence : positif depuis le début, négatif depuis la fin ; zéro est invalide.
*   **matchMode** : 0 : sensible à la casse ; toute autre valeur : insensible à la casse.
*   **matchEnd** : TRUE pour activer le comportement spécial lorsque le délimiteur est absent.
*   **ifNotFound** : Valeur renvoyée si le délimiteur/l'occurrence est manquant ou en cas d'erreur.

### Description

Renvoie la partie du texte après l'occurrence du délimiteur demandée. Un instanceNum positif compte depuis le début ; un négatif compte depuis la fin ; zéro renvoie ifNotFound. matchMode=0 est sensible à la casse ; toute autre valeur ignore la casse. Si matchEnd=TRUE et qu'aucun délimiteur n'est trouvé, renvoie une chaîne vide.

### Exemple

    =JPTEXTAFTER("alpha-beta-gamma", "-", -1, 0, FALSE, "N/A")

### Comportement / résultat

    Renvoie « gamma ».

## JPCONCAT
-----------------

Texte · Concaténation

### Syntaxe

    JPCONCAT(array)

### Paramètres

*   **array** : Matrice de valeurs à concaténer.

### Description

Concatène toutes les valeurs de la matrice dans l'ordre ligne par ligne sans insérer de délimiteur. Les valeurs None sont ignorées.

### Exemple

    =JPCONCAT(A1:C2)

### Comportement / résultat

    Renvoie une seule chaîne contenant les valeurs successives.

## JPARRAYTOTEXT
----------------------

Texte · Conversion

### Syntaxe

    JPARRAYTOTEXT(array, format)

### Paramètres

*   **array** : Matrice à convertir.
*   **format** : 0 : format simplifié ; 1 : format avec accolades et valeurs entre guillemets.

### Description

Convertit une matrice en texte. format=0 produit une représentation simplifiée : les colonnes sont séparées par des virgules et les lignes par des points-virgules. format=1 ajoute des accolades, entoure chaque valeur de guillemets et double les guillemets internes.

### Exemple

    =JPARRAYTOTEXT(A1:B2, 1)

### Comportement / résultat

    Produit une chaîne de type {"A","B";"C","D"}.

## JPMAP
--------------

Calcul matriciel · Expressions

### Syntaxe

    JPMAP(array, expression)

### Paramètres

*   **array** : Matrice à traiter.
*   **expression** : Expression Python limitée aux opérations et fonctions autorisées ; x est l'élément courant.

### Description

Évalue une expression pour chaque élément de la matrice et préserve la forme de la matrice. La variable x représente la valeur courante. Une erreur d'évaluation pour un élément produit une chaîne vide à cette position.

### Exemple

    =JPMAP(A1:C3, "x * 2")

### Comportement / résultat

    Multiplie chaque cellule par 2.

🧩 35. `JPREDUCE`
-----------------

Calcul matriciel · Agrégation

### Syntaxe

    JPREDUCE(initialValue, array, expression)

### Paramètres

*   **initialValue** : Valeur initiale de l'accumulateur.
*   **array** : Matrice dont les éléments sont parcourus ligne par ligne.
*   **expression** : Expression évaluée à chaque étape ; acc et x sont disponibles.

### Description

Parcourt les valeurs de la matrice ligne par ligne et met à jour un accumulateur. Les variables disponibles sont acc (valeur accumulée) et x (élément courant). Renvoie l'accumulateur final dans une matrice 1×1 ; une erreur renvoie une cellule vide.

### Exemple

    =JPREDUCE(0, A1:A5, "acc + x")

### Comportement / résultat

    Calcule la somme des valeurs de A1:A5.

🧩 36. `JPSCAN`
---------------

Calcul matriciel · Parcours intermédiaire

### Syntaxe

    JPSCAN(initialValue, array, expression)

### Paramètres

*   **initialValue** : Valeur initiale de l'accumulateur.
*   **array** : Matrice à parcourir.
*   **expression** : Expression évaluée à chaque étape ; acc et x sont disponibles.

### Description

Effectue la même accumulation que JPREDUCE, mais renvoie chaque valeur intermédiaire en préservant la forme d'origine de la matrice. Les variables disponibles sont acc et x. En cas d'erreur, renvoie une matrice 1×1 vide.

### Exemple

    =JPSCAN(0, A1:A5, "acc + x")

### Comportement / résultat

    Renvoie les sommes cumulées après chaque élément.

## JPMAKEARRAY
--------------------

Calcul matriciel · Génération

### Syntaxe

    JPMAKEARRAY(rows, cols, expression)

### Paramètres

*   **rows** : Nombre de lignes ; doit être positif.
*   **cols** : Nombre de colonnes ; doit être positif.
*   **expression** : Expression évaluée pour chaque cellule ; les variables row et col sont disponibles et commencent à 1.

### Description

Construit une matrice en évaluant une expression pour chaque paire de coordonnées ligne/colonne. row et col commencent à 1. Les dimensions doivent être positives et le nombre total de cellules ne doit pas dépasser 100 000 ; sinon, renvoie une matrice vide (ou une matrice 1×1 vide si la limite est dépassée).

### Exemple

    =JPMAKEARRAY(3, 4, "row * col")

### Comportement / résultat

    Produit une matrice 3×4 contenant le produit du numéro de ligne par le numéro de colonne.

🧩 38. `JPISOMITTED`
--------------------

Arguments · Contrôle

### Syntaxe

    JPISOMITTED(argumentValue, isProvided)

### Paramètres

*   **argumentValue** : Valeur de l'argument vérifié ; non inspectée par l'implémentation.
*   **isProvided** : Indicateur booléen : FALSE signifie que l'argument est considéré comme omis.

### Description

Renvoie TRUE lorsque isProvided est faux, et FALSE lorsqu'il est vrai. Le code n'inspecte pas directement argumentValue : ce second paramètre est présent dans la signature UNO, mais seul isProvided détermine le résultat.

### Exemple

    =JPISOMITTED(A1, FALSE)

### Comportement / résultat

    Renvoie TRUE, car isProvided vaut FALSE.

Fin de la documentation — fonctions décrites conformément au code source fourni.JpFuncs : OpenOffice - LibreOffice Calc Extension
==================================================================

JpFuncs ajoute matrix, texte, recherche, combinatoire et fonctions de calcul basées sur l'expression à OpenOffice - LibreOffice Calc. Les fonctions sont appelées à partir de cellules comme les formules Calc standard.

Les noms de fonctions et l'ordre des arguments suivent les méthodes UNO et les tables FUNCTION\ PARAMETERS. Les paramètres ne sont pas considérés comme facultatifs : le fichier Python expose les signatures à caractère fixe.

* * *

Liste des fonctions
--------------------

1.  [`JPSEQUENCE`](#JPSEQUENCE)
2.  [`JPUNIQUE`](#JPUNIQUE)
3.  [`JPTEXTSPLIT`](#JPTEXTSPLIT)
4.  [`JPTEXTJOIN`](#JPTEXTJOIN)
5.  [`JPPERMUTE`](#JPPERMUTE)
6.  [`JPREGEXTEST`](#JPREGEXTEST)
7.  [`JPREGEXEXTRACT`](#JPREGEXEXTRACT)
8.  [`JPREGEXREPLACE`](#JPREGEXREPLACE)
9.  [`JPREGEXSPLIT`](#JPREGEXSPLIT)
10.  [`JPREGEXFIND`](#JPREGEXFIND)
11.  [`JPTRANSPOSE`](#JPTRANSPOSE)
12.  [`JPFILTER`](#JPFILTER)
13.  [`JPSORT`](#JPSORT)
14.  [`JPSORTBY`](#JPSORTBY)
15.  [`JPVSTACK`](#JPVSTACK)
16.  [`JPHSTACK`](#JPHSTACK)
17.  [`JPEXPAND`](#JPEXPAND)
18.  [`JPTAKE`](#JPTAKE)
19.  [`JPDROP`](#JPDROP)
20.  [`JPCOLS`](#JPCOLS)
21.  [`JPROWS`](#JPROWS)
22.  [`JPTOCOL`](#JPTOCOL)
23.  [`JPTOROW`](#JPTOROW)
24.  [`JPWRAPROWS`](#JPWRAPROWS)
25.  [`JPWRAPCOLS`](#JPWRAPCOLS)
26.  [`JPFLATTEN`](#JPFLATTEN)
27.  [`JPXLOOKUP`](#JPXLOOKUP)
28.  [`JPXMATCH`](#JPXMATCH)
29.  [`JPCHOOSE`](#JPCHOOSE)
30.  [`JPTEXTBEFORE`](#JPTEXTBEFORE)
31.  [`JPTEXTAFTER`](#JPTEXTAFTER)
32.  [`JPCONCAT`](#JPCONCAT)
33.  [`JPARRAYTOTEXT`](#JPARRAYTOTEXT)
34.  [`JPMAP`](#JPMAP)
35.  [`JPREDUCE`](#JPREDUCE)
36.  [`JPSCAN`](#JPSCAN)
37.  [`JPMAKEARRAY`](#JPMAKEARRAY)

Liste des fonctions – aperçu
--------------------------

Fonction

Catégorie

Description

[`JPSEQUENCE`](#JPSEQUENCE)

Tableaux · Nombres

Générer une matrice numérique remplie séquentiellement, rang par rang. Les valeurs sont retournées en nombres flottants.

[`JPUNIQUE`](#JPUNIQUE)

Tableaux · Valeurs uniques

En mode ligne (parColumn=FALSE), compare les lignes entières et garde leur première occurrence, ou seulement les lignes apparaissant une fois. En mode colonne (TRUE), effectue cette opération indépendamment dans chaque colonne.

[`JPTEXTSPLIT`](#JPTEXTSPLIT)

Texte · Tableaux

Sépare le texte dans un tableau. Les délimiteurs de lignes sont appliqués avant les délimiteurs de colonnes. Chaque argument délimiteur peut être une chaîne ou une liste de chaînes; les délimiteurs sont appliqués séquentiellement. Si ignoreEmpty est TRUE, les champs vides ou blancs seulement sont supprimés de chaque ligne.

[`JPTEXTJOIN`](#JPTEXTJOIN)

Texte · Concaténation

Joindre les valeurs d'un tableau dans l'ordre rang-major, en insérant le délimiteur entre les valeurs. Si ignorerEmpty est TRUE, les valeurs vides ou blanc-espace seulement sont ignorées.

[`JPPERMUTE`](#JPPERMUTE)

Combinaisons · Tableaux

Plante le tableau source et exclut les cellules à chaîne vide ou aucune, puis génère des combinaisons ou des arrangements. modeC" génère des combinaisons; modeP" génère des permutations/arrangements. répéter permet de répéter. taille fixe la longueur de chaque résultat.

[`JPREGEXTEST`](#JPREGEXTEST)

Texte · Expressions réglementaires

Retourne TRUE si l'expression régulière trouve au moins une correspondance dans le texte. Retourne FALSE pour une expression régulière invalide ou une erreur.

[`JPREGEXEXTRACT`](#JPREGEXEXTRACT)

Texte · Expressions réglementaires

Extrait des allumettes d'expression régulière. returnMode=0 retourne le groupe de capture demandé pour l'événement spécifié; 1 et 2 retourne toutes les correspondances en tant que tableau d'une colonne. captureGroup=0 sélectionne la correspondance complète. Renvoie une cellule vide lorsqu'il n'y a pas de correspondance ou d'erreur.

[`JPREGEXREPLACE`](#JPREGEXREPLACE)

Texte · Expressions réglementaires

Remplace les allumettes à expression régulière. maxRemplacements=0 remplace tous les événements; une valeur positive limite le nombre de remplacements. Retourne une chaîne vide en cas d'erreur.

[`JPREGEXSPLIT`](#JPREGEXSPLIT)

Texte · Expressions réglementaires

Sépare le texte en utilisant une expression régulière et renvoie les pièces en une seule ligne. maxSplits=0 signifie aucune limite. ignoreEmpty=TRUE supprime les pièces vides ou blanches. Renvoie une cellule vide en cas d'erreur.

[`JPREGEXFIND`](#JPREGEXFIND)

Texte · Expressions réglementaires

Renvoie la position 1 du début de l'événement demandé. Renvoie 0 si aucune correspondance n'est trouvée ou si une erreur survient.

[`JPTRANSPOSE`](#JPTRANSPOSE)

Tableaux · Réorganisation

Échanger les lignes et les colonnes. Les lignes de longueur inégale sont rembourrées avec des chaînes vides avant la transposition.

[`JPFILTER`](#JPFILTER)

Tableaux · Filtrage

Filtre les lignes de tableau. Pour chaque ligne, seul le premier élément de la ligne correspondante inclut détermine si elle est conservée (conversion de valeur-vérité Python). Si include a moins de lignes que le tableau, le traitement s'arrête à la dernière ligne include. Retourne ifEmpty si aucune ligne n'est conservée.

[`JPSORT`](#JPSORT)

Tableaux · Tri

Trie les lignes par la colonne sélectionnée, ou les colonnes par la ligne sélectionnée lorsque parCol=TRUE. Les indices commencent à 1. Un ordre négatif inverse l'ordre; d'autres valeurs trient ascendant. Les clés sont classées par type : Aucune valeur, nombres, puis texte (insensible au cas par cas).

[`JPSORTBY`](#JPSORTBY)

Tableaux · Tri

Trie les lignes dans le tableau en utilisant des clés externes. La première colonne de byArray fournit une clé par rangée. Si le nombre de touches ne correspond pas au nombre de lignes, le tableau original est retourné sous forme rectangulaire.

[`JPVSTACK`](#JPVSTACK)

Tableaux · Écaillage

Empile les tableaux fournis verticalement. Les lignes sont rembourrées avec des chaînes vides afin que toutes les lignes aient la largeur maximale.

[`JPHSTACK`](#JPHSTACK)

Tableaux · Écaillage

Des piles horizontales. Si un tableau a moins de lignes que la plus haute, des cellules vides sont insérées pour ses lignes manquantes.

[`JPEXPAND`](#JPEXPAND)

Tableaux · Extension

Élargit le tableau au moins au nombre demandé de lignes et de colonnes. Les dimensions existantes ne sont jamais réduites. De nouvelles cellules sont remplies de padWith. Une dimension négative renvoie un tableau 1×1 contenant padWith.

[`JPTAKE`](#JPTAKE)

Tableaux · Extraction

Prend des lignes et des colonnes. Une valeur positive garde les premières lignes/colonnes ; une valeur négative garde la dernière ; zéro garde toute la dimension. Le résultat est retourné sous forme de tableau rectangulaire.

[`JPDROP`](#JPDROP)

Tableaux · Extraction

Déposer les lignes et les colonnes. Une valeur positive supprime du début; une valeur négative supprime de la fin; zéro ne supprime rien.

[`JPCOLS`](#JPCOLS)

Tableaux · Sélection

Sélectionne les colonnes par leurs numéros fournis. La numérotation commence à 1. Les index peuvent être passés en scalaire ou en tableau/liste. Un indice hors gamme produit une cellule vide à cette position.

[`JPROWS`](#JPROWS)

Tableaux · Sélection

Sélectionne les lignes dans l'ordre des numéros de lignes fournis. La numérotation commence à 1. Les indices hors gamme sont ignorés.

[`JPTOCOL`](#JPTOCOL)

Tableaux · Conversion

Convertit un tableau en une seule colonne. Par défaut, scanne ligne par ligne. scanByColumn=TRUE scanne colonne par colonne. ignore=1 ou 3 supprime Aucune valeur et aucune chaîne vide; les modes 2 et 3 sont documentés pour les erreurs, mais le code n'implémente pas la détection réelle de cellules d'erreur.

[`JPTOROW`](#JPTOROW)

Tableaux · Conversion

Convertit un tableau en une seule ligne. La numérisation est ligne par ligne par défaut, ou colonne par colonne si scanByColumn=TRUE. ignore=1 ou 3 supprime Aucune valeur et aucune chaîne vide; les erreurs ne sont pas explicitement détectées.

[`JPWRAPROWS`](#JPWRAPROWS)

Tableaux · Réorganisation

Plante la ligne de tableau par ligne et enveloppe les valeurs en lignes d'éléments willCount. La dernière rangée est rembourrée avec padWith. Si willCount est nul ou négatif, ou si l'entrée est vide, retourne une cellule contenant padWith.

[`JPWRAPCOLS`](#JPWRAPCOLS)

Tableaux · Réorganisation

Aplatit la ligne de tableau par ligne et enveloppe les valeurs en colonnes d'éléments willCount. Les colonnes incomplètes sont rembourrées avec padWith.

[`JPFLATTEN`](#JPFLATTEN)

Tableaux · Conversion

Aplatir le tableau en une seule colonne. byCol=FALSE scanne ligne par ligne; byCol=TRUE scanne colonne par colonne. Les lignes inégales sont rembourrées avec des chaînes vides avant la numérisation.

[`JPXLOOKUP`](#JPXLOOKUP)

Recherche · Comparaison

Looks upValue dans le lookup aplatiArray et retourne la même ligne d'index de retourArray. La comparaison exacte du texte est insensible aux cas. Les modes approximatifs choisissent le meilleur candidat comparable inférieur ou supérieur. searchMode=-1 inverse le scan pour la correspondance exacte/wildcard ; les modes binaires 2 et -2 ne sont pas implémentés comme des recherches binaires dans le code.

[`JPXMATCH`](#JPXMATCH)

Recherche · Position

Renvoie la position 1 de la valeur de recherche dans le tableau aplati. Renvoie 0 si aucune correspondance n'est trouvée. Les modes de correspondance et de recherche sont les mêmes que pour JPXLOOKUP.

[`JPCHOOSE`](#JPCHOOSE)

Recherche · Sélection

Sélectionne une valeur dans la séquence de valeurs. L'indice commence à 1. Si l'index est hors de portée, retourne le texte "Err Index" ; sur exception, retourne "Exception".

[`JPTEXTBEFORE`](#JPTEXTBEFORE)

Texte · Extraction

Renvoie la partie du texte avant l'occurrence de délimiteur demandée. instance positiveNum compte depuis le début; nombres négatifs depuis la fin; zéro retourne siNotFound. matchMode=0 est sensible à la casse ; toute autre valeur ignore la casse. Si matchEnd=TRUE et qu'aucun délimiteur n'est trouvé, retourne le texte entier.

[`JPTEXTAFTER`](#JPTEXTAFTER)

Texte · Extraction

Renvoie la partie du texte après l'événement délimiteur demandé. instance positiveNum compte depuis le début; nombres négatifs depuis la fin; zéro retourne siNotFound. matchMode=0 est sensible à la casse ; toute autre valeur ignore la casse. Si matchEnd=TRUE et qu'aucun délimiteur n'est trouvé, retourne une chaîne vide.

[`JPCONCAT`](#JPCONCAT)

Texte · Concaténation

Concaténer toutes les valeurs de tableau dans l'ordre rang-major sans insérer un délimiteur. Aucune valeur n'est dépassée.

[`JPARRAYTOTEXT`](#JPARRAYTOTEXT)

Texte · Conversion

Convertit un tableau en texte. format=0 produit une représentation simplifiée : les colonnes sont séparées par des virgules et les lignes sont séparées par des points-virgules. format=1 ajoute des bretelles, entoure chaque valeur avec des guillemets et double les guillemets intégrés.

[`JPMAP`](#JPMAP)

Calcul de la représentation · Expressions

Évaluer une expression pour chaque élément de tableau et préserver la forme du tableau. La variable x représente la valeur courante. Une erreur d'évaluation pour un élément produit une chaîne vide à cette position.

[`JPREDUCE`](#JPREDUCE)

Calcul de la répartition · Agrégation

Scanne les valeurs de tableau ligne par ligne et met à jour un accumulateur. Les variables disponibles sont acc (valeur cumulée) et x (élément courant). Renvoie l'accumulateur final dans un tableau 1×1 ; une erreur renvoie une cellule vide.

[`JPSCAN`](#JPSCAN)

Calcul de la représentation · Analyse intermédiaire

Effectue la même accumulation que JPREDUCE, mais retourne chaque valeur intermédiaire tout en préservant la forme du tableau d'origine. Les variables disponibles sont acc et x. En cas d'erreur, retourne un tableau 1×1 vide.

[`JPMAKEARRAY`](#JPMAKEARRAY)

Calcul de la répartition · Génération

Construit un tableau en évaluant une expression pour chaque paire de coordonnées ligne/colonne. ligne et col commencent à 1. Les dimensions doivent être positives et le nombre total de cellules ne doit pas dépasser 100 000; sinon, il renvoie un tableau vide (ou un tableau blanc 1×1 si la limite est dépassée).


## JPSEQUENCE
------------------

Tableaux · Nombres

### Syntaxe

    JPSEQUENCE(rows, cols, start, step)

### Paramètres

*   **rows**: Nombre de lignes à générer.
*   **cols**: Nombre de colonnes à générer.
*   **start** : Première valeur dans la séquence.
*   **étape**: Augmentation ajoutée pour chaque cellule.

### Description

Générer une matrice numérique remplie séquentiellement, rang par rang. Les valeurs sont retournées en nombres flottants.

### Exemple

    =JPSEQUENCE(3, 4, 1, 0.5)

### Comportement / résultat

    1   1.5   2   2.5
    3   3.5   4   4.5
    5   5.5   6   6.5

## JPUNIQUE
----------------

Tableaux · Valeurs uniques

### Syntaxe

    JPUNIQUE(range, byColumn, exactlyOnce)

### Paramètres

*   **range**: Plage de sources ou tableau.
*   **parColumn**: FALSE: lignes dupliquées. TRUE: traiter chaque colonne indépendamment.
*   **exactement**: FALSE: gardez le premier événement. TRUE: ne garder que les éléments/lignes qui se produisent exactement une fois.

### Description

En mode ligne (parColumn=FALSE), compare les lignes entières et garde leur première occurrence, ou seulement les lignes apparaissant une fois. En mode colonne (TRUE), effectue cette opération indépendamment dans chaque colonne.

### Exemple

    =JPUNIQUE(A1:A10, FALSE, FALSE)

### Comportement / résultat

    Retourne une seule occurrence de chaque ligne distincte.

## JPTEXTSPLIT
-------------------

Texte · Tableaux

### Syntaxe

    JPTEXTSPLIT(text, colDelim, rowDelim, ignoreEmpty)

### Paramètres

*   **texte**: texte à diviser.
*   **colDelim**: Délimiteur de colonne ou liste de délimiteurs.
*   **rowDelim**: Un délimiteur de lignes ou une liste; une valeur vide signifie aucun délimiteur de lignes.
*   **ignoreEmpty**: TRUE pour supprimer les champs vides ou blancs.

### Description

Sépare le texte dans un tableau. Les délimiteurs de lignes sont appliqués avant les délimiteurs de colonnes. Chaque argument délimiteur peut être une chaîne ou une liste de chaînes; les délimiteurs sont appliqués séquentiellement. Si ignoreEmpty est TRUE, les champs vides ou blancs seulement sont supprimés de chaque ligne.

### Exemple

    =JPTEXTSPLIT("a,b,c", ",", "", FALSE)

### Comportement / résultat

    a | b | c

## JPTEXTJOIN
------------------

Texte · Concaténation

### Syntaxe

    JPTEXTJOIN(delimiter, ignoreEmpty, range)

### Paramètres

*   **délimiteur**: Texte inséré entre les valeurs.
*   **ignoreEmpty**: TRUE pour sauter les cellules vides ou blanc-espace seulement.
*   **range**: Plage ou tableau à traiter.

### Description

Joindre les valeurs d'un tableau dans l'ordre rang-major, en insérant le délimiteur entre les valeurs. Si ignorerEmpty est TRUE, les valeurs vides ou blanc-espace seulement sont ignorées.

### Exemple

    =JPTEXTJOIN(" - ", TRUE, A1:C2)

### Comportement / résultat

    Valeurs de la plage réunies avec « - ».

## JEUDICE
-----------------

Combinaisons · Tableaux

### Syntaxe

    JPPERMUTE(range, mode, size, repeat)

### Paramètres

*   **range**: Gamme de sources ou tableau, aplati avant traitement.
*   **mode**: "C" pour les combinaisons ou "P" pour les arrangements/permutations.
*   ** Taille** : Nombre d'éléments dans chaque résultat.
*   **repeat**: TRUE permet aux éléments de répéter.

### Description

Plante le tableau source et exclut les cellules à chaîne vide ou aucune, puis génère des combinaisons ou des arrangements. modeC" génère des combinaisons; modeP" génère des permutations/arrangements. répéter permet de répéter. taille fixe la longueur de chaque résultat.

### Exemple

    =JPPERMUTE(A1:A4, "C", 2, FALSE)

### Comportement / résultat

    Produit les combinaisons de 2 éléments parmi les valeurs non vides.

## JPREGEXTEST
-------------------

Texte · Expressions réglementaires

### Syntaxe

    JPREGEXTEST(textvalue, pattern, caseSensitive)

### Paramètres

*   ** Valeur textuelle**: Texte à tester.
*   **pattern**: Expression régulière supportée par le module re de Python.
*   **cassensitive**: TRUE pour l'appariement sensible au cas; FALSE pour ignorer le cas.

### Description

Retourne TRUE si l'expression régulière trouve au moins une correspondance dans le texte. Retourne FALSE pour une expression régulière invalide ou une erreur.

### Exemple

    =JPREGEXTEST(A1, "^[A-Z]{2}[0-9]+$", TRUE)

### Comportement / résultat

    TRUE si A1 commence par deux lettres majuscules suivies d'un ou plusieurs chiffres.

## JPREGEXEXTRACT
----------------------

Texte · Expressions réglementaires

### Syntaxe

    JPREGEXEXTRACT(textvalue, pattern, returnMode, occurrence, captureGroup, caseSensitive)

### Paramètres

*   **valeur textuelle**: texte source.
*   **Pattern**: Expression régulière.
*   **retourMode**: 0: événement demandé; 1 ou 2: toutes les correspondances dans une colonne.
*   **occurrence**: Numéro de correspondance, à partir de 1; utilisé en mode 0.
*   **captureGroup**: numéro de groupe de capture; 0 sélectionne la correspondance complète.
*   **cassensif**: TRUE est sensible au cas; FALSE ignore le cas.

### Description

Extrait des allumettes d'expression régulière. returnMode=0 retourne le groupe de capture demandé pour l'événement spécifié; 1 et 2 retourne toutes les correspondances en tant que tableau d'une colonne. captureGroup=0 sélectionne la correspondance complète. Renvoie une cellule vide lorsqu'il n'y a pas de correspondance ou d'erreur.

### Exemple

    =JPREGEXEXTRACT(A1, "([A-Z]+)-([0-9]+)", 0, 1, 2, TRUE)

### Comportement / résultat

    Extrait le deuxième groupe capturant de la première correspondance.

## JPREGEXREPLACE
----------------------

Texte · Expressions réglementaires

### Syntaxe

    JPREGEXREPLACE(textvalue, pattern, replacement, maxReplacements, caseSensitive)

### Paramètres

*   **valeur textuelle** : texte à modifier.
*   **Pattern**: Expression régulière à rechercher.
*   **Remplacement**: Texte de remplacement; les références de groupe suivent les règles de re.sub.
*   **maxRemplacements**: 0 pour tous les événements; sinon le nombre maximal de remplacements.
*   **cassensif**: TRUE est sensible au cas; FALSE ignore le cas.

### Description

Remplace les allumettes à expression régulière. maxRemplacements=0 remplace tous les événements; une valeur positive limite le nombre de remplacements. Retourne une chaîne vide en cas d'erreur.

### Exemple

    =JPREGEXREPLACE(A1, "[0-9]+", "#", 0, TRUE)

### Comportement / résultat

    Remplace chaque séquence de chiffres par #.

## JPREGEXSPLIT
--------------------

Texte · Expressions réglementaires

### Syntaxe

    JPREGEXSPLIT(textvalue, pattern, maxSplits, caseSensitive, ignoreEmpty)

### Paramètres

*   **valeur textuelle**: texte à diviser.
*   **Modèle**: expression régulière utilisée comme délimiteur.
*   **maxSplits**: 0 pour les fractions illimitées; sinon le nombre maximum de fractions.
*   **cassensif**: TRUE est sensible au cas; FALSE ignore le cas.
*   **ignoreEmpty**: TRUE pour supprimer les pièces vides ou blanches seulement.

### Description

Sépare le texte en utilisant une expression régulière et renvoie les pièces en une seule ligne. maxSplits=0 signifie aucune limite. ignoreEmpty=TRUE supprime les pièces vides ou blanches. Renvoie une cellule vide en cas d'erreur.

### Exemple

    =JPREGEXSPLIT(A1, "[,;]+", 0, FALSE, TRUE)

### Comportement / résultat

    Découpe A1 sur une ou plusieurs virgules ou points-virgules.

## JPREGEXFIND
--------------------

Texte · Expressions réglementaires

### Syntaxe

    JPREGEXFIND(textvalue, pattern, occurrence, caseSensitive)

### Paramètres

*   **valeur textuelle** : texte à rechercher.
*   **Pattern**: Expression régulière.
*   **occurrence**: Numéro de correspondance à trouver, à partir de 1.
*   **cassensif**: TRUE est sensible au cas; FALSE ignore le cas.

### Description

Renvoie la position 1 du début de l'événement demandé. Renvoie 0 si aucune correspondance n'est trouvée ou si une erreur survient.

### Exemple

    =JPREGEXFIND(A1, "[0-9]+", 1, TRUE)

### Comportement / résultat

    Renvoie la position du premier chiffre (ou 0).

## JPTRANSPOSE
--------------------

Tableaux · Réorganisation

### Syntaxe

    JPTRANSPOSE(array)

### Paramètres

*   **array**: voir à transposer.

### Description

Échanger les lignes et les colonnes. Les lignes de longueur inégale sont rembourrées avec des chaînes vides avant la transposition.

### Exemple

    =JPTRANSPOSE(A1:C3)

### Comportement / résultat

    La première colonne devient la première ligne, etc.

## JPFILTER
-----------------

Tableaux · Filtrage

### Syntaxe

    JPFILTER(array, include, ifEmpty)

### Paramètres

*   **array**: Arrayer pour filtrer.
*   **include**: Inclure tableau; le premier élément de chaque ligne est utilisé comme drapeau.
*   **ifEmpty** : Valeur retournée dans un tableau 1×1 si aucune ligne n'est conservée ou si une entrée est vide.

### Description

Filtre les lignes de tableau. Pour chaque ligne, seul le premier élément de la ligne correspondante inclut détermine si elle est conservée (conversion de valeur-vérité Python). Si include a moins de lignes que le tableau, le traitement s'arrête à la dernière ligne include. Retourne ifEmpty si aucune ligne n'est conservée.

### Exemple

    =JPFILTER(A2:C6, D2:D6, "Aucun résultat")

### Comportement / résultat

    Conserve les lignes dont la cellule correspondante de la colonne D est évaluée comme vraie.

## JPSORT
---------------

Tableaux · Tri

### Syntaxe

    JPSORT(array, sortIndex, sortOrder, byCol)

### Paramètres

*   Pour trier.
*   **sortIndex**: Numéro de colonne (ou numéro de ligne si byCol=TRUE), commençant par 1.
*   **sortOrdonnance**: Négatif pour ordre décroissant; autrement ascendant.
*   **parCol**: TRUE pour trier les colonnes; FAUX pour trier les lignes.

### Description

Trie les lignes par la colonne sélectionnée, ou les colonnes par la ligne sélectionnée lorsque parCol=TRUE. Les indices commencent à 1. Un ordre négatif inverse l'ordre; d'autres valeurs trient ascendant. Les clés sont classées par type : Aucune valeur, nombres, puis texte (insensible au cas par cas).

### Exemple

    =JPSORT(A2:C6, 2, 1, FALSE)

### Comportement / résultat

    Trie les lignes selon la deuxième colonne, par ordre croissant.

## JPSORTBY
-----------------

Tableaux · Tri

### Syntaxe

    JPSORTBY(array, byArray, sortOrder)

### Paramètres

*   **array**: Array dont les rangées doivent être triées.
*   **parArray**: tableau de clés; le premier élément de chaque ligne est utilisé.
*   **sortOrdonnance**: Négatif pour ordre décroissant; autrement ascendant.

### Description

Trie les lignes dans le tableau en utilisant des clés externes. La première colonne de byArray fournit une clé par rangée. Si le nombre de touches ne correspond pas au nombre de lignes, le tableau original est retourné sous forme rectangulaire.

### Exemple

    =JPSORTBY(A2:C6, D2:D6, 1)

### Comportement / résultat

    Trie A2:C6 selon les clés de D2:D6.

## JPVSTACK
-----------------

Tableaux · Écaillage

### Syntaxe

    JPVSTACK(arrays)

### Paramètres

*   **array**: Collection de tableaux à empiler verticalement.

### Description

Empile les tableaux fournis verticalement. Les lignes sont rembourrées avec des chaînes vides afin que toutes les lignes aient la largeur maximale.

### Exemple

    =JPVSTACK(A1:B2, D1:E3)

### Comportement / résultat

    Place la deuxième matrice sous la première.

## JPHSTACK
-----------------

Tableaux · Écaillage

### Syntaxe

    JPHSTACK(arrays)

### Paramètres

*   **arrais**: Collection de tableaux à placer côte à côte.

### Description

Des piles horizontales. Si un tableau a moins de lignes que la plus haute, des cellules vides sont insérées pour ses lignes manquantes.

### Exemple

    =JPHSTACK(A1:B3, D1:E2)

### Comportement / résultat

    Place la deuxième matrice à droite de la première.

## JPEXPAND
-----------------

Tableaux · Extension

### Syntaxe

    JPEXPAND(array, rows, cols, padWith)

### Paramètres

*   **array**: Arrayez de vous étendre.
*   ** rangées**: Nombre minimal de rangées demandées.
*   **cols**: Nombre minimal de colonnes demandées.
*   ** Avec**: Valeur utilisée pour remplir de nouvelles cellules.

### Description

Élargit le tableau au moins au nombre demandé de lignes et de colonnes. Les dimensions existantes ne sont jamais réduites. De nouvelles cellules sont remplies de padWith. Une dimension négative renvoie un tableau 1×1 contenant padWith.

### Exemple

    =JPEXPAND(A1:B2, 4, 3, 0)

### Comportement / résultat

    Garantit au moins 4 lignes et 3 colonnes, en remplissant les nouvelles cellules avec 0.

## JPTAKE
---------------

Tableaux · Extraction

### Syntaxe

    JPTAKE(array, rows, cols)

### Paramètres

*   **array**: tableau source.
*   ** rangées** : Lignes à conserver : positives depuis le début, négatives depuis la fin, zéro pour tous.
*   **cols**: Colonnes à conserver: positives depuis le début, négatives depuis la fin, zéro pour tous.

### Description

Prend des lignes et des colonnes. Une valeur positive garde les premières lignes/colonnes ; une valeur négative garde la dernière ; zéro garde toute la dimension. Le résultat est retourné sous forme de tableau rectangulaire.

### Exemple

    =JPTAKE(A1:D10, 3, -2)

### Comportement / résultat

    Conserve les trois premières lignes et les deux dernières colonnes.

## JPDROP
---------------

Tableaux · Extraction

### Syntaxe

    JPDROP(array, rows, cols)

### Paramètres

*   **array**: tableau source.
*   ** rangées**: Lignes à supprimer : positives depuis le début, négatives depuis la fin.
*   **cols**: Colonnes à supprimer: positives depuis le début, négatives depuis la fin.

### Description

Déposer les lignes et les colonnes. Une valeur positive supprime du début; une valeur négative supprime de la fin; zéro ne supprime rien.

### Exemple

    =JPDROP(A1:D10, 2, 1)

### Comportement / résultat

    Supprime les deux premières lignes et la première colonne.

## JPCOLS
---------------

Tableaux · Sélection

### Syntaxe

    JPCOLS(array, colNumbers)

### Paramètres

*   **array**: tableau source.
*   **colNumbers** : nombres de colonnes à sélectionner, commençant par 1.

### Description

Sélectionne les colonnes par leurs numéros fournis. La numérotation commence à 1. Les index peuvent être passés en scalaire ou en tableau/liste. Un indice hors gamme produit une cellule vide à cette position.

### Exemple

    =JPCOLS(A1:D5, {1;3;4})

### Comportement / résultat

    Renvoie les colonnes 1, 3 et 4 dans cet ordre.

## JPROWS
---------------

Tableaux · Sélection

### Syntaxe

    JPROWS(array, rowNumbers)

### Paramètres

*   **array**: tableau source.
*   **Nombres de lignes** : Numéros de lignes à sélectionner, commençant par 1.

### Description

Sélectionne les lignes dans l'ordre des numéros de lignes fournis. La numérotation commence à 1. Les indices hors gamme sont ignorés.

### Exemple

    =JPROWS(A1:D10, {3;1;5})

### Comportement / résultat

    Renvoie les lignes 3, 1 puis 5.

## JPTOCOL
----------------

Tableaux · Conversion

### Syntaxe

    JPTOCOL(array, ignore, scanByColumn)

### Paramètres

*   **array**: Array pour convertir.
*   **ignore**: 0: garder tout; 1: ignorer les blancs; 2: ignorer les erreurs (non explicitement détectées par le code); 3: blanc et erreurs.
*   **scanByColumn**: TRUE à scanner colonne par colonne; FALSE à scanner ligne par ligne.

### Description

Convertit un tableau en une seule colonne. Par défaut, scanne ligne par ligne. scanByColumn=TRUE scanne colonne par colonne. ignore=1 ou 3 supprime Aucune valeur et aucune chaîne vide; les modes 2 et 3 sont documentés pour les erreurs, mais le code n'implémente pas la détection réelle de cellules d'erreur.

### Exemple

    =JPTOCOL(A1:C3, 1, FALSE)

### Comportement / résultat

    Renvoie les valeurs non vides dans une colonne, ligne par ligne.

## JPTOROW
----------------

Tableaux · Conversion

### Syntaxe

    JPTOROW(array, ignore, scanByColumn)

### Paramètres

*   **array**: Array pour convertir.
*   **ignore**: 0: garder tout; 1: ignorer les blancs; 2: ignorer les erreurs (sans détection explicite); 3: blanc et erreurs.
*   **scanByColumn**: TRUE à scanner colonne par colonne.

### Description

Convertit un tableau en une seule ligne. La numérisation est ligne par ligne par défaut, ou colonne par colonne si scanByColumn=TRUE. ignore=1 ou 3 supprime Aucune valeur et aucune chaîne vide; les erreurs ne sont pas explicitement détectées.

### Exemple

    =JPTOROW(A1:C3, 0, TRUE)

### Comportement / résultat

    Renvoie toutes les valeurs sur une ligne, en lisant chaque colonne successivement.

## JPWRAPROWS
-------------------

Tableaux · Réorganisation

### Syntaxe

    JPWRAPROWS(array, wrapCount, padWith)

### Paramètres

*   **array**: tableau source.
*   ** wrapCount**: Nombre d'éléments par rangée.
*   ** Avec**: Valeur de la dernière ligne.

### Description

Plante la ligne de tableau par ligne et enveloppe les valeurs en lignes d'éléments willCount. La dernière rangée est rembourrée avec padWith. Si willCount est nul ou négatif, ou si l'entrée est vide, retourne une cellule contenant padWith.

### Exemple

    =JPWRAPROWS(A1:A7, 3, "-")

### Comportement / résultat

    Répartit les sept valeurs en lignes de trois éléments ; la dernière est complétée par « - ».

## JPPARCOLS
-------------------

Tableaux · Réorganisation

### Syntaxe

    JPWRAPCOLS(array, wrapCount, padWith)

### Paramètres

*   **array**: tableau source.
*   ** wrapCount**: Nombre d'éléments par colonne.
*   **padWith**: Valeur de la dernière colonne.

### Description

Aplatit la ligne de tableau par ligne et enveloppe les valeurs en colonnes d'éléments willCount. Les colonnes incomplètes sont rembourrées avec padWith.

### Exemple

    =JPWRAPCOLS(A1:A7, 3, "-")

### Comportement / résultat

    Répartit les valeurs en colonnes de trois éléments.

## JPFLATTEN
------------------

Tableaux · Conversion

### Syntaxe

    JPFLATTEN(array, byCol)

### Paramètres

*   **array**: tableau source.
*   **parCol**: TRUE à scanner colonne par colonne; FALSE à scanner ligne par ligne.

### Description

Aplatir le tableau en une seule colonne. byCol=FALSE scanne ligne par ligne; byCol=TRUE scanne colonne par colonne. Les lignes inégales sont rembourrées avec des chaînes vides avant la numérisation.

### Exemple

    =JPFLATTEN(A1:C3, TRUE)

### Comportement / résultat

    Renvoie toutes les cellules dans une colonne, colonne par colonne.

## JPXLOOKUP
------------------

Recherche · Comparaison

### Syntaxe

    JPXLOOKUP(lookupValue, lookupArray, returnArray, ifNotFound, matchMode, searchMode)

### Paramètres

*   **LookupValue**: Valeur à regarder.
*   **LookupArray**: Tableau de recherche aplati rang par rang.
*   **retourArray**: Array dont la ligne du même index est retournée.
*   **ifNotFound**: Valeur retournée si aucune correspondance n'est trouvée ou si l'index est absent de retourArray.
*   **matchMode**: 0: exact; -1: candidat exact ou le meilleur plus bas; 1: candidat exact ou le meilleur plus élevé; 2: caractères joker \* et ?.
*   **Mode de recherche**: 1: du premier au dernier; -1: du dernier au premier pour les modes de carte exacte/sauvage. Les valeurs 2 et -2 n'effectuent pas de recherche binaire.

### Description

Looks upValue dans le lookup aplatiArray et retourne la même ligne d'index de retourArray. La comparaison exacte du texte est insensible aux cas. Les modes approximatifs choisissent le meilleur candidat comparable inférieur ou supérieur. searchMode=-1 inverse le scan pour la correspondance exacte/wildcard ; les modes binaires 2 et -2 ne sont pas implémentés comme des recherches binaires dans le code.

### Exemple

    =JPXLOOKUP("Paul", A2:A10, B2:D10, "Absent", 0, 1)

### Comportement / résultat

    Recherche « Paul » dans A2:A10 et renvoie la ligne correspondante de B2:D10.

## JPXMATCH
-----------------

Recherche · Position

### Syntaxe

    JPXMATCH(lookupValue, lookupArray, matchMode, searchMode)

### Paramètres

*   **LookupValue**: Valeur à regarder.
*   **LookupArray**: Tableau de recherche aplati rang par rang.
*   **matchMode**: 0: exact; -1: meilleur candidat inférieur; 1: meilleur candidat supérieur; 2: caractères de wildcard \* et ?.
*   **Mode de recherche**: 1: du premier au dernier; -1: du dernier au premier pour la carte exacte/sauvage. 2 et -2 ne déclenchent pas de recherche binaire.

### Description

Renvoie la position 1 de la valeur de recherche dans le tableau aplati. Renvoie 0 si aucune correspondance n'est trouvée. Les modes de correspondance et de recherche sont les mêmes que pour JPXLOOKUP.

### Exemple

    =JPXMATCH("Paul", A2:A10, 0, 1)

### Comportement / résultat

    Renvoie la position de « Paul » dans la plage aplatie, ou 0.

## JPCHOOSE
-----------------

Recherche · Sélection

### Syntaxe

    JPCHOOSE(indexNum, values)

### Paramètres

*   **indexNum**: Index de la valeur à retourner, à partir de 1.
*   **valeurs**: Séquence des valeurs à choisir.

### Description

Sélectionne une valeur dans la séquence de valeurs. L'indice commence à 1. Si l'index est hors de portée, retourne le texte "Err Index" ; sur exception, retourne "Exception".

### Exemple

    =JPCHOOSE(2, A1:C1)

### Comportement / résultat

    Renvoie le deuxième élément de la séquence fournie.

## JPTEXTBEFORE
---------------------

Texte · Extraction

### Syntaxe

    JPTEXTBEFORE(textvalue, delimiter, instanceNum, matchMode, matchEnd, ifNotFound)

### Paramètres

*   **valeur textuelle**: texte source.
*   **delimiter**: Literal delimiter to find.
*   ** instanceNum**: Occurrence: positive dès le début, négative dès la fin; zéro est invalide.
*   **matchMode**: 0: sensible à la casse; toute autre valeur: insensible à la casse.
*   **matchEnd**: TRUE pour traiter la fin du texte comme une correspondance lorsque le délimiteur est absent.
*   **ifNotFound**: Valeur retournée si le délimiteur/événement est manquant ou si une erreur se produit.

### Description

Renvoie la partie du texte avant l'occurrence de délimiteur demandée. instance positiveNum compte depuis le début; nombres négatifs depuis la fin; zéro retourne siNotFound. matchMode=0 est sensible à la casse ; toute autre valeur ignore la casse. Si matchEnd=TRUE et qu'aucun délimiteur n'est trouvé, retourne le texte entier.

### Exemple

    =JPTEXTBEFORE("alpha-beta-gamma", "-", -1, 0, FALSE, "N/A")

### Comportement / résultat

    Renvoie « alpha-beta ».

## JPTEXTAFTER
--------------------

Texte · Extraction

### Syntaxe

    JPTEXTAFTER(textvalue, delimiter, instanceNum, matchMode, matchEnd, ifNotFound)

### Paramètres

*   **valeur textuelle**: texte source.
*   **delimiter**: Literal delimiter to find.
*   ** instanceNum**: Occurrence: positive dès le début, négative dès la fin; zéro est invalide.
*   **matchMode**: 0: sensible à la casse; toute autre valeur: insensible à la casse.
*   **matchEnd**: TRUE pour activer le comportement spécial lorsque le délimiteur est absent.
*   **ifNotFound**: Valeur retournée si le délimiteur/événement est manquant ou si une erreur se produit.

### Description

Renvoie la partie du texte après l'événement délimiteur demandé. instance positiveNum compte depuis le début; nombres négatifs depuis la fin; zéro retourne siNotFound. matchMode=0 est sensible à la casse ; toute autre valeur ignore la casse. Si matchEnd=TRUE et qu'aucun délimiteur n'est trouvé, retourne une chaîne vide.

### Exemple

    =JPTEXTAFTER("alpha-beta-gamma", "-", -1, 0, FALSE, "N/A")

### Comportement / résultat

    Renvoie « gamma ».

## JPCONCAT
-----------------

Texte · Concaténation

### Syntaxe

    JPCONCAT(array)

### Paramètres

*   **array**: Arrayage des valeurs à concaténer.

### Description

Concaténer toutes les valeurs de tableau dans l'ordre rang-major sans insérer un délimiteur. Aucune valeur n'est dépassée.

### Exemple

    =JPCONCAT(A1:C2)

### Comportement / résultat

    Renvoie une seule chaîne contenant les valeurs successives.

## JPARRAYTOTEXT
----------------------

Texte · Conversion

### Syntaxe

    JPARRAYTOTEXT(array, format)

### Paramètres

*   **array**: Array pour convertir.
*   **format**: 0: format simplifié; 1: format bracté avec valeurs citées.

### Description

Convertit un tableau en texte. format=0 produit une représentation simplifiée : les colonnes sont séparées par des virgules et les lignes sont séparées par des points-virgules. format=1 ajoute des bretelles, entoure chaque valeur avec des guillemets et double les guillemets intégrés.

### Exemple

    =JPARRAYTOTEXT(A1:B2, 1)

### Comportement / résultat

    Produit une chaîne de type {"A","B";"C","D"}.

## JPMAP
--------------

Calcul de la représentation · Expressions

### Syntaxe

    JPMAP(array, expression)

### Paramètres

*   **array**: Arrayage à traiter.
*   **expression**: Python expression limited to the permitted operations and functions; x is the current element.

### Description

Évaluer une expression pour chaque élément de tableau et préserver la forme du tableau. La variable x représente la valeur courante. Une erreur d'évaluation pour un élément produit une chaîne vide à cette position.

### Exemple

    =JPMAP(A1:C3, "x * 2")

### Comportement / résultat

    Multiplie chaque cellule par 2.

35 `JPREDUCE`
-----------------

Calcul de la répartition · Agrégation

### Syntaxe

    JPREDUCE(initialValue, array, expression)

### Paramètres

*   **initialValeur**: Valeur initiale de l'accumulateur.
*   **array**: Array dont les éléments sont scannés rang par rang.
*   **expression**: Expression évaluée à chaque étape; acc et x sont disponibles.

### Description

Scanne les valeurs de tableau ligne par ligne et met à jour un accumulateur. Les variables disponibles sont acc (valeur cumulée) et x (élément courant). Renvoie l'accumulateur final dans un tableau 1×1 ; une erreur renvoie une cellule vide.

### Exemple

    =JPREDUCE(0, A1:A5, "acc + x")

### Comportement / résultat

    Calcule la somme des valeurs de A1:A5.

36. `JPSCAN`
---------------

Calcul de la représentation · Analyse intermédiaire

### Syntaxe

    JPSCAN(initialValue, array, expression)

### Paramètres

*   **initialValeur**: Valeur initiale de l'accumulateur.
*   **array**: Arrayez de scanner.
*   **expression**: Expression évaluée à chaque étape; acc et x sont disponibles.

### Description

Effectue la même accumulation que JPREDUCE, mais retourne chaque valeur intermédiaire tout en préservant la forme du tableau d'origine. Les variables disponibles sont acc et x. En cas d'erreur, retourne un tableau 1×1 vide.

### Exemple

    =JPSCAN(0, A1:A5, "acc + x")

### Comportement / résultat

    Renvoie les sommes cumulées après chaque élément.

## JPMAKEARRAY
--------------------

Calcul de la répartition · Génération

### Syntaxe

    JPMAKEARRAY(rows, cols, expression)

### Paramètres

*   **rows**: Nombre de lignes; doit être positif.
*   **cols**: Nombre de colonnes; doit être positif.
*   **expression**: L'expression évaluée pour chaque cellule; les variables de ligne et de col sont disponibles et commencent à 1.

### Description

Construit un tableau en évaluant une expression pour chaque paire de coordonnées ligne/colonne. ligne et col commencent à 1. Les dimensions doivent être positives et le nombre total de cellules ne doit pas dépasser 100 000; sinon, il renvoie un tableau vide (ou un tableau blanc 1×1 si la limite est dépassée).

### Exemple

    =JPMAKEARRAY(3, 4, "row * col")

### Comportement / résultat

    Produit une matrice 3×4 contenant le produit du numéro de ligne par le numéro de colonne.

38. `JPISOMITTED`
--------------------

Arguments · Contrôle

### Syntaxe

    JPISOMITTED(argumentValue, isProvided)

### Paramètres

*   **argumentValeur**: Valeur de l'argument en cours de vérification; non inspectée par l'implémentation.
*   ** est fourni**: Drapeau booléen: FALSE signifie que l'argument est considéré comme omis.

### Description

Retourne TRUE quand isProvided est faux, et FALSE quand c'est vrai. Le code n'inspecte pas directement l'argumentValue : ce second paramètre est présent dans la signature UNO, mais seulement isProvided détermine le résultat.

### Exemple

    =JPISOMITTED(A1, FALSE)

### Comportement / résultat

    Renvoie TRUE, car isProvided vaut FALSE.

Fin de la documentation — fonctions décrites selon le code source fourni.