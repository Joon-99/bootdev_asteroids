# Asteroids

A basic Asteroids remake in Python using pygame.

## Features

- Player-controlled spaceship with rotation and movement
- Asteroids that split into smaller pieces when shot
- Shooting mechanics
- Sprite-based architecture with update and draw groups
- Game state logging for analysis

## Requirements

- Python 3.13+
- pygame 2.6.1+

## Setup

```bash
# Create and activate virtual environment
uv venv
source .venv/bin/activate

# Install dependencies
uv pip install -r pyproject.toml
```

## Running

```bash
uv run main.py
```

Or directly:
```bash
python3 main.py
```

## Controls

- **Left/Right Arrow** — Rotate ship
- **Up Arrow** — Thrust forward
- **Down Arrow** — Thrust backward
- **Space** — Shoot (if implemented)
- **Close Window** — Quit

## Architecture

- `player.py` — Player spaceship class
- `asteroid.py` — Asteroid class with split logic
- `asteroidfield.py` — Spawns and manages asteroids
- `shot.py` — Projectile class
- `circleshape.py` — Base sprite class with position/velocity
- `logger.py` — Game state logging to JSONL
- `main.py` — Game loop and initialization