# 🎮 Quiz Game

A network quiz game built with Java sockets. The server sends ten networking questions one by one and grades each answer. Every correct answer is worth 10 points.

<p align="center"><img src="images/game-window.png" width="340" alt="The game window at question 9: score 80, the typed answer 32, and the feedback Correct"></p>

## 🧩 How it fits together

<img src="images/server-threads.svg" width="100%" alt="Clients connect to the server on port 9999. The accept loop hands each player to one of 20 threads, which read the questions from QuizData. Player 21 waits">

A 21st player can connect, but gets the first question only when another game ends.

## 💬 What they say to each other

<img src="images/one-game.svg" width="100%" alt="The server sends a question, the client sends an answer, and the server replies Correct or Incorrect. This repeats ten times before the final score">

## ▶️ Run it

You need a JDK. Start the server:

```bash
cd QUIZGAME
javac -encoding UTF-8 *.java
java QuizGameServer
```

Keep it running, then start a client in another terminal:

```bash
cd QUIZGAME
java QuizGameClientGUI   # window version (Swing)
java QuizGameClient      # console version
```

The server uses port 9999, and the client connects to a server on the same computer. Answers ignore spaces and upper or lower case.

## ✏️ Make your own quiz

Edit the two lists in `QUIZGAME/QuizData.java`:

```java
public static final String[] questions = {
    "What is the capital of France?",
    "What is the chemical name of H2O?"
};
public static final String[] answers = {
    "paris",
    "water"
};
```

- Keep both lists in the **same order** and at the **same length**.
- Write answers **without spaces**. The server removes spaces from what the player types, so a stored `data link layer` would never match.
- Every question is worth 10 points, so the maximum score changes by itself.

Then run `javac` again and restart the server.

**Playing from another computer?** In `QuizGameClientGUI.java`, change `serverIp` from `localhost` to the address of the computer that runs the server.
