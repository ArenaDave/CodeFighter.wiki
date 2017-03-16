Evaluate distances from each Enemy ship to each Player ship to determine the "center" of the fight.  
Sort the Enemy ships by distance from the center (descending).  
For the center-most Enemy, find the closest Player ship and assume that it will attack that ship.  
Calculate the HP of the target Player ship and record it in a collection.  
Calculate the Damage Per Round<sup>1</sup> of the Enemy ship, and compare it to the remaining HP of the Player ship: if it is greater than the remaining HP, the next Enemy ship in the list will pick a new target (closest Player ship not already targeted), otherwise add the Enemy ship's DPR to the total targeting that Player ship and move to the next Enemy ship. 

When the Enemy ship being evaluated is the current one, issue orders<sup>2</sup> and stop the loop. 

This should cause a swarming behavior, where the Enemy ships will mass attack one Player ship until they have reached a point where they will kill it in one round. Also they will Pick targets by what is closest to all Enemy ships, so as to waste as little time on movement as possible. 

1 - Damage Per Round is calculated for each weapon as: Damage / Reload +  0.05 * (Damage * Crit Multiplier / Reload). 

2 - Orders are: if any shields are still up, move to within range of the shortest range weapon (or move to another point still at the same distance, if already in range), and fire all weapons that are in range; otherwise move as far away from all Player ships as possible (or if no move would be farther from all Player ships, kamikaze mode: ram Player ship if adjacent, otherwise move towards nearest Player ship).

### Alternate logic
First four lines are the same.  
Sum of Enemy ship HP / (Player ship DPR - max HP recovery for Enemy Ships) = Enemy Lifespan (in rounds).  
Sum of Enemy ship DPR * Lifespan = Sum of Enemy Damage.  
Sum of Enemy Damage / Player ship HP = Ratio, add Enemy ships until Ratio >= 1.  