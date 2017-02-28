

### Game Loop
    Initiative is a function of Hull Type and Total Mass.

    Movement Points (MP) are a function of Total Mass versus Total Thrust.

    Ships that are at the same Initiative are randomly shuffled each round.

**Round Loop** For each Round:
>**Initiative loop** For each Initiative:
> >**Ships loop** For each Ship at this Initiative:
> > >While any ship still has MP, for the ships that still have MP:
> > > >Activate AI, and then execute the first 20 orders created by the AI.<sup>1</sup>  
> > > >Orders can include:
> > > >* Moving 1 space. Only the first Move order will be used, all others will be ignored during each iteration of the loop.
> > > >* Firing any number of weapons that have not yet fired. After a weapon has been fired during a round, all orders attempting to fire it again during the same round will be ignored.
> > > >* Activating any Action parts that have not yet activated. After an Action part has been activated during a round, all orders attempting to activate it again during the same round will be ignored.

> > > >Each ship loop, 1 MP will be removed from each ship at this Initiative that still has MP. 

> > >For the ships that are not on this Initiative: 
> > > >Activate AI during each loop, ignoring all orders other than Fire Weapon orders for Point Defense weapons that have not yet fired (this counts as the activation for those weapons).<sup>2</sup>

> > >When all MP spent, Ship.IsDone = true.

> >When all ships are Ship.IsDone == true, next Initiative.

>When all Initiatives are done, next Round.

Repeat Round loop until all ships of one player are defeated, or the maxTurns for the scenario are reached.

<sub>
1 - Only a limited number of orders can be created and/or executed, to prevent memory issues. This number will start at 20 and will be tuned up or down as needed.  
2 - Certain weapons are "Point Defense" weapons, allowing them to fire outside of the normal initiative for a ship. These weapons are intended to allow slower ships a chance to shoot at faster ships while they are in range, but as with all weapons they can only fire once per round so if they fire out of initiative they will not be available to fire during the ship's normal initiative.</sub>