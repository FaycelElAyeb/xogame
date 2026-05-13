# XO Game 🎮

A simple two-player Tic-Tac-Toe (XO) game built with plain HTML, CSS, and JavaScript. No dependencies, no build step.

## Features

- Two-player turn-based gameplay (X and O)
- Active player indicator
- Win detection (rows, columns, diagonals) with cell highlight
- Draw detection
- Score tracker across rounds
- Clean, responsive UI

## Run Locally

Just open the file directly in your browser:

```
xo-game/index.html
```

## Run with Docker

### 1. Build the image

```bash
docker build -t xo-game .
```

### 2. Run the container

```bash
docker run -d -p 8080:80 --name xo-game xo-game
```

### 3. Open in browser

```
http://localhost:8080
```

### Stop the container

```bash
docker stop xo-game
docker rm xo-game
```

## Project Structure

```
xo-game/
├── index.html   # Game UI, logic, and styles (single file)
├── Dockerfile   # nginx-based Docker setup
└── README.md    # This file
```

## How to Play

1. Player **X** always goes first
2. Players take turns clicking cells on the 3×3 board
3. First to get 3 in a row (horizontally, vertically, or diagonally) wins
4. If all 9 cells are filled with no winner, it's a draw
5. Click **New Game** to reset the board — scores are kept across rounds
