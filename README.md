# Subway_Surfers
Subway Surfers : C++ OOP Recreation
A terminal to-graphical endless runner game built in C++ using SFML, developed as an Object-Oriented Programming course project. Inspired by the classic Subway Surfers mobile game, the player runs across three lanes, dodging obstacles and collecting coins while the game speed progressively increases.
Features

Smooth animated gameplay with sprite-based player run cycles (12-frame animation)
Three-lane track system with procedurally spawned obstacles and coins
Obstacle variety :Fences, Cones, Barriers, and Trains, each implemented as derived classes of a base Obstacle class
Power-up system :Jetpack, Shield, Magnet, and Double Coin, following an inheritance-based PowerUp hierarchy
Score & leaderboard tracking with persistent high score saved to file
Full game state machine — Menu, Playing, Paused, Game Over, Leaderboard, and Instructions screens
Sound effects & background music via SFML Audio for collisions, coin pickups, and power-ups
OOP design with dedicated classes for Player, GameEngine, TrackManager, ScoreManager, Coin, and a custom templated GameList utility

Tech Stack

Language: C++
Graphics/Audio: SFML (Simple and Fast Multimedia Library)
Build output: Compiled binary (game) + object file

Project Structure
src/
├── main.cpp
├── GameEngine/
├── Player/
├── Obstacles/      (Barrier, Cone, Fence, Train)
├── PowerUps/       (Jetpack, Shield, Magnet, DoubleCoin)
├── Managers/       (TrackManager, ScoreManager)
├── Coin/
└── Utils/          (GameList template, FileHandler)
assets/
├── textures/
└── fonts/
