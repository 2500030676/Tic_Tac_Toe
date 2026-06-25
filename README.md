# Sakura AI Tic Tac Toe

Flask project for Human vs AI Tic Tac Toe with traceable AI reasoning.

## Run

```bash
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000`.

## Required Modules Covered

- CO1: `TicTacToeProblem` represents state space, actions, transitions, goals, costs, and constraints.
- CO2: BFS, DFS, IDS, UCS, Greedy, A*, and IDA* are implemented in `ai_engine.py`.
- CO3: CSP-style move selection ranks legal values using attack/block constraints.
- CO4: adversarial search uses minimax with alpha-beta pruning. `winmax` is included as an alias.
- CO5: uncertainty-style bounded decision quality is represented through heuristic utility estimates when full search is too expensive.
- CO6: `/move` returns an explainable report with selected move, expanded nodes, depth, score, and reasoning trace.

## Structure

```text
sakura_tictactoe/
  app.py
  ai_engine.py
  requirements.txt
  templates/
    index.html
  static/
```
