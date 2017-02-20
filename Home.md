Welcome to the CodeFighter wiki!

Based loosely on [CodeCombat](https://codecombat.com/)

# The Game Idea
Players will write .NET code to command their ships (starting with 1 ship and moving to fleets) to engage in battle with enemy ships on a 2-dimensional grid.

Scenarios are pre-generated (XML? JSON?); eventually players should be able to customize their fleet (future feature: ship building?), unlock tech (research tree, freemium opportunity), and earn loot (freemium-opportunity as well).

A database will track players and their fleets, as well as let players store 'libraries' of code snippets for reuse in other levels (my #1 frustration with CodeCombat).

Game is 'real-time-turn-based': each turn is simulated and displayed, then the next turn is automatically simulated and displayed. Player input is limited to starting the level and stopping the level, everything during the level is run based on the AI code the player wrote.

Client-side: Execution screen is HTML 5 Canvas with JavaScript to update sprites (sprite-map, HTML manifest), when the animation queue is empty, hit the server to request the queue for the next 'turn'. Input screen is basic multi-line text box, "begin battle" button, and list of commands. Eventually will need to have some sort of IntelliSense during typing?

Server-side is ASP.NET Web Forms (or WebAPI with raw .html pages for speed?) C# code with MS-SQL database (Entity Framework for data layer) running on Azure.
