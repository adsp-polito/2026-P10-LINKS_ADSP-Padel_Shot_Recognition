# Padelyst: Padel Shot Recognition

Applied Data Science Project, Politecnico di Torino, 2026/27.

## The project

Given a video of a padel match, Padelyst finds **when** a shot is played and **which**
shot it is: forehand, backhand, smash, serve, dropshot, or other. It also says which player
played it. Besides the video, the only input is the ball position in each frame. Player
detection, pose estimation, shot detection and shot classification are built within the
project.

No baseline exists for this task: our results will be the first reference.

## Data

[PadelTracker100](https://doi.org/10.5281/zenodo.17020011) (CC BY 4.0): two excerpts from
the 2022 World Padel Tour finals, with ball positions, player positions, player poses and
shot labels.

## Repository

| Path | Content |
|---|---|
| `LINKS_ADSP-Padel_Shot_Recognition.pdf` | Project proposal by LINKS Foundation |
| `Checkpoints/C1/` | Checkpoint 1 deck (design phase), PDF and PowerPoint |
| `Checkpoints/C2/` | Checkpoint 2 deck (data cleaning, model, baselines), PDF and PowerPoint |

## Team

- Alessandro de Stasi
- Gianbattista Busonera
- Gabriele Tebano

Mentor: Giacomo Blanco, LINKS Foundation.
