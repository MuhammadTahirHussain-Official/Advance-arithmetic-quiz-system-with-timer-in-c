# Arithmetic Quiz Center

A terminal-based interactive arithmetic quiz application in C that supports user sign-up and login, multiple arithmetic operations, difficulty levels, score tracking, and varied feedback. Designed for engaging practice and quick mental math, suitable for students, teachers, and anyone seeking to sharpen calculation skills.

---

## Features

- **User Registration & Login**  
  Secure sign-up and login with credential storage in `users.txt`.

- **Quiz Operations**  
  Supports Addition, Subtraction, Multiplication, Division, and a Mixture of all types.

- **Difficulty Levels**  
  Three difficulty levels available:  
  - Easy (Level 1)  
  - Medium (Level 2)  
  - Hard (Level 3)  

- **Timed Responses**  
  Each quiz round is limited to 2 minutes, encouraging quick thinking.

- **Score and Feedback**  
  Tracks correct and incorrect answers per session, provides percentage score, and gives encouraging/guiding remarks after each answer.

- **Progression System**  
  Users can advance to higher difficulties if they score 70% or more, or receive advice to seek help if struggling.

- **Input Timeout**  
  Prompts time out if the user does not respond in time.

- **Console Colors**  
  Uses ANSI escape sequences for colored output (except on older Windows systems where support may require additional configuration).

---

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [File Structure](#file-structure)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## Installation

1. **Clone the repository:**
   ```sh
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   cd YOUR_REPO_NAME
   ```

2. **Compile the code:**
   For Windows (with MinGW or similar, needs `conio.h`):
   ```sh
   gcc final.c -o quiz.exe -lm
   ```

   For Linux/macOS:  
   This code uses `conio.h`, which is not standard on Unix-like systems. You may need to adapt the code for keyboard input and timeout, or use a compatible implementation/library.

3. **Run the application:**
   ```sh
   ./quiz.exe         # Windows
   # or
   ./a.out            # after 'gcc final.c -o a.out' for other platforms
   ```

---

## Usage

1. **Sign up**: Enter a unique username and password.
2. **Login**: Use your credentials to log in.
3. **Choose a quiz type**: Addition, Subtraction, Multiplication, Division, or Mixture.
4. **Select difficulty**: Easy, Medium, or Hard.
5. **Take the quiz**:  
   - 10 random questions are generated per round.
   - Enter your answers quickly (2-minute time limit for all questions).
   - Immediate feedback after each response.
6. **End of Round**:  
   - Score and percentage are displayed.
   - Proceed to next difficulty if you score ≥70%, or retry as needed.

### Example Run
```
================**** WELLCOME ****================
Hello! Welcome to Arithmetic Quiz Center!
Please sign up if you do not have any account
--------------------------------------------------

1. Signup
2. Login
3. Exit
```
...and so on.

---

## File Structure

```
final.c           # Main source code
users.txt         # Stores registered user credentials (created automatically)
README.md         # This file
```

---

## Configuration

- No additional configuration needed. User data is stored in `users.txt` in the working directory.
- Uses colored output via ANSI codes; may require ANSI plugin or command prompt configuration on some versions of Windows.

---

## Troubleshooting

- **`conio.h` Not Found (Linux/macOS):**  
  This header is Windows-specific. For portability, replace keyboard and timeout routines with POSIX-compliant alternatives.

- **Permission Errors:**  
  Ensure you have permission to write `users.txt` in the program's directory.

- **Color Not Showing Correctly:**  
  Some terminals may not support ANSI colors by default.  
  - On Windows, try running in newer Command Prompt/Windows Terminal or use `ANSICON`.

---

## Contributing

1. Fork this repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to your branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the [MIT License](LICENSE) - see the LICENSE file for details.

---

## Acknowledgements

- ANSI color codes & terminal UX inspiration.
- All contributors and open-source projects referenced during development.

---

**Enjoy learning and improving your arithmetic skills!**
