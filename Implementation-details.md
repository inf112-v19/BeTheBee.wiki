Lasers in map file:
- Lasers aren't saved in the map file, only where it starts and where it shoots. I.e [EastLaser].

Cells and pieces:
- Each cell has a list of pieces, i.e [WestWall, TransportBeltWest].

Falling outside the map:
- Mappen sjekkes for Pieces hvert steg. Dersom NullPointerException, drep spilleren. Dersom Hole, drep spilleren.

Drag and drop cards:
- The Card(Stack) has a drag event listener, that does moveBy on every element in itself.

Utføre bevegelser - Checks:
- Alle moves som er større enn 1 blir gjort om til en liste med moves - Move 3 blir 3x Move 1.
- Denne listen blir sjekket i Checks.
- Spillet har et Checks object som har en kontroll på brettet, og sjekker moves opp mot en kopi av Playeren, og sender tilbake final PlayerActions - "denne spilleren bør bevege seg, denne spilleren bør bevege seg". 