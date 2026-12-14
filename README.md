# Real-Time Freshness Indicator

Photograph a fruit or vegetable and get a freshness score plus a shelf-life estimate.

This repository is a fork of the team project `Kishore-R45/Real-Time-Freshness-Indicator`. The work is the subject of published patent application **IN202641004962 A1**, "Real-Time Freshness Indicator" (inventors Naga Adarsh S, Mukesh V, Kishore R).

## What it does

- MobileNetV2 classifier trained on 3,000+ fruit and vegetable images. Reported 92% F2 on the evaluation set (author-reported).
- A decay model turns the predicted class and its shelf life into a score that falls with age and raises a spoilage alert.

## Layout

| Path | Contents |
|---|---|
| `code/` | training and evaluation: `train.py`, `generate_labels.py`, `predict.py`, `decay.py`, `utils.py` |
| `backend/` | Flask serving app: `app.py`, `decay.py`, `tips.py`, `utils.py`, plus `model.h5` |
| `frontend/` | Vite + React + Tailwind upload page |
| `deploy_app/` | Streamlit deployment with its own Dockerfile |
| `deploy_web_app/` | Docker deployment of the backend plus frontend |
| `labels.csv` | class labels used for training |
| `model.h5` | trained MobileNetV2 weights |

## Running it

Backend: install `backend/requirements.txt`, then run `app.py`.

## Limits

- The 92% F2 figure is a single reported evaluation on one held-out set, not a cross-dataset benchmark.
- Freshness here is a visual heuristic. It is not a food safety measurement and must not be used for safety decisions.