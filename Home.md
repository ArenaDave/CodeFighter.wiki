Welcome to the CodeFighter wiki!

Based loosely on [CodeCombat](https://codecombat.com/)

# The Game Idea
Players will [write C# code](https://github.com/ArenaDave/CodeFighter/wiki/Code-Entry) to command their ships (starting with 1 ship and moving to fleets) to engage in battle with enemy ships on a 2-dimensional [Combat Grid](https://github.com/ArenaDave/CodeFighter/wiki/Combat-Grid)

Scenarios are pre-generated (stored in database); eventually players should be able to customize their fleet (future feature: ship building?), unlock tech (research tree, freemium opportunity), and earn loot (freemium-opportunity as well).

The game will track players and their fleets, their scores in each scenario (for leaderboards), as well as let players store 'libraries' of code snippets for reuse in other levels (my #1 frustration with CodeCombat).

Game is 'real-time-turn-based': entire game is simulated server-side, and the animations of the results are sent as a queue to the client to display. Player input is limited to starting the level and stopping the level, everything during the level is run based on the AI code the player wrote, so to change the AI they will have to "stop" the level, change the code, and restart.

# The Tech

## Client-side
Two main screens consisting of HTML/CSS/JS: 
* [Combat Grid](https://github.com/ArenaDave/CodeFighter/wiki/Combat-Grid)
* [Code Entry](https://github.com/ArenaDave/CodeFighter/wiki/Code-Entry)

## Server-side 
[.NET Core tech stack](https://github.com/ArenaDave/CodeFighter/wiki/Server)

# The Timeline

The app will be developed through an iterative, [multi-phase process](https://github.com/ArenaDave/CodeFighter/wiki/Development-Timeline) to limit the scope of what is being added in each stage.
