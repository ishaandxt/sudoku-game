
# Sudoku Game

An interactive Sudoku game developed using Python and Pygame,
featuring randomized puzzle generation, multiple difficulty
levels, and a graphical user interface.

Developed collaboratively at the University of Florida as part
of COP3502C — Programming Fundamentals 1.

## Project Overview

This project combines object-oriented programming, algorithms,
and graphical user interface development to create an
interactive Sudoku experience.

Players can select a difficulty level, navigate the board,
sketch potential solutions, submit numbers, and restart or
reset the game.

## Key Features

- Randomized Sudoku puzzle generation
- Three difficulty levels:
  - Easy: 30 empty cells
  - Medium: 40 empty cells
  - Hard: 50 empty cells
- Interactive 9x9 Sudoku board
- Keyboard and mouse navigation
- Cell selection and highlighting
- Number sketching and submission
- Reset, restart, and exit functionality
- Graphical user interface using Pygame

### Project Demonstration

[Watch the Sudoku Game Demonstration](sudoku-demo.mp4)


## Technologies Used

| Technology | Application |
|---|---|
| Python | Core application development |
| Pygame | Graphical user interface and event handling |
| Object-Oriented Programming | Cell and Board architecture |
| Recursive Backtracking | Sudoku puzzle generation |
| Git | Version control |
| GitHub | Collaborative development |
| PyCharm | Development environment |

## Technical Architecture

```mermaid
flowchart TD
    A[Start Screen] --> B[Difficulty Selection]
    B --> C[Sudoku Generator]
    C --> D[Board Initialization]
    D --> E[Cell Objects]
    E --> F[Main Game Loop]
    F --> G[Keyboard and Mouse Input]
    G --> H[Board Updates]
    H --> I[Game State Evaluation]
    I --> F
```

## Project Structure

| File | Purpose |
|---|---|
| sudoku.py | Main application, Cell and Board classes, and game loop |
| sudoku_generator.py | Sudoku puzzle generation |
| sudoku_old.py | Earlier application version |
| main.sh | Shell script |

## My Contributions

**Role: Group Leader and Developer**

### Technical Contributions

- Developed and contributed to the Cell class,
  supporting individual cell behavior and rendering.
- Contributed to the main application and game loop.
- Implemented and integrated application functionality
  with other project components.
- Participated in testing, debugging, and resolving
  application issues.
- Collaborated with teammates to integrate individual
  components into a functioning application.

### Leadership Contributions

- Took the initiative to form the project team.
- Served as the group leader throughout development.
- Coordinated collaboration and communication
  among team members.
- Helped drive project integration and completion.
- Took initiative in addressing technical challenges
  throughout the project.

## Getting Started

### Prerequisites

- Python 3
- Pygame

### Installation

Clone the repository:

```bash
git clone https://github.com/ishaandxt/sudoku-game.git
cd sudoku-game
```

Install Pygame:

```bash
python -m pip install pygame
```

Launch the application:

```bash
python sudoku.py
```

## How to Play

1. Launch the application.
2. Select Easy, Medium, or Hard difficulty.
3. Select an empty cell using the mouse or arrow keys.
4. Enter a number to sketch a potential solution.
5. Press Enter to submit the number.
6. Complete the Sudoku board.

Use Reset to restore the starting board, Restart to return
to the difficulty selection screen, or Exit to close the game.

## Challenges and Learning Outcomes

- Applying object-oriented programming in a
  multi-component application.
- Managing keyboard and mouse events.
- Integrating independently developed components.
- Debugging application behavior.
- Using Git and GitHub in a collaborative environment.
- Developing technical leadership and teamwork skills.

## Future Improvements

- Timer and scoring system
- Hint functionality
- Improved graphical interface
- Automated unit testing
- Additional difficulty settings
- Save and resume functionality

## Skills Demonstrated

- Python Programming
- Object-Oriented Programming
- Software Development
- Algorithmic Thinking
- GUI Development
- Testing and Debugging
- Version Control
- Team Collaboration
- Project Leadership

## Acknowledgments

This application was developed collaboratively as a group
project for COP3502C at the University of Florida.

The original repository and contribution history are preserved
through this fork.

[Original Group Repository](https://github.com/lucas-archibald/COP3502C-Sudoku-Group63)

## Author

**Ishaan Dixit**

Group Leader and Developer

Computer Science | University of Florida

[GitHub](https://github.com/ishaandxt)


