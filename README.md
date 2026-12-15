# Quiz-Game

Java 소켓으로 만든 네트워크 퀴즈 게임입니다. 서버가 네트워크 관련 문제 10개를 차례로 보내고, 클라이언트의 답을 채점합니다. 문제당 10점입니다.

## 실행

JDK가 필요합니다.

```bash
cd QUIZGAME
javac *.java
java QuizGameServer
```

서버를 켜 둔 채 다른 터미널에서 클라이언트를 실행합니다.

```bash
cd QUIZGAME
java QuizGameClientGUI   # 화면(Swing) 버전
java QuizGameClient      # 콘솔 버전
```

서버는 9999번 포트를 사용하며, 클라이언트는 같은 컴퓨터의 서버에 접속합니다. 답은 대소문자와 띄어쓰기를 구분하지 않습니다.

## 파일

- `QuizGameServer.java`: 문제 전송과 채점 (스레드 풀로 최대 20명 동시 처리)
- `QuizGameClientGUI.java`, `QuizGameClient.java`: 클라이언트
- `QuizData.java`: 문제와 정답
