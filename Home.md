CodeFighter is a tactical simulation game of starship combat. Ships of various sizes, capabilities, and armaments will battle for dominance in clearly defined scenarios. Players will write detailed instructions for their ships to execute based on provided inputs and allowed outputs, and the enemy ships will use fixed AI that the players will need to exploit and overcome to defeat the enemy ships.

Based loosely on [CodeCombat](https://codecombat.com/)

# The Story
Several decades ago, a few of Earth's space agencies detected several large clusters of objects approaching our solar system from across the galactic void, but these signals were difficult to track and verify so the scientific community largely dismissed them as bad data. As newer technologies emerged and the unidentified contacts grew closer, astronomers have been able to confirm their existence and their continued trajectories.

Two weeks ago, those clusters of objects began making _course corrections_. After reviewing the final data received prior to the destruction of several space probes across the solar system, several governments has revealed that not only are they indeed starships but also that they are the hostile vanguard of an invasion force. 

Fortunately, Earth has been preparing for this eventuality ever since the signals were first detected and we are preparing to launch our own defensive forces: drone ships, armed for combat but presenting no risk to human life. Due to the distances involved we cannot directly control these ships in combat, so we are enlisting your help to create the Artificial Intelligence (AI) that will allow our ships to drive off these invaders and protect our homes and our families!

# The Idea
Players will [write C# code](https://github.com/ArenaDave/CodeFighter/wiki/Code-Entry) to command their ships to engage in battle with enemy ships on a 2-dimensional [Combat Grid](https://github.com/ArenaDave/CodeFighter/wiki/Combat-Grid)

Players will attempt to complete [fixed scenarios](https://github.com/ArenaDave/CodeFighter/wiki/Scenarios), each completed scenario unlocking additional scenarios (forming both an instructional path and a game campaign), and the player's score in each scenario will be used for [leaderboards](https://github.com/ArenaDave/CodeFighter/wiki/Leaderboards).

The game will track players and let them store 'libraries' of code snippets for reuse in other levels (my #1 frustration with CodeCombat). These libraries will be limited to a certain size, to avoid bloating the database.

The [game engine](https://github.com/ArenaDave/CodeFighter/wiki/Game-Engine) is 'real-time-turn-based': an entire scenario is simulated server-side, and the animations of the results are sent as a queue to the client to display. Player input is limited to starting the scenario and stopping it, while everything during the run is based on the AI code the player wrote. So to change their ship's AI the player will stop the run, change the code, and start a new run.

# The Tech

## Client-side
Two main screens consisting of HTML/CSS/JS: 
* [Combat Grid](https://github.com/ArenaDave/CodeFighter/wiki/Combat-Grid)
* [Code Entry](https://github.com/ArenaDave/CodeFighter/wiki/Code-Entry)

## Server-side 
[.NET Core and SQL Server tech stack](https://github.com/ArenaDave/CodeFighter/wiki/Server-Tech)

# The Timeline

The app will be developed through an iterative [process](https://github.com/ArenaDave/CodeFighter/wiki/Development-Timeline) to limit the scope of what is being added in each stage.
