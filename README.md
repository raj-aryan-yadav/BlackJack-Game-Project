# Day 11: Blackjack Command-Line Game 🃏

This is a terminal-based implementation of the classic casino game, **Blackjack**. I built this project as part of the "100 Days of Code" Python bootcamp to master complex control flow and function interactions.



## 🚀 Key Features
* **Automatic Ace Adjustment:** Logic to handle the Ace (11) switching to (1) if the score exceeds 21.
* **Blackjack Detection:** Checks for an immediate win/loss condition upon dealing the first two cards.
* **Dealer Intelligence:** The dealer follows standard rules, hitting until their score reaches at least 17.
* **Clean UI:** Utilizes ASCII art for a better user experience in the command line.

## 🛠️ Concepts Applied
* **Modular Programming:** Breaking the game into specialized functions like `deal_card()`, `calculate_score()`, and `compare()`.
* **List Manipulation:** Using methods like `.remove()` and `.append()` to manage card hands dynamically.
* **Conditionals & Loops:** Implementing nested `while` loops to manage user turns vs. computer turns.

## 🎮 How to Play
1. Clone this repository.
2. Ensure you have `main.py` and `art.py` in the same directory.
3. Run the script:
   ```bash
   python main.py