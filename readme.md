# Snake, Water, Gun Game

A simple command-line implementation of the classic “Snake, Water, Gun” hand game (similar to Rock–Paper–Scissors). The user picks Snake (s), Water (w) or Gun (g) and the computer picks a choice at random; the program prints both choices and the result (win / lose / draw).

Source
- [main.py](D:/Python Projects/Snake, Water, Gun Game/main.py)

Quick start
1. Open a terminal and change to the project folder:

   ```powershell
   cd "D:\Python Projects\Snake, Water, Gun Game"
   ```

2. Run the script with Python:

   ```powershell
   python main.py
   ```

3. At the prompt, enter one of:
   - `s` for Snake
   - `w` for Water
   - `g` for Gun

Game rules (as implemented)
- Snake (s) beats Water (w)
- Water (w) beats Gun (g)
- Gun (g) beats Snake (s)
- Same choices → draw

Example session
```
Enter your choice: s
You chose Snake
Computer chose Water
You win!
```

Notes and limitations
- Input is case-sensitive and expects exactly `s`, `w`, or `g`. Invalid input will raise an error.
- The script runs a single round per execution (no loop or score tracking).

Suggested improvements
- Add input validation and friendly error messages (handle unexpected input instead of crashing).
- Accept uppercase or full-word inputs (e.g., `S`, `snake`).
- Add a replay loop and keep score across rounds.
- Add unit tests for the game logic and a `--rounds` or `--seed` option for deterministic testing.

License
- Public domain / permissive — include your preferred license when publishing to GitHub.

Enjoy the game!