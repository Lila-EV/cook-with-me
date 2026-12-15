# Cook With Me

**Delicious meals made with what you already have at home.** Pick your ingredients, get matching recipes, then cook step by step with **Cooking Cat** 🐱, a built-in AI assistant that helps when things don't go to plan.

Built with Ruby on Rails, Hotwire and [RubyLLM](https://rubyllm.com).

---

## Features

- **Ingredient picker:** search for what's in your kitchen, or say it aloud, and choose a meal type.
- **Smart suggestions:** recipes ranked by how well they use your ingredients, three at a time.
- **Step-by-step cooking:** one instruction on screen at a time, with previous and next.
- **Cooking Cat:** ask questions while choosing or while cooking. Replies appear as they are written.
- **Recipes that adapt to you:** missing an ingredient, or burnt the chicken? Cooking Cat can rewrite the affected steps and ingredient list, for you only. The original recipe never changes.
- **Voice:** dictate messages, and have replies read aloud.
- **Favorites:** save recipes, including your adapted version, with a personal note.
- **Recent recipes:** return to what you've cooked, with your changes kept.
- **Accounts:** sign up and log in to keep it all.

## Tech stack

| Area | Tools |
|---|---|
| Language and framework | Ruby 3.3.5, Rails 8.1 |
| Database | PostgreSQL |
| Front end | ERB, Turbo, Stimulus, import maps, Bootstrap 5, Font Awesome, Simple Form |
| AI chat | RubyLLM with OpenAI `gpt-4.1-mini` |
| Speech to text | OpenAI `whisper-1` |
| Read aloud | The browser's speech synthesis |
| Recipe data | [TheMealDB](https://www.themealdb.com) plus hand-written everyday recipes |
| Authentication | Devise |
| Markdown | Kramdown (GFM) |
| Jobs, cache, cable | Solid Queue, Solid Cache, Solid Cable |

## How it works

```mermaid
flowchart LR
    A[Add ingredients] --> B[See recipes based on ingredients]
    B --> C[Preview a recipe]
    C --> D[Cook step by step]
    D --> E[Finish]
    E --> F[Recent recipes and favourites]
    B -.-> G((Cooking Cat))
    C -.-> G
    D -.-> G
```

### Recipe matching

`app/services/recipe_matcher.rb` scores each recipe against your ingredients:

- **Important ingredients count for more.** Protein is worth 5, starch 3, produce and dairy 2, and aromatics and seasonings 1.
- **Close substitutes count too.** An ingredient from the same family scores 75% of an exact match.
- **Missing ingredients cost points.** Each costs half its weight. Pantry basics such as salt, water and oil cost nothing.
- **Meals come first.** For breakfast, lunch, dinner or any meal, filling dishes rank above desserts and sides.

## Data model

```mermaid
erDiagram
    users {
        INTEGER id PK
        VARCHAR email
        VARCHAR password
    }

    recipes {
        INTEGER id PK
        INTEGER name
        INTEGER image_url
        BOOLEAN cooked "Could have"
        INTEGER external_id
        VARCHAR source_category
        VARCHAR dish_role
        VARCHAR meal_types
        BOOLEAN recommendation_eligible
        BOOLEAN review_needed
    }

    ingredients {
        INTEGER id PK
        INTEGER name
        INTEGER image_url
        INTEGER ingredient_family_id FK
        INTEGER equivalence_key
        VARCHAR relationship_type
        BOOLEAN review_needed
        BOOLEAN is_pantry_staple
    }

    ingredient_families {
        INTEGER id PK
        VARCHAR name
    }

    measurements {
        INTEGER id PK
        INTEGER recipe_id FK
        INTEGER ingredient_id FK
        TEXT measure_unit
        DECIMAL measure_value
    }

    cook_sessions {
        INTEGER id PK
        INTEGER user_id FK
        INTEGER recipe_id FK
    }

    messages {
        INTEGER id
        INTEGER role
        INTEGER cook_session_id FK
        TEXT content
        INTEGER instruction_id FK
        TEXT proposed_change
        DATE accepted_at
    }

    favorites {
        INTEGER id PK
        INTEGER recipe_id FK
        INTEGER user_id FK
    }

    instructions {
        INTEGER id PK
        INTEGER instruction_number
        TEXT instruction_content
        INTEGER recipe_id FK
    }

    users ||--o{ cook_sessions : "has"
    users ||--o{ favorites : "has"
    recipes ||--o{ cook_sessions : "cooked in"
    recipes ||--o{ favorites : "favorited in"
    recipes ||--o{ measurements : "has"
    recipes ||--o{ instructions : "has"
    ingredients ||--o{ measurements : "used in"
    ingredient_families ||--o{ ingredients : "groups"
    cook_sessions ||--o{ messages : "has"
    instructions ||--o{ messages : "referenced by"
```

Cooking Cat's changes are stored on the user's own records (cooking session, chat, favorite or recent recipe), not on the shared recipe.

### A message to Cooking Cat

```mermaid
sequenceDiagram
    actor Cook
    participant App as Rails
    participant Job as AssistantReplyJob
    participant LLM as OpenAI
    Cook->>App: Send a message
    App->>Job: Queue the reply
    Job->>LLM: Instructions, recipe context, recent history
    opt The recipe needs to change
        LLM->>Job: InstructionUpdateTool
        Job->>Job: Save the changes for this cook
    end
    LLM-->>Job: Reply, in pieces
    Job-->>Cook: Stream it into the chat with Turbo
```

A conversation started on the suggestions page carries into the cooking session.


## Project structure

```
app/
├── controllers/   recipes, cooking sessions, favorites, chat
├── models/        recipes, ingredients, sessions, messages
├── services/      recipe matching, imports and checks
├── jobs/          streaming Cooking Cat's replies
├── tools/         the AI tool that adapts recipes
├── javascript/    Stimulus controllers (search, chat, voice)
└── views/         ERB templates and Turbo Streams
db/data/           recipe and ingredient data
docs/              design notes and plans
```

## Roadmap ideas

- Scale ingredient amounts to the number of servings.
- Add model, matching and controller tests.
- Move to a newer speech-to-text model.
- Add password reset by email.

## 🌍 [Visit the app here!](https://cook-with.me/)

## Contributors

[@ceronediana](https://github.com/ceronediana) • [@Lila-EV](https://github.com/Lila-EV) • [@jessames](https://github.com/jessames) 

---

Started from the [Le Wagon Rails templates](https://github.com/lewagon/rails-templates).

