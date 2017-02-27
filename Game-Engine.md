

### Game Loop
    Initiative is a function of Mass versus Thrust.

    Ships that are at the same Initiative are randomly shuffled each round.

For each Round:
>For each Initiative:
> >For each Ship at this Initiative:
> > >While any ship still has MP, for the ships that still have MP: 
> > > >Must spend 1 MP, may fire weapons, may activate Action parts.

> > >When all MP spent, Ship.IsDone = true.

> >When all ships are Ship.IsDone == true, next Initiative.

>When all Initiatives are done, next Round.

Repeat Round loop until all ships of one player are defeated, or the maxTurns for the scenario are reached.