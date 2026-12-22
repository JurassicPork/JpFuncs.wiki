# Additional Tools

The extension provides three additional tools, accessible from the toolbar **Tools** in LibreOffice Calc.

![Barre d'outils Outils](images/ToolbarTools.png)

## 1. Recreate Array Formulas

![Icône Recréer](images/Recreate.png)

This tool automatically recreates all array formulas in the active sheet.

It is particularly useful for restoring array formulas after operations that may have affected their integrity or proper functioning.

**How to use:**

1. Select the sheet containing the array formulas.
2. Click on **Recreate Array Formulas** in the  **Tools** toolbar.

All array formulas in the active sheet will be automatically recreated.

**Note :** It is recommended to save the document before using this tool.

## 2. Convertir les cellules sélectionnées en formules matricielles

![Icône Simuler](images/Convert.png)

This tool automatically convert the selected cells with Formulas to Array Formulas. It's similar to **Ctrl+Shift+Enter**

It is particularly useful when there are a lot of formulas to convert.

**How to use:**

1. Select the Cells containing the formulas that you want to convert to independant Array Formula.

2. Click on **Convert Selected Cells to Array Formulas** in the **Tools** toolbar.

All formulas selected in the active sheet will be automatically converted to Array Formulas.

**Note:** It is recommended to save the document before using this tool.


## 3. Simulate Data Entry

![Icône Simuler](images/Simulate.png)

This tool simulates manual data entry in a Calc sheet, displaying the characters progressively as if they were typed by a user.

It can be used to simulate the filling of a table or the entry of data into a spreadsheet.

### Required configuration

Three named ranges must be defined in the document:

| Named range | Description |
|---|---|
| `simuData` | Contains the data to be entered. The first column specifies the destination row number; subsequent columns contain the values to enter. |
| `startCol` | Specifies the first destination column (A, B, C, AA, etc.). |
| `charDelay` | Specifies the delay, in seconds, between each character. |

### How to use:

Once the three named ranges have been configured, simply click on **Simulate Data Entry** in the toolbar **Tools**.

The data will be progressively entered into the cells corresponding to the specified rows and columns.

Numeric values are automatically converted to numbers, while date-like values are converted to Calc dates.

Automatic calculation is temporarily disabled during the simulation and restored once the operation is complete.

**Notes:**

- Empty values in the source range are ignored, leaving the corresponding destination cells unchanged.
- Existing data in destination cells may be overwritten.

---

These three tools complement the extension's array formula functions by providing array formula maintenance and simulated data entry capabilities.
