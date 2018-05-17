# CS 410P Rust Project

Game title ideas:
* Ferris' Day Off
* Ferris Crustacean's Day Off
* Ferris Crustacean and the Invasion of the Null Pointers

## Overview

### Genre

Side-scrolling, or possibly overhead space-shooter. Doesn't necessarily have to be in space.

### Core Gameplay Mechanics Brief

You are Ferris, the loveable Rustacean mascot. You must shoot and kill all other programming languages and any bugs they may produce. You can:

* Move up, down, left right
* Shoot bullets (ampersand bullets?)
* Maybe pick up power-ups (rustups?)
* Fight off coding bugs and defeat the 3 programming language bosses: C, C++ and Java!

### Targeted platforms


* Works on Windows
* Should (?) work on Linux if possible

## Core Gameplay Mechanics (Detailed)

### Player Health

The player will start up with 5 shield. After the shield depletes, they permanently die.

### Player Movement

The player should be able to move in any direction with instantaneous velocity. Dodging enemies, obstacles and bullets in this genre is done with constant speed, though it may be increased with power-ups. Releasing movement keys should stop the player immediately.

### Player Fire

The player should shoot a steady stream of bullets forward whenever the fire key is depressed. Power-ups may double or triple the stream of bullets. Movement to the side does not affect the side-to-side position of bullets that have already been fired.

### Enemies

* Movement - Basic enemies move in simple, predictable patterns defined by sin/cos or linear motion.
* Fire - Basic enemies fire slow, steady bullets in the general direction of Ferris.
* Defeat - Die with one bullet, and have a chance of dropping a powerup for Ferris.

### Boss

* Movement - Bosses move side-to-side slowly across the width of the screen.
* Fire - Bosses fire a spread of bullets in all directions according to sin/cos and mod'ed patterns that player must dodge.
* Defeat - Die after a certain number of hits (maybe display health bar somewhere?)

## Story

(TL;DR version, for artwork and gameplay inspiration)

## Assets
Game assets may need to be downloaded from an assets repository if they cannot be packaged by a rust crate.
* Textures
  * Player - Crab or crab-themed ship
  * Enemies - Programming language mascots or programming-themed ships
    * C
    * C++
    * Java
    * Go
  * Bullet - Simple ascii characters might be fun, but have to test visibility
  * Power-up - Rust crates
  * Background - Generated terrain, maybe with circuit board theme
* Music - Royalty-free spacey, dancy techno music would sound good
  * Level music - "Hyperbola" - http://sampleswap.org/mp3/song.php?id=432
  * Boss fight music - "Reaktion" - https://sampleswap.org/mp3/song.php?id=5
* Sounds (retro arcade sounds would be nice)
  * Game start sound 
  * Bullet shoot
  * Bullet hit
  * Enemy explosion
  * Power-up pickup
  * Player explosion

## Roadmap
#### Week 1

* Research game engine and proper system architecture. 
* Design folder structures and project layout.

#### Week 2-3

* Design and implement features of the game.
  * Game entity framework. 
  * Game system design pattern with menu and runnable states.
  * Entity spawning, destruction, and AI logic system.
  * Entity collision detection with bullets and the player.
  * Player reward system and endgame.
  * Optional: Boss encounter scenario.

#### Week 4

* Write unit tests to test the main features.
* Do post-mortem project document.
 
