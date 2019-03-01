Lasers in map file:
- Lasers aren't saved in the map file, only where it starts and where it shoots. I.e [EastLaser].

Cells and pieces:
- Each cell has a list of pieces, i.e [WestWall, TransportBeltWest].

Falling outside the map:
- Mappen sjekkes for Pieces hvert steg. Dersom NullPointerException, drep spilleren. Dersom Hole, drep spilleren.

Drag and drop cards:
- The Card(Stack) has a drag event listener, that does moveBy on every element in itself.