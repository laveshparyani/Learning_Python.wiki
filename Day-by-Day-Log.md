# Day-by-Day Log

Every session lives in its own folder. Run any script with Python 3:

```bash
git clone https://github.com/laveshparyani/Learning_Python.git
cd Learning_Python
python Day1/main.py
```

## Day 1: first steps
`print()` statements and basic arithmetic operators.

## Day 2: mini projects
Small programs built to see how a "real" Python project is put together.

| Project | What it does | Needs |
|---|---|---|
| Face Recognition | Detects faces in an image using OpenCV's Haar cascade | `pip install opencv-python` |
| Flappy Bird Game | The classic side-scroller with sprites and sound | `pip install pygame` |
| Snake Game | Snake with a start screen, music and a saved high score | `pip install pygame` |
| Jarvis Virtual Assistant | Listens for voice commands, answers from Wikipedia, opens websites | `pip install pyttsx3 SpeechRecognition wikipedia` (plus a microphone) |
| Love Calculator | A fun name-based "compatibility" calculator | none |

Run the games from inside their folders so the sprite, sound and music paths resolve, e.g.
`cd "Day2/Snake Game" && python Snake.py`.

## Day 3: modules
Installing and importing external modules (`pandas`, `tensorflow`) and using built-in ones
(`hashlib`). Reads a small CSV (`one.csv`).

## Day 4: custom print
Writing a custom print function and more practice with `print()`.

## Day 5: comments and escape sequences
Single and multi-line comments, escape sequences, and `print()` parameters like `sep` and `end`.

## Day 6: data types
Integers, floats, complex numbers, booleans, strings, lists, tuples, dictionaries, `decimal`,
`fractions`, and Python's arbitrary-precision integers.

## Day 7: calculator
A simple calculator that takes two numbers and applies the basic operators.

## Day 8: calculator, improved
The Day 7 calculator reworked, with explanations of each step.
