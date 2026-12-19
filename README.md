# MyTypingTutor

**Typing tutor desktop application**, built in Python as my BSc (Hons) Computing dissertation project at Arden University (2022).

<!-- Add a screenshot here -->

## Features

- **User accounts**: registration and login, stored in a local SQLite database
- **Text exercises**: type a text with Start / Pause / Finish controls; the app times the attempt and compares the typed text with the original (difflib) to detect mistakes
- **Personalised word drills**: each user's mistyped words are saved in the database and replayed in word drills, so practice targets their own weak spots
- Instruction screens before each exercise type

## Tech stack

Python · Tkinter (GUI) · SQLite · difflib

## Project structure

| File | Role |
|---|---|
| `MyTypingTutorLogin.py` | registration and login window, database setup |
| `MyTypingTutorMainMenu.py` | main menu (text exercises, word drill) |
| `MyTypingTutorTextExercise.py` | text exercise screen |
| `Timing.py` | start / pause / finish timer and mistake detection |
| `MyTypingTutorWordDrill.py` | word drill built from the user's saved mistakes |
| `MyTypingTutor*Instructions.py` | instruction screens |
| `Data.py` | shared session state (connected user, database, drill progress) |

## Run it

```bash
python MyTypingTutorLogin.py
```

Requires Python 3 (Tkinter and SQLite are included in the standard library).

---

**Nabila Anbari** · [LinkedIn](https://www.linkedin.com/in/nabila-anbari-dev) · [GitHub](https://github.com/nanbari)
