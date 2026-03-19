# Quiz App with Multiple Screens

An Android quiz app with 3 screens — Start, Quiz, and Results — demonstrating Activity navigation using Intents, data passing, countdown timer, and state saving.

---

## Output Screenshots

<p align="center">
  <img src="https://github.com/user-attachments/assets/d0871136-58f8-49cb-a620-84254a1f8486" width="22%"/>
  <img src="https://github.com/user-attachments/assets/391e4284-2409-4922-9403-32e9445f916f" width="22%"/>
  <img src="https://github.com/user-attachments/assets/c076184e-0ff4-4671-9935-71fb2d470f7e" width="22%"/>
  <img src="https://github.com/user-attachments/assets/a14f0cba-910f-4d7f-80ea-c72f2148c97f" width="22%"/>
</p>

---

## Features

- 3 Activities: `MainActivity` → `QuizActivity` → `ResultActivity`
- Player name passed via `Intent.putExtra()`
- 5 questions, 4 options each, using `MaterialCardView` + `RadioButton`
- **15-second countdown timer** per question using `CountDownTimer`
- Green highlight for correct answer, red for wrong after submit
- Score and player name passed to ResultActivity
- Result message based on percentage (Excellent / Good / Not bad / Better luck)
- **Share result** via implicit Intent (`ACTION_SEND`)
- `onSaveInstanceState` saves question index and score on rotation

---

## Quiz Questions

| # | Question | Correct Answer |
|---|----------|---------------|
| 1 | Capital of France? | Paris |
| 2 | Red Planet? | Mars |
| 3 | 5 + 7 = ? | 12 |
| 4 | Who wrote Romeo and Juliet? | William Shakespeare |
| 5 | Largest ocean on Earth? | Pacific |

---

## Project Structure

```
src/main/java/com/project/mod3cs1/
├── MainActivity.kt       ← Name input + Start Quiz
├── QuizActivity.kt       ← Questions, timer, feedback, score
└── ResultActivity.kt     ← Score display + Play Again + Share

res/layout/
├── activity_main.xml     ← Logo, name input, start button
├── activity_quiz.xml     ← Question card, 4 option cards, timer
└── activity_result.xml   ← Score card, two buttons
```

---

## Requirements

- Android Studio Hedgehog or later
- Min SDK: 24
- Language: Kotlin
- Theme: Material Components Purple (`#6200EE`) + Cyan Accent (`#00B8D4`)
