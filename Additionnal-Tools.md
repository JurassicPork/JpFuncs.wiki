<html>
<body>
<!--StartFragment--><h1><span>Additional Tools</span></h1><p><span>The extension provides two additional tools, accessible from the </span><strong><span>Tools</span></strong><span> toolbar in LibreOffice Calc.</span></p>
<img width="432" height="72" alt="ToolbarTools" src="images/ToolbarTools.png" />
<h2><span>1. <img width="30" height="29" alt="Recreate" src="images/Recreate.png" />  Recreate Array Formulas</span></h2>
<p><span>This tool automatically recreates all array formulas in the active sheet.</span></p><p><span>It is particularly useful for restoring array formulas after operations that may have affected their integrity or proper functioning.</span></p><p><strong><span>How to use:</span></strong></p><ol start="1"><li><p><span>Select the sheet containing the array formulas.</span></p></li><li><p><span>Click </span><strong><span>Recreate Array Formulas</span></strong><span> in the </span><strong><span>Tools</span></strong><span> toolbar.</span></p></li></ol><p><span>All array formulas in the active sheet will be automatically recreated.</span></p><p><strong><span>Note:</span></strong><span> It is recommended to save the document before using this tool.</span></p>
<h2><span>2. <img width="24" height="26" alt="Convert" src="images/Convert.png" />
  Convert Selected Cells to Array Formulas</span></h2>
<p><span>This tool automatically convert the selected cells with Formulas to Array Formulas. It's similar to <strong>Ctrl+Shift+Enter</strong></span></p><p><span>It is particularly useful when there are a lot of formulas to convert.</span></p><p><strong><span>How to use:</span></strong></p><ol start="1"><li><p><span>Select the Cells containing the formulas that you want to convert to independant Array Formula.</span></p></li><li><p><span>Click </span><strong><span>Convert Selected Cells to Array Formulas</span></strong><span> in the </span><strong><span>Tools</span></strong><span> toolbar.</span></p></li></ol><p><span>All formulas selected in the active sheet will be automatically converted to Array Formulas.</span></p><p><strong><span>Note:</span></strong><span> It is recommended to save the document before using this tool.</span></p>
<h2><span>3. <img width="30" height="31" alt="Simulate" src="images/Simulate.png" />  Simulate Data Entry</span>
</h2><p><span>This tool simulates manual data entry in a Calc sheet, displaying the characters progressively as if they were typed by a user.</span></p><p><span>It can be used to simulate the filling of a table or the entry of data into a spreadsheet.</span></p><h3><span>Required configuration</span></h3><p><span>Three named ranges must be defined in the document:</span></p>
Named range | Description
-- | --
simuData | Contains the data to be entered. The first column specifies the destination row number; subsequent columns contain the values to enter.
startCol | Specifies the first destination column (A, B, C, AA, etc.).
charDelay | Specifies the delay, in seconds, between each character.

<h3><span>How to use</span></h3><p><span>Once the three named ranges have been configured, simply click </span><strong><span>Simulate Data Entry</span></strong><span> in the </span><strong><span>Tools</span></strong><span> toolbar.</span></p><p><span>The data will be progressively entered into the cells corresponding to the specified rows and columns.</span></p><p><span>Numeric values are automatically converted to numbers, while date-like values are converted to Calc dates.</span></p><p><span>Automatic calculation is temporarily disabled during the simulation and restored once the operation is complete.</span></p><p><strong><span>Note:</span></strong></p><ul><li><p><span>Existing data in destination cells may be overwritten.</span></p></li><li><p><span>Empty values in the source range are ignored, leaving the corresponding destination cells unchanged.</span></p></li></ul><div><hr></div><p><span>These two tools complement the extension's array formula functions by providing array formula maintenance and simulated data entry capabilities.</span></p><!--EndFragment-->
</body>
</html>

**Demo:

![Demo](images/AdditionnalToolsDemo.gif)