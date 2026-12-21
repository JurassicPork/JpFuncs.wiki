# Outils complémentaires

L'extension propose deux outils supplémentaires, accessibles depuis la barre d'outils **Outils** de LibreOffice Calc.

![Barre d'outils Outils](https://github.com/user-attachments/assets/a2d16d5c-ba8e-4b71-810c-1e3e31d3e010)

## 1. Recréer les formules matricielles

![Icône Recréer](https://github.com/user-attachments/assets/9d6d3fbb-046a-4d2a-b8bb-ae5ba1163bc0)

Cet outil recrée automatiquement toutes les formules matricielles présentes dans la feuille active.

Il est particulièrement utile pour rétablir les formules matricielles après des opérations susceptibles d'avoir affecté leur intégrité ou leur bon fonctionnement.

**Utilisation :**

1. Sélectionnez la feuille contenant les formules matricielles.
2. Cliquez sur **Recréer les formules matricielles** dans la barre d'outils **Outils**.

Toutes les formules matricielles de la feuille active sont alors recréées automatiquement.

**Remarque :** il est recommandé d'enregistrer le document avant d'utiliser cet outil.

## 2. Simuler une saisie

![Icône Simuler](https://github.com/user-attachments/assets/c33eda6e-d6f5-4f7e-8393-a4e6c97fa10c)

Cet outil simule une saisie manuelle dans une feuille Calc : les caractères apparaissent progressivement, comme s'ils étaient tapés par un utilisateur.

Il peut notamment servir à simuler le remplissage d'un tableau ou la saisie de données dans une feuille de calcul.

### Configuration requise

Trois plages nommées doivent être définies dans le document :

| Plage nommée | Description |
|---|---|
| `plage_simu` | Contient les données à saisir. La première colonne indique le numéro de la ligne de destination ; les colonnes suivantes contiennent les valeurs à saisir. |
| `colDépart` | Indique la première colonne de destination (A, B, C, AA, etc.). |
| `délaiCar` | Définit le délai, en secondes, entre chaque caractère. |

### Utilisation

Une fois les trois plages nommées configurées, cliquez simplement sur **Simuler une saisie** dans la barre d'outils **Outils**.

Les données sont saisies progressivement dans les cellules correspondant aux lignes et aux colonnes indiquées.

Les valeurs numériques sont automatiquement converties en nombres. Les valeurs ressemblant à des dates sont converties en dates Calc.

Le calcul automatique est temporairement désactivé pendant la simulation, puis réactivé à la fin de l'opération.

**Remarques :**

- Les données déjà présentes dans les cellules de destination peuvent être écrasées.
- Les valeurs vides de la plage source sont ignorées ; les cellules de destination correspondantes restent inchangées.

---

Ces deux outils complètent les fonctions matricielles de l'extension en proposant des fonctions de maintenance des formules matricielles et de simulation de saisie de données.
