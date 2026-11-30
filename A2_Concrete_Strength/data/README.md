# A2 — Dataset: Concrete Compressive Strength

**Downloaded automatically by the notebook** (`pip install ucimlrepo`, then `fetch_ucirepo(id=165)`).
If the UCI server is down, the notebook falls back to the UCI zip file. You can also put the file here manually as
`data/Concrete_Data.xls` (from the zip) or `data/concrete.csv`, and the notebook will use the local copy first.

- Source: UCI Machine Learning Repository, dataset id 165 — https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- Licence: CC BY 4.0
- 1,030 samples × 8 numeric inputs (kg/m³ of 7 ingredients + age in days); target: compressive strength in MPa
- The raw file contains exact duplicate rows; the notebook removes them before splitting and prints how many.

Citation: I.-C. Yeh, "Concrete Compressive Strength," UCI Machine Learning Repository, 1998. https://doi.org/10.24432/C5PK67
