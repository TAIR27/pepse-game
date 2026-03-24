# pepse-game
Java-based 2D platformer featuring infinite world generation, Perlin noise terrain, and modular OOP architecture

## Features
- Infinite world generation based on player position  
- Procedural terrain using Perlin noise  
- Player mechanics: movement, jumping, and energy system  
- Dynamic environment: trees, fruits, clouds, and weather effects  
- Day & night cycle with smooth transitions  
- Event-driven interactions (e.g., rain triggered by player actions)

## Architecture
The project is built using a modular OOP design with clear separation of responsibilities:

- **PepseGameManager** – initializes and manages the game world  
- **InfiniteWorldManager** – handles dynamic loading/unloading of world elements  
- **Terrain** – generates ground using noise functions  
- **Avatar** – player logic and interactions  
- **Flora & Factories** – responsible for generating trees and vegetation  
- **DayNight package** – manages sun, night, and visual transitions  

## Design Patterns
- **Factory Pattern** – used for creating trees, leaves, and fruits  
- **Observer / Callback** – event-driven interactions (e.g., jump triggers rain)  
- **Separation of Concerns** – clear distinction between game logic and visual components  
- **Single Responsibility Principle** – each class has a focused responsibility  

## Technologies
- Java  
- Object-Oriented Programming (OOP)

## How to Run
1. Open the project in your IDE (e.g., IntelliJ / Eclipse)  
2. Run the main game class  
3. Enjoy the game  

---

## Author
Tair Israeli
