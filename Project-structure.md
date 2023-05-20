# Project Structure
The project is divided into 3 major parts:
* Game Constants - provide descriptions of the in game items, activities, player stats and so on (src/GameConstants)
* Game Engine - runs game loop, provides in-game logic implementation (src/GameEngine)
* Frontend - renders in-game components from Game Constants on screen (src/Components)

## Game Engine
All of the game variables are stored in React.Context objects, namely playerContext and gameContext. When the page first loads they are loaded from browser localStorage if it is not empty. The game engine executes update functions (src/GameEngine/Managers) on every tick, which update context objects based on current player state and game variables. It also stores values in browser localStorage periodically (default value is every 10 seconds). Game Managers implement handling of basic mechanics, such as Breakthroughs, Activities (like Crafting, Mining and so on), Training, Fighting and more.

## Game Constants
Game constants folder contains descriptions of the game objects. Which skills and stats player has, which items exist. What can be crafted and how, Manuals, that player can cultivate, cultivation realms, enemies and more. All of the objects are specified in json format. The actual handling logic is in Game Engine.

## Components
A frontend using Mui. Provides game layout and displays the game.