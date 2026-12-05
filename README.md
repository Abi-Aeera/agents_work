# Connect Four – Player vs AI (Minimax + Alpha-Beta Pruning)

Week 4 homework: *Adversarial Search Optimization in Decision Making*.
Built on top of the provided `game2.ipynb` (6×7 board, Red = Maximizer, Yellow = Minimizer).

* **Module A** – `minimax(...)` with alpha-beta pruning (`alpha`/`beta` updates + `break` when `alpha >= beta`).
  A `prune` flag turns pruning off, giving standard minimax for comparison.
* **Module B** – `_score_window` / `heuristic` reward centre control, penalise opponent 3-in-a-rows (blocking) and
  recognise forced-win traps (two playable threats, stacked threats, row parity).
* **Player vs AI** – click a column to play against the depth-limited alpha-beta agent.
* **Q1 / Q2** – efficiency-gap and depth experiments with tables, charts and written analysis inside the notebook.

## Files

| File | Purpose |
|---|---|
| `connect4_alphabeta.ipynb` | The whole assignment (outputs saved; runs top to bottom) |
| `requirements.txt` | Python dependencies |
| `README.md` | This file |

## Installation

Requires Python 3.9+.

```bash
# 1. clone the repository
git clone <your-repo-url>
cd <your-repo-folder>

# 2. (recommended) create a virtual environment
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate

# 3. install the dependencies
pip install -r requirements.txt

# 4. start Jupyter and open the notebook
jupyter notebook connect4_alphabeta.ipynb
```

Then choose **Kernel → Restart & Run All**. Total run time is roughly 1–3 minutes
(the no-pruning runs in Q1 and the depth-6 games in Q2 are the slow parts).

### Conda alternative

```bash
conda create -n connect4 python=3.11 numpy pandas matplotlib ipympl ipywidgets notebook -c conda-forge
conda activate connect4
jupyter notebook connect4_alphabeta.ipynb
```

### GitHub Codespaces / VS Code

Run `pip install -r requirements.txt`, open the notebook and select the Python kernel.
The click-to-play boards need the `ipympl` widget backend (`%matplotlib widget`, already in the first cell);
if the boards do not respond in your editor, use classic Jupyter Notebook / JupyterLab instead.

## How to play (Step 6 in the notebook)

1. Run the **Player vs AI** cell and click inside a column to drop your red disc – you move first.
2. The AI (yellow) answers immediately; the title shows its column, **nodes visited** and **time**.
3. Settings in that cell: `AI_DEPTH` (default 5), `USE_PRUNING` (default `True`), `HUMAN` (`1` = Red/first, `-1` = Yellow).
   After changing them, re-run the *RESET / NEW GAME* cell below the board.
