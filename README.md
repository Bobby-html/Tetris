# Optimized Tetris-Style Game Engine

## Overview
This project is a custom, from-scratch implementation of a classic Tetris-style puzzle game. Developed in C++, it serves as a practical exploration of highly optimized game loops, efficient memory management, and dynamic rendering logic. The overarching goal of this project was to move beyond basic functional programming and implement an elegant, resource-efficient system architecture.

## Key Features
* **Custom Game Loop:** Features a decoupled update-and-render game loop, ensuring smooth input handling and consistent frame rates regardless of hardware execution speed.
* **Optimized Rendering Logic:** Minimizes draw calls by updating screen states only when grid data fundamentally changes, demonstrating a deep understanding of resource management.
* **Dynamic Matrix Rotations:** Implements mathematically efficient 2D array transformations to handle the rotation of various Tetromino shapes without memory bloat.
* **Algorithmic Collision Detection:** Utilizes precise boundary and overlap checking algorithms to manage grid boundaries, piece locking, and line-clearing mechanics.
* **State Management:** Clean separation of game states (Menu, Playing, Game Over) using object-oriented principles to ensure scalable code architecture.

## Technical Concepts Demonstrated
* **System Architecture:** Bridging the gap between raw algorithmic logic and visual output using the Simple and Fast Multimedia Library (SFML).
* **Memory & Resource Management:** Efficient handling of textures, sprites, and fonts to prevent memory leaks during extended game sessions.
* **Data Structures:** Extensive use of 2D matrices and standard template library (STL) vectors to manage the dynamic state of the play grid.

## Prerequisites
* A C++17 compatible compiler (e.g., GCC, Clang, or MSVC).
* **SFML (Simple and Fast Multimedia Library)** installed and configured on your system.

## Compilation Instructions
If you are compiling via the command line using `g++` and have SFML installed, you can build the project using the following command:

```bash
g++ -c main.cpp game.cpp
g++ main.o game.o -o TetrisOptimized -lsfml-graphics -lsfml-window -lsfml-system
