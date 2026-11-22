---
layout: project
priority: 5
title: IEEE BigData 2024 Cup — Predicting Chess Puzzle Difficulty
subtitle: Predicting the Human Difficulty of Tactical Chess Puzzles with Engine Features and a Neural Network
type: project
image_format: png
index_description: "Individual entry to the IEEE BigData 2024 Cup: predicting the human Elo difficulty of chess puzzles from Stockfish and Leela Chess Zero features with a PyTorch neural network."
date_display: "November 2024"
team_size: 1
technologies:
  - Python
  - PyTorch
  - Chess Engines (Stockfish, Leela Chess Zero)
  - Feature Engineering
  - Pandas / NumPy
key_achievements:
  - "Engineered features from Stockfish and Leela Chess Zero evaluations"
  - "Trained a PyTorch neural network to predict puzzle Elo difficulty"
---

## Project Overview

I entered the **IEEE BigData 2024 Cup** puzzle-difficulty challenge on my own. The task was to predict the human solving difficulty (Elo rating) of tactical chess puzzles.

Predicting difficulty is hard because chess engines measure *objective* positional advantage rather than *human* cognitive difficulty. A move that is trivial for an engine can be almost invisible to a human, and the other way around.

My final ranking in the competition was modest, but the project was a useful first experience with feature engineering from engine evaluations and with a regression problem whose target is human behaviour.

---

## Approach

- **Engine features:** evaluations of each puzzle position from **Stockfish** and **Leela Chess Zero (Lc0)**.
- **Model:** a **PyTorch** neural network regressor trained on those features to predict the puzzle's Elo rating.
