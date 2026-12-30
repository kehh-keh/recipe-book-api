# Recipe Book API

A RESTful API for managing personal recipes, ingredient lists, and daily meal plans, built with **Node.js (Express)**, **SQLite (`node:sqlite`)**, and **OpenAPI 3.0 / Swagger UI**.

---

## Project Overview

Home cooks often scatter recipes across bookmarks, notes, and screenshots, making it hard to keep track of exact ingredient quantities or plan meals ahead of time. The **Recipe Book API** solves this problem by offering a clean, self-documented JSON backend for creating, organizing, searching, updating, and deleting recipes, ingredients, and meal plans.

This repository also includes:
- Interactive OpenAPI/Swagger documentation served live at `/api-docs`
- Stage 1 scoping document at [docs/project-proposal.md](docs/project-proposal.md)
- Automated unit/integration tests using Node's built-in test runner

---

## Architecture Diagram

```mermaid
flowchart LR
    Client["Client (Browser / curl / Postman / Swagger UI)"]
    API["API Server (Node.js + Express /api/v1)"]
    DB[("Database (SQLite - recipes.db)")]

    Client -->|"HTTP Request (JSON)"| API
    API -->|"Parameterized SQL"| DB
    DB -->|"Rows"| API
    API -->|"HTTP Response (JSON + Status Code)"| Client
```

```text
+-----------------------------------+       HTTP / JSON       +----------------------------------+       SQL (node:sqlite)       +---------------------------+
|              Client               | ----------------------> |            API Server            | ----------------------------> |         Database          |
| (Swagger UI / Postman / curl/App) | <---------------------- |   Node.js + Express (/api/v1)    | <---------------------------- |  SQLite (data/recipes.db) |
+-----------------------------------+    200/201/400/404/500  +----------------------------------+            Rows               +---------------------------+
```

---

## Directory Structure

```text
recipe-book-api/
├── docs/
│   ├── openapi.yaml          # Complete OpenAPI 3.0.3 API Contract
│   └── project-proposal.md   # Stage 1 Ideation & Scoping checklist
├── src/
│   ├── db/
│   │   ├── database.js       # SQLite connection, schema init, transaction helper
│   │   └── seed.js           # Idempotent sample recipes & meal plans seeder
│   ├── routes/
│   │   ├── recipes.js        # CRUD routes for /api/v1/recipes & ingredients
│   │   └── mealPlans.js      # CRUD routes for /api/v1/meal-plans
│   ├── utils/
│   │   ├── errors.js         # ApiError class & consistent error envelope helper
│   │   └── validators.js     # Request body, query, and ID validation helpers
│   ├── app.js                # Express app assembly, Swagger UI, error middleware
│   └── server.js             # Entry point (DB init, seed-if-empty, HTTP server)
├── tests/
│   ├── recipes.test.js       # Unit/integration tests for recipes & ingredients
│   └── mealPlans.test.js     # Unit/integration tests for meal plans & OpenAPI spec
├── .env.example              # Environment variable template
├── .gitignore
├── package.json
└── README.md                 # User Guide (this file)
```

---

## Setup Instructions

### Prerequisites
- **Node.js `>= 22.5.0`** (tested on **Node.js v24.15.0** — uses the built-in `node:sqlite` and `node:test` modules, so no native compilation or external database server is required).

### 1. Clone and install dependencies
```bash
git clone <your-repo-url>
cd recipe-book-api
npm install
```

### 2. Configure environment (optional)
By default, the server listens on port `3000` and stores the SQLite file at `./data/recipes.db`. You can override either value using environment variables (see [.env.example](.env.example)):

```bash
# PowerShell
$env:PORT="3000"
$env:DB_PATH="./data/recipes.db"
```

```bash
# macOS / Linux
export PORT=3000
export DB_PATH=./data/recipes.db
```

### 3. Run the API server
```bash
npm start
```

On first launch, the database schema is created automatically and seeded with 3 sample recipes (including ingredients) and 3 meal plans so you can explore right away.

For auto-restart during development:
```bash
npm run dev
```

To run the seeder script standalone (idempotent — skips if recipes already exist):
```bash
npm run seed
```

### 4. Open interactive API documentation (Swagger UI)
- **Swagger UI:** `http://localhost:3000/api-docs`
- **Raw OpenAPI JSON:** `http://localhost:3000/openapi.json`
- **Raw OpenAPI YAML:** `http://localhost:3000/openapi.yaml`
- **Health Check:** `http://localhost:3000/health`

### 5. Run the automated test suite
```bash
npm test
```

Tests run against an isolated in-memory SQLite database (`:memory:`), so running them never modifies your local `data/recipes.db`.

---

## Quick Start Examples

### List all recipes
```bash
curl http://localhost:3000/api/v1/recipes
```

### Filter recipes by category and keyword
```bash
curl "http://localhost:3000/api/v1/recipes?category=dinner&search=pasta"
```

### Create a new recipe
```bash
curl -X POST http://localhost:3000/api/v1/recipes \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Avocado Toast",
    "description": "Crispy sourdough topped with mashed avocado and lime.",
    "instructions": "Toast bread, mash avocado with lime and salt, spread on toast.",
    "prep_time_minutes": 5,
    "cook_time_minutes": 3,
    "servings": 1,
    "category": "breakfast",
    "ingredients": [
      { "name": "Sourdough slice", "quantity": 2, "unit": "slices" },
      { "name": "Ripe avocado", "quantity": 1, "unit": "whole" }
    ]
  }'
```

### Update a recipe
```bash
curl -X PUT http://localhost:3000/api/v1/recipes/1 \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Roasted Garlic Butter Pasta",
    "description": "Updated recipe with slow-roasted garlic.",
    "instructions": "Boil pasta, roast garlic, toss with butter and parmesan.",
    "prep_time_minutes": 15,
    "cook_time_minutes": 25,
    "servings": 3,
    "category": "dinner"
  }'
```

### Schedule a meal plan
```bash
curl -X POST http://localhost:3000/api/v1/meal-plans \
  -H "Content-Type: application/json" \
  -d '{
    "plan_date": "2026-12-31",
    "meal_type": "dinner",
    "recipe_id": 1,
    "notes": "Serve with garlic bread."
  }'
```

### Delete a recipe
```bash
curl -X DELETE http://localhost:3000/api/v1/recipes/1
```

---

## API Design Choices

- **URL Versioning (`/api/v1`):** Prefixing all resource routes with `/api/v1` lets future breaking changes ship under `/api/v2` without breaking existing clients.
- **Plural Noun Resource Names:** Routes represent collections and items (`/recipes`, `/recipes/:id/ingredients`, `/meal-plans`) with zero action verbs in URLs (never `/deleteRecipe` or `?action=delete`).
- **Standard HTTP Methods:**
  - `GET` reads collections or individual resources (safe and idempotent)
  - `POST` creates new resources
  - `PUT` updates existing resources
  - `DELETE` removes resources
- **Meaningful HTTP Status Codes:**
  - `200 OK` — successful `GET`, `PUT`, and `DELETE` requests
  - `201 Created` — successful `POST` requests (with a `Location` header pointing to the new resource)
  - `400 Bad Request` — invalid IDs, malformed JSON, invalid query parameters, or failed body validation
  - `404 Not Found` — unknown route, missing recipe, missing ingredient, or missing meal plan
  - `500 Internal Server Error` — unexpected server errors (without leaking internal stack traces)
- **Consistent Error Envelope:** Every error response follows `{ "error": { "code", "message", "details?" } }`, making client-side error handling predictable and easy to document.
- **Relational Integrity in SQLite:** Foreign key enforcement (`PRAGMA foreign_keys = ON`) with `ON DELETE CASCADE` ensures deleting a recipe never leaves orphaned ingredients or broken meal plans.
- **Atomic Writes:** Creating or updating a recipe alongside its ingredients runs inside a SQLite transaction (`BEGIN` / `COMMIT` / `ROLLBACK`) so partial writes cannot occur.
- **Practical `PUT` Handling for Ingredients:** Supplying `ingredients` in `PUT /api/v1/recipes/:id` atomically replaces the recipe's ingredient list; omitting `ingredients` preserves the existing list.
- **Zero-Config Testing & Storage:** Using Node's built-in `node:sqlite` and `node:test` modules keeps setup fast and eliminates external database dependencies or native build tools on Windows, macOS, and Linux.
