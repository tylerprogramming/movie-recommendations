# movie_recommendations flow

The CrewAI Flow behind `server.py`. The Flask route `POST /api/recommendations` reads the `query` form field and an optional `image` upload, then calls `kickoff(image_b64, query)` from `src/movie_recommendations/main.py`.

## Installation

Use Python 3.10 to 3.13 (`pyproject.toml`: `>=3.10,<3.14`). The flow's dependencies are in the root `requirements.txt`, so there is no separate `crewai install` step. From the repo root:

```bash
pip install -r requirements.txt
```

### API keys

None. The flow makes no LLM call: text search is BM25, and image search uses the `multi2vec-clip` container from the root `docker-weaviate/`, which runs CLIP locally. `.env.example` and the `X-OpenAI-Api-Key` header in the Weaviate scripts are placeholders.

## Running the Project

Run the Flask server from the repo root (port 5111):

```bash
python server.py
```

`crewai run` does not work in this folder. `pyproject.toml` has no `[tool.crewai]` section, so crewai-cli treats it as a crew and runs a `run_crew` script that does not exist. `kickoff()` also needs both arguments and imports `backend.*`, which only resolves from the repo root.

See the root [README](../../README.md) for the full setup (Weaviate, data load, frontend).

## What the flow does

`MovieRecommendationsFlow` has one step, `retrieve_movie_recommendations`, that searches the local Weaviate `MovieMM` collection:

- **Image uploaded:** CLIP `near_image` search against the movie posters (`backend/weaviate_image_search.py`). The image wins if both are sent.
- **Text only:** BM25 keyword search (`backend/weaviate_search.py`).

It returns the top 5 movies with title, year, rating, overview and the poster as a data URL. `kickoff()`'s first argument is named `image_path`, but `server.py` passes the base64-encoded image, not a path.

## Files

- `src/movie_recommendations/main.py`: `MovieRecommendationsState`, `MovieRecommendationsFlow` and `kickoff(image_path, query)`.
- `pyproject.toml`: `crewai>=1.15,<2`, `weaviate-client>=4.10,<5`, `python-dotenv`.
- `src/movie_recommendations/crews/poem_crew/` and `src/movie_recommendations/tools/custom_tool.py`: unused CrewAI template scaffolding. Nothing imports them.
