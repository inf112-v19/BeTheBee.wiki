Interfaces:
IMaps? hvis vi ville skille Maps fra Board
IPosition
IBoard
IPiece (Noe som legges oppå Celler)
Flags
Walls
Laser
ICell
IActiveCell(Gjør nokka)
Laser
Skyter(denne har retning)
Rullebånd
Speed1, Speed2
Rett
Høyre
Venstre
T-junc(Roboter kan ikke krasje på bånd)
RotateCell
Left, Right
Repair
Push
Push
IPassiveCell(Bare ligger der)
Floor
StartBlocks
IHole
Utenfor brettet
Hull på banen
ICard
ITurn
IGame
Deler ut kort
Holder styr på spillere
Sørger for rekkefølge osv.


IActor
IRobot
IPlayer 


Funksjoner: 
IActor:
move()
takeDamge()
rotate()
fire()

