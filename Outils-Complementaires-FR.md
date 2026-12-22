# Outils complémentaires

L'extension propose trois outils supplémentaires, accessibles depuis la barre d'outils **Outils** de LibreOffice Calc.

![Barre d'outils Outils](images/ToolbarTools.png)

## 1. Recréer les formules matricielles

![Icône Recréer](images/Recreate.png)

Cet outil recrée automatiquement toutes les formules matricielles présentes dans la feuille active.

Il est particulièrement utile pour rétablir les formules matricielles après des opérations susceptibles d'avoir affecté leur intégrité ou leur bon fonctionnement.

**Utilisation :**

1. Sélectionnez la feuille contenant les formules matricielles.
2. Cliquez sur **Recréer les formules matricielles** dans la barre d'outils **Outils**.

Toutes les formules matricielles de la feuille active sont alors recréées automatiquement.

**Remarque :** il est recommandé d'enregistrer le document avant d'utiliser cet outil.

## 2. Convertir les cellules sélectionnées en formules matricielles

![Icône Simuler](images/Convert.png)

Cet outil convertit automatiquement les cellules sélectionnées contenant des formules en formules matricielles. Il est similaire à Ctrl+Shift+Entrée.

Il est particulièrement utile lorsqu'il y a beaucoup de formules à convertir.

**Utilisation :**

1. Sélectionnez les cellules contenant les formules que vous souhaitez convertir en formules matricielles indépendantes.

2. Cliquez sur **Convertir les cellules sélectionnées en formules matricielles** dans la barre d'outils **Outils**.

Toutes les formules sélectionnées dans la feuille active seront automatiquement converties en formules matricielles.

**Remarque :** il est recommandé d'enregistrer le document avant d'utiliser cet outil.


## 3. Simuler une saisie

![Icône Simuler](images/Simulate.png)

Cet outil simule une saisie manuelle dans une feuille Calc : les caractères apparaissent progressivement, comme s'ils étaient tapés par un utilisateur.

Il peut notamment servir à simuler le remplissage d'un tableau ou la saisie de données dans une feuille de calcul.

### Configuration requise

Trois plages nommées doivent être définies dans le document :

| Plage nommée | Description |
|---|---|
| `simuData` | Contient les données à saisir. La première colonne indique le numéro de la ligne de destination ; les colonnes suivantes contiennent les valeurs à saisir. |
| `startCol` | Indique la première colonne de destination (A, B, C, AA, etc.). |
| `charDelay` | Définit le délai, en secondes, entre chaque caractère. |

### Utilisation

Une fois les trois plages nommées configurées, cliquez simplement sur **Simuler une saisie** dans la barre d'outils **Outils**.

Les données sont saisies progressivement dans les cellules correspondant aux lignes et aux colonnes indiquées.

Les valeurs numériques sont automatiquement converties en nombres. Les valeurs ressemblant à des dates sont converties en dates Calc.

Le calcul automatique est temporairement désactivé pendant la simulation, puis réactivé à la fin de l'opération.

**Remarques :**

- Les données déjà présentes dans les cellules de destination peuvent être écrasées.
- Les valeurs vides de la plage source sont ignorées ; les cellules de destination correspondantes restent inchangées.

---

Ces trois outils complètent les fonctions matricielles de l'extension en proposant des fonctions de maintenance des formules matricielles et de simulation de saisie de données.
