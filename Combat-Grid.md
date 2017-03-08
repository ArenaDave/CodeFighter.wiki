The Combat Grid is an HTML/CSS/JS page with [Bootstrap styling](https://github.com/ArenaDave/CodeFighter/wiki/Visual-style).

It will load a sprite-sheet declared in the HTML manifest (for local caching) for all images.

It will retrieve a sequence of animations from the service endpoint that represents all of the actions during the execution of the scenario. It will then loop through these animations and display them on an HTML5 Canvas.

## Animations
### Movement
An object defined as: an ID (int), a sprite definition, a start location (X,Y), and an end location (X,Y). Movement will be bound to the grid (center to center), but smooth animations will be used for movement between grid locations.

### Weapon fire 
An object defined as: an ID (int), a sprite definition, a source location (x,y), and a target location (x,y). Most weapon fire will be instant (lasting one 'turn'), but some projectiles may need multiple turns to track to their target. They will operate more like movement animations.

### Explosions
An object defined as: location (x,y), inner location(x,y), size multiplier (float). This represents weapon impact (post-shields) and ship destruction. Location is the grid coordinate, inner location is the center pixel in the grid (for off-center weapon impacts), size multiplier can increase or decrease the size of the sprite.

## Combat Details:
scrollable div: https://jsfiddle.net/z60pkbm0/
