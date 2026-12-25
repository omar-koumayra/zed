![Astronaut Victor Glover, redrawn by Zed in five styles](zed-styles.jpg)

# Zed

A personal assistant that runs on my Android phone, with no server behind it. I use it in WhatsApp and by voice.

## What it does

- **Everyday help:** tracks shared bills in dollars and Lebanese pounds, sets reminders, and refines texts and emails
- **Voice commands:** opens apps, translates, sets timers and writes messages. It always asks before sending one
- **Memory:** remembers people, facts and routines when I ask it to. This stays on the phone
- **Photo art:** paintings, stained glass, paper cut, cross-stitch patterns, string art, one-line portraits and more
- **Games:** chess puzzles, bingo, hangman, tic-tac-toe, trivia and word games, played in the chat

## The art

![Eight styles: painting, stained glass, paper cut, cross-stitch, one line, string art, emoji and objects](zed-art.jpg)

*Made by Zed. Original portraits: NASA.*

## Chess in the chat

<img src="chess.gif" width="360" alt="A chess puzzle on Zed's board: the queen gives herself up on g8, then the knight gives checkmate on f7">

Zed sends a puzzle as a picture and you answer with your move, like `Qg8+`. If it's right, you get a short clip of the pieces moving, then it's your turn again.

In a group, a puzzle becomes a timed round. Everyone sends their moves, Zed checks which ones are legal, scores the first correct answers and posts the winners.

*Puzzles come from [Lichess](https://lichess.org). Rules by [chess.js](https://github.com/jhlywa/chess.js). Pieces by Colin M.L. Burnett.*

## How it's built

```mermaid
flowchart LR
  W[WhatsApp message] --> A[Assistant<br>Node.js]
  V[Voice command] --> A
  A --> T[Bills, reminders,<br>text and memory]
  A <--> L[Chess puzzles<br>from Lichess]
  A -- one job at a time, as JSON --> E[Art engine<br>Python]
  E -- finished picture --> A
```

| Part | Technology |
|---|---|
| Assistant and commands | Node.js, Baileys |
| Chess | chess.js, Lichess API, FFmpeg |
| Art engine | Python, OpenCV, ONNX Runtime |
| Where it runs | Termux, a Linux environment on Android |
| Tests | Node's built-in test runner |

The art engine runs as a separate Python process. The assistant sends it one job at a time as JSON, with a time limit, so a stuck job can't freeze everything else.

## One bug I'm glad I found

Replies became slow and arrived twice. Two copies of the assistant were running on the same account and kept disconnecting each other. A lock file now makes sure only one copy can run.

## About the code

The code is private because it runs on my own accounts. I'm happy to walk through it in an interview.

Built with AI-assisted development (Claude Code). Zed is a personal project and isn't affiliated with WhatsApp.
