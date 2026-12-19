# movie_recommendations flow

The CrewAI Flow behind `server.py`. The Flask route `POST /api/recommendations` reads the `query` form field and an optional `image` upload, then calls `kickoff(image_b64, query)` from `src/movie_recommendations/main.py`.

## Installation

Ensure you have Python >=3.10 <=3.13 installed on your system. This project uses [UV](https://docs.astral.sh/uv/) for dependency management and package handling, offering a seamless setup and execution experience.

First, if you haven't already, install uv:

```bash
pip install uv
```

Next, navigate to your project directory and install the dependencies:

(Optional) Lock the dependencies and install them by using the CLI command:
```bash
crewai install
```

### Customizing

**Add your `OPENAI_API_KEY` into the `.env` file**

## Running the Project

To kickstart your crew of AI agents and begin task execution, run this from the root folder of your project:

```bash
crewai run
```

This command initializes the movie_recommendations Crew, assembling the agents and assigning them tasks as defined in your configuration.

This example, unmodified, will run the create a `report.md` file with the output of a research on LLMs in the root folder.

## What the flow does

`MovieRecommendationsFlow` has one step, `retrieve_movie_recommendations`, that searches the local Weaviate `MovieMM` collection:

- **Image uploaded:** CLIP `near_image` search against the movie posters (`backend/weaviate_image_search.py`). The image wins if both are sent.
- **Text only:** BM25 keyword search (`backend/weaviate_search.py`).

It returns the top 5 movies with title, year, rating, overview and the poster as a data URL. `kickoff()`'s first argument is named `image_path`, but `server.py` passes the base64-encoded image, not a path.

## Files

- `src/movie_recommendations/main.py`: `MovieRecommendationsState`, `MovieRecommendationsFlow` and `kickoff(image_path, query)`.
- `pyproject.toml`: `crewai>=1.15,<2`, `weaviate-client>=4.10,<5`, `python-dotenv`.
- `src/movie_recommendations/crews/poem_crew/` and `src/movie_recommendations/tools/custom_tool.py`: unused CrewAI template scaffolding. Nothing imports them.
