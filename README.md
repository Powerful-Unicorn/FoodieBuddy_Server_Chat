# FoodieBuddy — AI Chat Server

FastAPI-based multimodal conversational backend for personalized Korean food discovery, combining GPT-4o, public food ingredient retrieval, and collaborative filtering.

## Overview

FoodieBuddy helps international visitors and residents explore Korean cuisine while accounting for their dietary restrictions. This repository contains the Python chat server of a three-member 2024 capstone project at Ewha Womans University.

The server integrates user dietary profiles, conversational context, public ingredient data, and menu ratings to provide personalized food explanations and recommendations.

## Key Features

- **Multimodal menu analysis:** Accepts menu-board images and uses GPT-4o to identify dishes for an interactive English-language conversation.
- **Side-dish recognition:** Identifies photographed dishes and retrieves ingredient information before generating dietary explanations.
- **Personalized recommendations:** Combines dietary profiles, user preferences, and rating-based collaborative filtering with LLM-generated recommendations.
- **API-based retrieval-augmented generation (RAG):** Retrieves ingredient records from a public Korean food API and injects the retrieved information into the LLM context.
- **Food image generation:** Integrates Stability AI's Stable Image Ultra API in the recommendation flow and sends generated PNG images to the client.
- **Multi-turn conversations:** Maintains in-memory message history for each chat session using LangChain.
- **Menu persistence:** Creates or retrieves user-specific menu records in the shared MySQL database for subsequent rating and bookmark operations.

## System Architecture

```mermaid
flowchart LR
    Client[Client] <-->|WebSocket: text and images| Chat[FastAPI chat server]
    Chat --> Flow[Conversation flows]
    Flow <--> LLM[GPT-4o via LangChain]
    Flow --> Retrieval[Ingredient lookup]
    Retrieval <--> RDA[Public Korean food API]
    Flow --> Image[Stability AI]
    Flow <--> DB[(MySQL / Amazon RDS)]
    Chat --> CF[Collaborative filtering]
    CF <--> DB
    CF --> Flow
    Spring[Spring Boot server] <--> DB
```

The chat server and Spring Boot backend access the application's shared database. The chat server handles AI orchestration, while the Spring Boot backend handles application-level REST APIs.

## Ingredient Retrieval Pipeline

The retrieval mechanism uses a structured public API rather than a vector database or embedding index.

```mermaid
flowchart TD
    A[Dish identified or selected] --> B[LLM normalizes dish name into Korean]
    B --> C[Query public Korean food API]
    C --> D[Parse XML ingredient records]
    D --> E[Extract English ingredient names]
    E --> F[Append ingredient information to chat context]
    F --> G[Generate personalized explanation]
```

The external data source is the Rural Development Administration (RDA) Korean food ingredient API, accessed through Korea's Public Data Portal.

- API operation: `getKoreanFoodFdFoodList`
- Search parameter: `food_Name`
- Response format: XML
- Ingredient field: `fd_Eng_Nm`

If the API returns no information, the retrieval function supplies a fallback message. Retrieved ingredients describe general recipes, not verified ingredients of a specific restaurant's dish.

## Recommendation Approach

The collaborative-filtering module is designed to:

1. Select candidate users based on dietary-profile conditions.
2. Construct a user-menu rating matrix using pandas.
3. Compute cosine similarity with scikit-learn.
4. Select up to three similar users and rank previously unrated dishes by mean rating.
5. Retain candidate dishes with ratings of at least 4 out of 5 and pass them to the LLM as recommendation context.

The implementation is a prototype; candidate selection and sparse-rating handling require further validation.

## API Interfaces

### WebSocket endpoints

| Endpoint | Purpose |
|---|---|
| `/recommendation/{user_id}` | Personalized conversational dish recommendations |
| `/askdish/{user_id}` | Image-based side-dish analysis and follow-up questions |
| `/askmenu/{user_id}` | Menu-board image analysis and interactive dish selection |

The server exchanges text messages and binary image payloads over WebSockets. Sending `x` ends an active conversation.

### Development HTTP endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/hello` | Development connectivity check |
| GET | `/user` | Development user query |
| GET | `/user/diet/{user_id}` | Retrieve dietary-profile text |
| POST | `/user` | Development test-user insertion |

Development endpoints are not intended for public production exposure.

## Technology Stack

| Component | Technologies |
|---|---|
| Language | Python (Docker base: 3.9) |
| Web framework | FastAPI, Uvicorn, WebSockets |
| LLM orchestration | LangChain, OpenAI GPT-4o |
| External retrieval | RDA Korean food API, Requests, XML parsing |
| Image generation | Stability AI Stable Image Ultra |
| Recommendation | pandas, scikit-learn, cosine similarity |
| Database | MySQL, Amazon RDS, PyMySQL |
| Containerization | Docker |
| CI/CD configuration | GitHub Actions, GitHub Container Registry (GHCR) |

## Repository Structure

```text
app/
├── main.py                    # FastAPI endpoints and middleware
├── collaborative_filtering.py # Rating-based recommendation logic
├── database/
│   └── database.py            # MySQL access and menu persistence
└── service_flow/
    ├── askdish.py             # Side-dish image analysis
    ├── askmenu.py             # Menu-board image analysis
    └── recommendation.py      # Personalized recommendations
Dockerfile
requirements.txt
.github/workflows/cicd.yml
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Powerful-Unicorn/FoodieBuddy_Server_Chat.git
cd FoodieBuddy_Server_Chat
```

### 2. Install dependencies

Use Python 3.9 (as configured in the Dockerfile) in an isolated environment.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the repository root. The application expects an existing MySQL database with the FoodieBuddy schema.

```dotenv
OPENAI_API_KEY=your_openai_key
INGREDIENTS_API_KEY=your_public_food_api_key
STABILITY_API_KEY=your_stability_key

RDS_HOST=your_database_host
RDS_USER=your_database_user
RDS_PASSWORD=your_database_password
RDS_DATABASE=foodiebuddy
```

Before running all features, update the ingredient lookup functions to consistently use `INGREDIENTS_API_KEY` and ensure the image generation functions read `STABILITY_API_KEY` from the environment. The current prototype contains inconsistent credential handling and requires these fixes. Do not commit credentials or `.env` files.

### 4. Run the server

```bash
uvicorn app.main:app --reload
```

The server listens on `http://127.0.0.1:8000` by default.

## Deployment Configuration

The repository includes a Dockerfile and a GitHub Actions workflow triggered by pushes to the `deploy` branch.

```mermaid
flowchart TD
    A[Push to deploy branch] --> B[GitHub Actions]
    B --> C[Docker Buildx]
    C --> D[AMD64 and ARM64 images]
    D --> E[GitHub Container Registry]
    E --> F[Self-hosted runner]
    F --> G[ARM64 Docker container on port 8000]
```

This describes the configured pipeline, not a verified live deployment. Runtime secret injection and deployment error handling require additional work.

## Project Status and Limitations

This repository is an academic prototype. Production use would require authenticated WebSocket sessions, authorization checks, secure secret management, parameterized database queries, robust error handling, and systematic testing of retrieval and recommendation quality.

Generated dietary guidance is informational and does not guarantee allergen safety. Users should confirm actual ingredients and cross-contact risks with restaurant staff.

## Developer

Minseo Son — Team Leader & Backend Developer

## Related Repositories

- [Project Overview](https://github.com/Powerful-Unicorn)
- [Spring Boot Backend](https://github.com/Powerful-Unicorn/FoodieBuddy_Server)
- [AI Module](https://github.com/Powerful-Unicorn/FoodieBuddy_AI)
- [Frontend Client](https://github.com/Powerful-Unicorn/FoodieBuddy_Client)
