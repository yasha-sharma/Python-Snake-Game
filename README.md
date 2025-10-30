# Python-Snake-Game
A classic Snake Game built with Python's Turtle graphics.

# 🐍 Python Snake Game

A classic **Snake Game** implemented using Python's built-in `turtle` graphics library.

## ✨ Features

* **Classic Gameplay:** Control a snake to eat food and grow.
* **Collision Detection:** Game ends upon hitting the wall or the snake's own tail.
* **Score Tracking:** Real-time score display.

## 🕹️ How to Play

1.  **Requirements:** You only need a standard Python 3 installation.
2.  **Run:** Execute the `main.py` file to start the game.
    ```bash
    python main.py
    ```
3.  **Controls:** Use the **arrow keys** (Up, Down, Left, Right) to control the snake.

## 📁 Project Structure

| File | Role |
| :--- | :--- |
| **`main.py`** | Sets up the game screen, initializes objects, and contains the main game loop. |
| **`snake.py`** | Defines the `Snake` class (segments, movement, direction control). |
| **`food.py`** | Defines the `Food` class (inherits from `Turtle`), handling random placement and refreshing. |
| **`scoreboard.py`** | Defines the `Scoreboard` class, handling score display and the 'Game Over' message. |

## 📝 Future Enhancements

* Implement a **high-score** system using file I/O.
* Add more dynamic **game speed** as the score increases.
* Improve boundary detection with a wrap-around feature.

## 🧑‍💻 Author

[Yasha Sharma]
