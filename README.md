# Flying Pig

Flying Pig is a 2D arcade game inspired by Flappy Bird, developed as a personal project using C++ and SFML. The objective is to guide an animated flying pig through a series of moving obstacles and score points by passing through the gaps between pipes.

The project explores object-oriented programming, real-time game logic, 2D rendering, and custom collision detection.

## Features

- Gravity-based player movement and keyboard-controlled jumps.
- Sprite-sheet animation of the player character.
- Randomly generated pipe pairs with a fixed gap and varying heights.
- Custom collision detection between the player and obstacles.
- Score tracking based on passed obstacles.
- Main menu, restart screen, and exit confirmation.
- Resizable game window with aspect-ratio preservation.

## Technical Implementation

The code is organized into classes with separate responsibilities for gameplay, animation, collision detection, and UI rendering.

| Component | Responsibility |
| --- | --- |
| `Game` | Coordinates gameplay updates, obstacle management, collision checks, scoring, and restart handling. |
| `Player` | Handles player movement, velocity, gravity, and rendering. |
| `Animation` | Updates sprite-sheet texture rectangles based on elapsed time. |
| `Pipe` | Represents obstacle pairs and handles randomized generation, movement, and rendering. |
| `Collider` | Implements geometric collision checks using rectangle vertices and triangle-area calculations. |
| `Button` | Provides reusable textured UI elements with centered text. |
| `main.cpp` | Handles the main game loop, window events, asset loading, and screen transitions. |

### Game Loop and Movement

The main loop processes keyboard, mouse, and window events, updates the game state, and renders the current frame. Elapsed time is measured using `sf::Clock` and passed to gameplay and animation updates. Movement is based on delta time rather than a fixed displacement per frame.

### Obstacle Generation

Pipe heights are randomized using `std::uniform_real_distribution`, while maintaining a fixed vertical gap. Active obstacles are stored in a `std::deque<Pipe>`, allowing new obstacles to be appended and off-screen obstacles to be removed from the front.

### Collision Detection

The `Collider` class implements a custom rectangle collision test. It checks whether a corner of either rectangle lies inside the other by comparing the sum of triangle areas with the rectangle's area. This approach is a geometric implementation for the game's obstacles rather than a general-purpose collision engine.

## Controls

| Input | Action |
| --- | --- |
| Space | Start gameplay or make the pig jump (on key release). |
| Left mouse button | Navigate menus and select buttons. |

## Technologies

- C++20
- SFML 3.0.0 - graphics, window management, input, and timing
- C++ Standard Library - containers and random number generation
- Visual Studio 2022 / MSVC

## Project Structure

```text
Flying-Pig/
├── README.md
└── FlyingPig/
    ├── FlyingPig.sln
    ├── FlyingPig.vcxproj
    ├── main.cpp
    ├── Game.h / Game.cpp
    ├── Player.h / Player.cpp
    ├── Animation.h / Animation.cpp
    ├── Pipe.h / Pipe.cpp
    ├── Collider.h / Collider.cpp
    ├── Button.h / Button.cpp
    ├── sfml/
    └── Game assets (textures and fonts)
```

## Project Status

This is a personal learning project developed in May–June 2025. The settings screen includes a music checkbox and volume slider as UI controls; audio playback is not implemented.
