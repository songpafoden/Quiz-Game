# 🎮 Quiz Game

A network quiz game built with Java sockets. The server sends ten networking questions one by one and grades each answer. Every correct answer is worth 10 points.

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

## 📁 Files

| File | Job |
|---|---|
| `QuizGameServer.java` | Sends questions and grades answers, with a thread pool for up to 20 players at once |
| `QuizGameClientGUI.java` | Window client |
| `QuizGameClient.java` | Console client |
| `QuizData.java` | Questions and answers |
