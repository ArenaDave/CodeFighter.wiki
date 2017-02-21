Welcome to the CodeFighter wiki!

Based loosely on [CodeCombat](https://codecombat.com/)

# The Idea
Players will [write C# code](https://github.com/ArenaDave/CodeFighter/wiki/Code-Entry) to command their ships to engage in battle with enemy ships on a 2-dimensional [Combat Grid](https://github.com/ArenaDave/CodeFighter/wiki/Combat-Grid)

Players will attempt to complete [fixed scenarios](https://github.com/ArenaDave/CodeFighter/wiki/Scenarios), each completed scenario unlocking additional scenarios (forming both an instructional path and a game campaign), and the player's score in each scenario will be used for [leaderboards](https://github.com/ArenaDave/CodeFighter/wiki/Leaderboards).

The game will track players and let them store 'libraries' of code snippets for reuse in other levels (my #1 frustration with CodeCombat). These libraries will be limited to a certain size, to avoid bloating the database.

The game engine is 'real-time-turn-based': an entire scenario is simulated server-side, and the animations of the results are sent as a queue to the client to display. Player input is limited to starting the scenario and stopping it, while everything during the run is based on the AI code the player wrote. So to change their ship's AI the player will stop the run, change the code, and start a new run.

# The Tech

## Client-side
Two main screens consisting of HTML/CSS/JS: 
* [Combat Grid](https://github.com/ArenaDave/CodeFighter/wiki/Combat-Grid)
* [Code Entry](https://github.com/ArenaDave/CodeFighter/wiki/Code-Entry)

## Server-side 
[.NET Core and SQL Server tech stack](https://github.com/ArenaDave/CodeFighter/wiki/Server)

# The Timeline

The app will be developed through an iterative [process](https://github.com/ArenaDave/CodeFighter/wiki/Development-Timeline) to limit the scope of what is being added in each stage.
