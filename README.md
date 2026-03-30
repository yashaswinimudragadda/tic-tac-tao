# Unbeatable Tic-Tac-Toe AI (JSP & Minimax)

A sophisticated, web-based implementation of the classic Tic-Tac-Toe game featuring an **unbeatable Artificial Intelligence** opponent. Built using JavaServer Pages (JSP), this project demonstrates the integration of recursive algorithms within a stateless web environment.

---

## 🚀 Project Overview
This project goes beyond a simple game by implementing the **Minimax Algorithm**, a decision-rule used in game theory. The AI evaluates every possible future move to ensure it either wins or forces a draw, making it mathematically impossible to defeat.

### Key Features
* **Unbeatable AI:** Powered by a recursive Minimax algorithm with depth-based scoring.
* **State Persistence:** Uses `HttpSession` to maintain game state across page refreshes.
* **Undo System:** A move-history stack allows players to backtrack their turns.
* **Series Tracking:** "Best of 3" logic with automated scorekeeping and a series winner declaration.
* **Modern UI:** Responsive CSS Grid layout with "Golden Pulse" animations for winning rows.

---

## 📁 Folder Structure
The project follows the standard Java Web Application directory structure:

```text
TicTacToeProject/
├── WebContent/                 # Root for web resources
│   ├── index.jsp               # Main Game UI & Controller Logic
│   ├── WEB-INF/
│   │   └── web.xml             # Deployment Descriptor
│   └── css/                    # (Optional) External stylesheets
├── src/                        # Java source files (if using Servlets)
├── Libraries/                  # Apache Tomcat / JRE System Library
└── README.md                   # Project Documentation
