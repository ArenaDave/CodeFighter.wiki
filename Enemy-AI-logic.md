_For the following, "Enemy" means the AI, and "Player" means the AI's opponent._

### Evaluate the battlefield 
Evaluate distances from each Enemy ship to each Player ship to determine the "center" of the fight.  
Sort the Enemy ships by distance from the center (descending).  
For each Enemy ship, starting with the center-most, do the following:

### Targeting Logic
If there is not already a Target Player ship, find the closest Player ship and assume that it will attack that ship.  
Calculate the HP of the target Player ship and record it in a collection.  
Calculate the Damage Per Round<sup>1</sup> of the Enemy ship, and compare it to the remaining HP of the Player ship: if it is greater than the remaining HP, the next Enemy ship in the list will pick a new target (closest Player ship not already targeted), otherwise add the Enemy ship's DPR to the total targeting that Player ship and move to the next Enemy ship. 

### Alternate logic
Evaluate distances from each Enemy ship to each Player ship to determine the "center" of the fight.  
Sort the Enemy ships by distance from the center (descending).  
For each Enemy ship, starting with the center-most:  
If there is not already a Target Player ship, find the closest Player ship and assume that it will attack that ship.   
Calculate the HP of the target Player ship and record it in a collection.  
Calculate as follows:
Add the current Enemy ship to the set of ships attacking this Target Player ship.  
Calculate total Enemy Lifespan for the set of Enemy ships attacking this Target Player ship as:  
> Sum of Enemy ship HP / (Player ship DPR - best HP recovery for any one Enemy Ship in set) = Enemy Lifespan (in rounds).  

Calculate Total Damage for the set of Enemy ships attacking this Target Player ship as follows:  
> Sum of Enemy ship DPR * Lifespan = Sum of Enemy Damage.  

Calculate Kill Ratio for the set of Enemy ships attacking this Target Player ship as:
> Sum of Enemy Damage / Player ship HP = Kill Ratio

If Kill Ratio >= 1, the next Enemy ship will need to pick a new Target Player ship.  

### Issue Orders
When the Enemy ship being evaluated is the current one, issue orders<sup>2</sup> and stop the loop. 

### Desired Behavior
This should cause a swarming behavior, where the Enemy ships will mass attack one Player ship until they have reached a point where they will kill it before it can kill all of them. Also they will pick targets by what is closest to all Enemy ships, so as to waste as little time on movement as possible. 

1 - Damage Per Round is calculated for each weapon as: Damage / Reload +  Crit Chance(0.05) * (Damage * Crit Multiplier / Reload). 

2 - Orders are: if any shields are still up, move to within range of the shortest range weapon (or move to another point still at the same distance, if already in range), and fire all weapons that are in range; otherwise move as far away from all Player ships as possible to regen shields (or if no move would be farther from all Player ships, kamikaze mode: ram Player ship if adjacent, otherwise move towards nearest Player ship).
