# Snake AI — Reinforcement Learning Agent 

An AI agent that learns to play Snake from scratch using Q-learning — no human demonstrations, no labeled data, just trial and error.

##  Problem Statement
Can an AI learn a winning strategy purely through reward and punishment, with no one telling it what "good play" looks like?

##  What Makes This Different From My Other ML Project
My Student Performance Predictor used **supervised learning** — I gave the model correct answers and it learned to match them. This project uses **reinforcement learning** instead: the AI starts knowing nothing, takes actions, and only learns from whether those actions led to a reward (+10 for eating food) or a penalty (-10 for crashing). This is the same family of technique used in AlphaGo and in how ChatGPT was fine-tuned using human feedback (RLHF).

##  Tools Used
- Python
- Pygame (game environment)
- NumPy (Q-table operations)
- Matplotlib (visualizing learning progress)

##  How It Works
1. Built the Snake game from scratch — movement, food, growth, collision detection
2. Established a random-movement baseline (average score: 0.13 over 15 games) to measure real improvement against
3. Implemented Q-learning: the AI maintains a "Q-table" — a running score for each possible move in each situation
4. Used an epsilon-greedy strategy: starts at 100% random exploration, gradually shifts to using learned knowledge (down to 1% randomness by the end)
5. Trained for 1500 games, tracking the score of every single game

##  Results
- **Best score achieved: 32** (vs. random baseline of ~1)
- **50-game moving average grew from ~0 to ~6-8** over the course of training
- **Total food eaten across all training: 4,600+**

![Learning Progress](learning_progress.png)

The graph shows individual game scores (light green) and a 50-game moving average (dark green). The clear upward trend in the moving average is the proof that the AI is genuinely learning a strategy — not just getting lucky.

##  Key Insight
What surprised me most was how *slow* the early learning looked — for the first 200-300 games, the AI barely outperformed random play. I almost thought something was broken. But once the Q-table had enough experience, improvement accelerated fast — by game 1000+ it was consistently scoring 10-20+. It taught me that reinforcement learning doesn't improve smoothly; it has a "slow exploration phase" before the real gains show up, and you have to trust the process long enough to see it.

##  What I Learned
This project taught me the difference between supervised and reinforcement learning at a practical level, not just a theoretical one. I also learned a very real lesson in debugging: my code was actually learning correctly the whole time, but a logging bug (printing the score *after* resetting it) made it look completely broken. It taught me to verify with cumulative counters, not just per-game snapshots, when something looks wrong.

##  Future Improvements
- Upgrade from a Q-table to a Deep Q-Network (DQN) using PyTorch, allowing the AI to handle much more complex game states
- Add the snake's own body position to the state representation (currently it only considers direction to food)
- Record a side-by-side video comparing early gameplay (game 1) to late gameplay (game 1400+)

---
*Built by Kedar Kulkarni — Class 12 student exploring AI/ML*
