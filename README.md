# AgentsVille Trip Planner

> Notebook-based AI trip planner that generates, evaluates, and revises a multi-day itinerary for a fictional city using OpenAI models, Pydantic schemas, mocked travel data, and a ReAct-style agent loop.

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](#)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1%20Mini-green.svg)](#)
[![Format](https://img.shields.io/badge/Format-Jupyter%20Notebook-orange.svg)](#)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)](#)

## Overview

AgentsVille Trip Planner is a Jupyter Notebook project that simulates how an AI travel assistant can plan and refine a short trip using structured inputs, tool calls, and evaluation feedback. The notebook starts from traveler preferences and constraints, pulls mocked weather and activity data for the fictional city of AgentsVille, and prompts an LLM to produce a structured itinerary that conforms to Pydantic models.

The project then evaluates the itinerary against concrete criteria such as date alignment, cost accuracy, interest coverage, event fidelity, and weather suitability. A second ReAct-style revision agent uses tools to repair issues and incorporate traveler feedback, producing a validated final itinerary and an optional narrative trip summary.

## Problem Statement

Travel planning is not just a text-generation task. A useful itinerary must respect dates, budget, traveler interests, weather conditions, and available activities while staying structurally valid and easy to evaluate. This project treats trip planning as an agentic workflow rather than a single prompt, using validation and iterative revision to improve reliability.

## Key Features

### Core Capabilities

- **Structured trip inputs and outputs**: Uses Pydantic models such as `VacationInfo`, `Traveler`, and `TravelPlan` to validate both the request and the generated itinerary.
- **Mocked travel context retrieval**: Pulls weather forecasts and dated activity options for AgentsVille from helper functions in `project_lib.py`.
- **Prompt-engineered itinerary generation**: Guides the first agent to produce a day-by-day JSON travel plan using the supplied weather and activity context.
- **Evaluation-driven quality checks**: Verifies date alignment, total cost accuracy, budget compliance, interest coverage, event fidelity, and weather compatibility.
- **ReAct-style itinerary revision**: Uses tool calls and iterative observations to repair issues and satisfy updated traveler feedback.

### Additional Functionality

- **Tool-assisted reasoning loop**: Includes `calculator_tool`, `get_activities_by_date_tool`, `run_evals_tool`, and `final_answer_tool`.
- **Trip narration step**: Produces a narrative summary of the final itinerary and attempts to generate audio via the OpenAI audio API.

## Results

The notebook captures both the first-pass itinerary and the revised validated itinerary.

| Outcome | Verified Result |
|--------|-------|
| Trip window | June 10-12, 2025 |
| Initial itinerary status | Generated successfully, but failed one weather-compatibility evaluation |
| Initial failure | `AgentsVille Nature & Green Thumb Adventure` conflicted with thunderstorm weather |
| Traveler feedback | "I want to have at least two activities per day." |
| Revised itinerary status | Passed all evaluation functions |
| Final daily coverage | 2 activities scheduled on each day |
| Final total cost | 103 |

Main takeaway:
- The revision loop improved the initial plan by removing the weather-conflicting activity and satisfying the multi-activity-per-day feedback while keeping the itinerary within budget and structurally valid.

## Example Final Itinerary

The validated final itinerary in the notebook includes:

- **2025-06-10**: FutureTech Breakfast Meet-Up; Serve & Savor: Tennis and Taste Luncheon
- **2025-06-11**: Morning Groove Dance Party; AgentsVille Art & Music Fusion Fest
- **2025-06-12**: Soundtrack Picnic: Lunchtime Movies & Melodies; Tech & Film Fusion Night

## Tech Stack

**Languages & Tools**

- Python
- Jupyter Notebook
- Git and GitHub

**Libraries / APIs**

- `openai`
- `pydantic`
- `pandas`
- `numexpr`
- `json_repair`
- `IPython.display`

## Project Structure

```text
AgentsVilleTripPlanner/
├── README.md
├── .env.example
├── .gitignore
├── project_lib.py
└── project_starter.ipynb
```

## File Guide

| File / Folder | Purpose |
|---------------|---------|
| `project_starter.ipynb` | Main notebook containing setup, prompt design, evaluation logic, tool definitions, ReAct revision flow, and final narration |
| `project_lib.py` | Helper library with mocked weather and activity data, chat wrappers, printing helpers, and trip narration support |
| `.env.example` | Example environment variable template for `OPENAI_API_KEY` |
| `.gitignore` | Ignore rules for local-only files such as `.env`, virtual environments, and notebook checkpoints |

## Data Source

This project does not depend on an external dataset download.

- Weather forecasts are mocked in `project_lib.py`
- Activity listings are mocked in `project_lib.py`
- Supported city: `AgentsVille`
- Supported mocked date window: `2025-06-10` through `2025-06-15`

## Methodology

### Agentic Workflow

1. Validate traveler input with `VacationInfo`
2. Retrieve mocked weather and activity data for the requested trip dates
3. Prompt the itinerary agent to generate a structured `TravelPlan`
4. Run evaluation checks on the generated plan
5. Accept traveler feedback and revise the plan with a ReAct-style agent
6. Re-run evaluations until the final plan passes
7. Generate a narrative trip summary

## Architecture / Pipeline

```text
VacationInfo
  -> Mocked weather + activity retrieval
  -> Itinerary Agent
  -> Evaluation suite
  -> Traveler feedback
  -> ReAct Revision Agent + tools
  -> Final validation
  -> Narrative trip summary
```

## Setup

### Prerequisites

- Python 3.x
- Jupyter Notebook or JupyterLab
- An OpenAI-compatible API key

### Install Dependencies

This repository currently does not include a `requirements.txt`, so install the notebook dependencies directly:

```bash
pip3 install openai pydantic pandas numexpr json-repair jupyter ipython
```

### Environment Variables

Create a local env file from the template:

```bash
cp .env.example .env
```

Edit `.env` and set your API key:

```bash
OPENAI_API_KEY="your-api-key-here"
```

Important:

- `project_starter.ipynb` reads the key with `os.getenv("OPENAI_API_KEY")`
- the notebook does **not** automatically load `.env`
- before launching Jupyter on macOS/Linux, export the value into your shell session:

```bash
set -a
source .env
set +a
```

- the client setup cell currently uses `base_url="https://openai.vocareum.com/v1"`
- if you are using the standard OpenAI API instead of Vocareum, update or comment out that `base_url` line before running the notebook

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/gour6380/AgentsVilleTripPlanner.git
cd AgentsVilleTripPlanner
```

### 2. Configure environment variables

```bash
cp .env.example .env
# edit .env, then export it into your shell session
set -a
source .env
set +a
```

### 3. Install dependencies

```bash
pip3 install openai pydantic pandas numexpr json-repair jupyter ipython
```

### 4. Launch the notebook

```bash
jupyter notebook project_starter.ipynb
```

### 5. Run the notebook cells in order

The notebook flow covers:

- OpenAI client setup
- `VacationInfo` validation
- mocked weather and activity retrieval
- initial itinerary generation
- evaluation checks
- ReAct-based revision
- final validation
- trip narration

## Expected Outputs

After running the notebook successfully, you should expect:

- a validated `VacationInfo` object
- tabular weather and activity previews for the trip dates
- an initial `TravelPlan` generated by the first itinerary agent
- evaluation results showing whether the initial plan passes all checks
- a revised `TravelPlan` that satisfies the traveler feedback and passes validation
- a narrative summary rendered in the notebook

Depending on API availability, the narration helper may also attempt to write an audio file to:

```text
/tmp/my_trip_narration.mp3
```

## Limitations

- The project uses fictional, mocked travel data rather than live APIs
- The mocked city support is limited to AgentsVille and a fixed date range
- Execution is notebook-driven, so reproducibility depends on running cells in order
- There is no dependency lockfile or packaged command-line workflow yet
- `.env.example` is provided, but the notebook does not auto-load `.env`

## Future Improvements

- Add a `requirements.txt` or `pyproject.toml`
- Move notebook logic into reusable Python modules
- Add automated tests for prompts, tool parsing, and evaluation behavior
- Replace mocked travel data with real travel and weather APIs
- Add a small web interface for interactive trip planning
