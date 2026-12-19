# TuneStream

Search for a song, play a matching audio result and explore similar tracks. TuneStream combines a React player, a Flask API and a locally trained nearest-neighbor recommendation model.

## How discovery works

| Action | Implementation |
| --- | --- |
| Search | `POST /api/search` accepts the form field `search_box` and looks up Spotify metadata. |
| Play | `GET /api/stream` uses `artist` and `song` to find matching audio through YouTube Music and yt-dlp. |
| Explore similar tracks | `GET /api/recommend/<trackId>` uses the [recommender](recommendations/recommender.py) and track metadata. |

A recording found by title and artist may differ from the original version. Playback depends on provider availability and permissions.

## Run locally

Use Python 3.11 in a virtual environment, Node.js with npm and Spotify developer credentials. Start at the repository root.

### 1. Configure the backend

Copy [example.env](example.env) to `.env`. Set `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET` locally. Keep these values out of the browser and version control.

```sh
python -m pip install -r requirements.txt
```

### 2. Prepare the music catalog

The recommender loads a CSV and a trained model at import time. Extract the included archive and run the trainer from its own directory.

```sh
cd recommendations
python -m zipfile -e data/mergedFile.zip data
python knn_model_train.py
cd ..
```

Check for `recommendations/data/mergedFile.csv` and `recommendations/model/recommendation_model.pkl`. Use only a model generated from trusted data.

### 3. Build and serve the player

```sh
cd frontend
npm ci
npm run build
cd ..
python app.py
```

Open [TuneStream](http://127.0.0.1:5000/), search for a track and inspect its recommendations. Flask serves `frontend/build/`, so rebuild after editing the UI.

## Troubleshooting

If startup fails, check the two catalog files first. If search succeeds but audio fails, check the external provider separately. The [pinned clients](requirements.txt) predate some provider changes. Use only audio you have permission to access and keep the debug server local.
