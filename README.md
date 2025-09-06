# 🎮 Guess the Word (Python Hangman-Style Game)

## 📌 Overview
This is a Python program that simulates a **Guess the Word** game (similar to Hangman).  
A secret word is chosen randomly from a word bank, and the player tries to guess the word by entering one letter at a time.  

The game works in:
- ✅ CodeHS (Unit 10 assignment)
- ✅ Python IDLE
- ✅ PyCharm
- ✅ Any Python 3 interpreter

---

## ▶️ How to Run

### Option 1: Python IDLE
1. Open IDLE.
2. Save the file as `guess_the_word.py`.
3. Press **F5** or select **Run → Run Module**.

### Option 2: Terminal / Command Line
```bash
python3 guess_the_word.py
Option 3: PyCharm
Create a new project.
Add guess_the_word.py to the project.
Right-click and select Run.
Option 4: CodeHS
Copy the code into the Unit 10 editor.
Click Run.

🕹️ How to Play
The program starts by displaying dashes (-) representing each letter of the secret word.
Enter one letter at a time:
    
✅ Correct guess → the letter is revealed.
❌ Wrong guess → you lose a life.

The game ends when:
    
🎉 You guess the full word, or
💀 You run out of lives.
Example Run:
Welcome to Guess the Word!
The word has 6 letters.
------
Enter a letter: p
Correct!
Word so far: p-----
Lives left: 6
Guessed letters: ['p']

⚙️ Features

Random word chosen from a word bank.
Tracks guessed letters and prevents duplicates.
Input validation (only one letter allowed).
Error-handling to avoid crashes.
Customizable number of lives.

🔧 How to Modify

Change number of lives:
In main():
lives = 6
Adjust this number.

Add more words to the word bank:
word_bank = ["python", "variable", "function", "loop", "programming", "codehs"]
Set your own word instead of random:
secret_word = "yourwordhere"

Change win/lose messages:
print("🎉 Congratulations! You guessed the word:", secret_word)
print("❌ Out of lives. The word was:", secret_word)

📚 How the Code Works
main() → runs the game loop, tracks lives and progress.
get_guess() → asks for player input and ensures it’s a valid letter.
update_dashes() → updates the dashed word when the guess is correct.
