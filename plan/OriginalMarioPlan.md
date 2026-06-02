\# Super Mario Game\*\*Some Super Mario games\*\*



\## \[\*\*Super Mario Bros. (1985) (Wiki)\*\*](https://en.wikipedia.org/wiki/Super\_Mario\_Bros.)



\*\*Reference:\*\* \[\*\*Super Mario Bros. (1985) Full Walkthrough NES Gameplay \\\[Nostalgia\\]\*\*](https://www.youtube.com/watch?v=rLl9XBg7wSs)



\## \[\*\*New Super Mario Bros (Wiki)\*\*](https://en.wikipedia.org/wiki/New\_Super\_Mario\_Bros.)



Reference: \[New Super Mario Bros. DS HD - Full Game 100% Walkthrough](https://www.youtube.com/watch?v=fCsu\_Eq0tbw)



\# \*\*Project description\*\*



\## \*\*Objectives\*\*



In this project, you will develop a 2D Mario-style game using C++ with an emphasis on Object-Oriented Programming (OOP) principles. You are required to implement inheritance, encapsulation, polymorphism, and abstraction. Additionally, you must incorporate at least 5 design patterns (Factory, Singleton, Observer, ...) to create a modular, extensible, and well-structured game.



\## \*\*Requirements\*\*



\#### \*\*Inheritance and Polymorphism:\*\*



1\.  \*\*Example for Character System\*\*:

&#x20;   - A base class Character that defines the common attributes and methods (e.g., position, movement, jump).

&#x20;   - Derive specific character classes, such as Mario, Luigi, Enemy, etc., from the base Character class.

&#x20;   - Each character class should have unique behaviors or attributes (e.g., Mario can grow with a power-up, enemies can have different movement patterns).

2\.  \*\*Example for Items and Power-ups\*\*:

&#x20;   - A base class Item with common methods like activate() and collect().

&#x20;   - Derive item classes like Mushroom, Coin, FireFlower, etc., from Item, each with different effects on characters.

&#x20;   - Ensure each item interacts with the player character differently, affecting attributes like size, speed, or abilities.

3\.  \*\*Example for polymorphism:\*\* use polymorphism to handle different types of characters and items in a unified way (e.g., an array or vector of Character\\\* to hold Mario, Luigi...).



\#### \*\*Game Design Patterns:\*\*



\- - \*\*Factory Pattern\*\*: Use the Factory design pattern to instantiate characters and items dynamically. For example, depending on the level, different items or enemies should be created without directly specifying the classes.

&#x20;   - \*\*Singleton Pattern\*\*: Implement the Singleton pattern for the game manager or sound controller to ensure there is only one instance controlling the game state or sound effects.

&#x20;   - \*\*Others..\*\*.



\#### \*\*Levels:\*\*



\- - The game must have 3 levels with increasing difficulty. Students can build 3 levels the same as the sample above.



\#### \*\*User Input and Interaction:\*\*



\- - Capture user inputs (keyboard or controller) to control Mario’s movements like walking, jumping, and interacting with objects.

&#x20;   - Implement collision detection to allow Mario to interact with enemies, items, and level boundaries.



\#### \*\*Environment, Graphics and Sound:\*\*



\- - 2D/3D graphics game

&#x20;   - Implement basic sound effects for actions like jumping, collecting items, or defeating enemies.

&#x20;   - Game Engine:

&#x20;       1.  \*\*SFML:\*\* https://www.sfml-dev.org/learn.php

&#x20;       2.  \*\*SDL:\*\* https://www.libsdl.org/

&#x20;       3.  \*\*raylib:\*\* https://www.raylib.com/games.html

&#x20;       4.  \*\*Box2d\*\*: https://github.com/erincatto/box2d



\#### \*\*Game State Management:\*\*



\- - Use OOP principles to manage game states, such as starting the game, pausing, and ending the game.

&#x20;   - Store and update player progress, like score and remaining lives.

&#x20;   - Save/Load Game: Provide functionality to save and load game progress using file handling in C++.



\#### \*\*\_Advanced features:\_\*\*



1\.  \*\*AI for Enemies\*\*:

&#x20;   - Implement basic AI for enemy characters (e.g., Goombas or Koopas) that move automatically and interact with Mario based on proximity.

2\.  \*\*Multiple Player Characters:\*\*

&#x20;   - Allow the player to switch between Mario, Luigi, or other characters, each with different abilities (e.g., Luigi can jump higher but runs slower).

&#x20;   - Add a character selection screen at the beginning of the game or between levels.



\#### \*\*\_Bonus features:\_\*\*



\- - Allow players to create and design their own levels, saving them as files that can be loaded and played later. This would require students to think about serialization and file handling.  

&#x20;       



\## \*\*Deliverables\*\*



1\.  \*\*Source Code\*\*: Well-documented \*\*\_C++ source code\_\*\* implementing the game.

2\.  \*\*Design Documentation\*\*:

&#x20;   - Class diagrams.

&#x20;   - Sequence diagrams explaining the use of design patterns (\*\*\_optional\_\*\*).

&#x20;   - Description of how OOP principles, design patterns are applied in the game.

&#x20;   - A demo video.  

&#x20;       <br/>



\## \*\*Evaluation Criteria\*\*



\- Correct and efficient implementation of OOP concepts (inheritance, polymorphism, encapsulation).

\- Effective use of 5 design patterns.

\- Code readability, modularity, and adherence to C++ coding standards.

\- Functionality and playability of the game.

\- Creativity and originality in game mechanics and design.  

&#x20;   



\# \*\*Disclaimer\*\*



This game is a non-commercial, educational project created solely for learning and teaching purposes. All intellectual property rights of the original game and its assets belong to their respective owners. This project does not aim to infringe on any copyrights and is not intended for distribution or sale. No financial profit is being made from this project. If you are the copyright holder and have concerns about this use, please contact us to address them promptly.



\# \*\*Rubric for Super Mario Bros. Final Project\*\*



\*\*Functionality (65 points)\*\*



\- Player Inputs, Movement and Collision (20 points)

\- Enemy Behavior (10 points)

\- Power-Ups and Items (10 points)

\- 3 Level Completion (15 points)

\- Sounds (10 points): effect, background



\*\*Design and Implementation (35 points)\*\*



\- Object-Oriented Design (10 points)

\- \*\*Check 5 design patterns (25 points)\*\*



\*\*Additional Requirements (15 points)\*\*



\- AI (5 points)

\- Multiple players (5 points)

\- 3D Game (5 points)



Google Sheet



https://docs.google.com/spreadsheets/d/11P1AgDmA\_io1BZS3azFMiLdnxrxHj0iNQif\_vrhir5o/edit?usp=sharing

