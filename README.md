# 🍳 Cook With Me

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
    A[Pick ingredients] --> B[See suggested recipes]
    B --> C[Preview a recipe]
    C --> D[Cook step by step]
    D --> E[Finish]
    E --> F[Recent recipes and favorites]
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

## Data model

```mermaid
erDiagram
    USER ||--o{ COOK_SESSION : cooks
    USER ||--o{ FAVORITE : saves
    USER ||--o{ COOKED_RECIPE : "has cooked"
    USER ||--o{ SUGGESTION_CHAT : starts
    RECIPE ||--o{ INSTRUCTION : "has steps"
    RECIPE ||--o{ MEASUREMENT : needs
    INGREDIENT ||--o{ MEASUREMENT : "used in"
    INGREDIENT_FAMILY ||--o{ INGREDIENT : groups
    RECIPE ||--o{ COOK_SESSION : "cooked in"
    RECIPE ||--o{ FAVORITE : "saved as"
    RECIPE ||--o{ COOKED_RECIPE : "recorded as"
    SUGGESTION_CHAT ||--o{ MESSAGE : contains
    SUGGESTION_CHAT ||--o{ COOK_SESSION : "leads to"
    COOK_SESSION ||--o{ MESSAGE : contains
```

Cooking Cat's changes are stored on the user's own records (cooking session, chat, favorite or recent recipe), not on the shared recipe.

## Main routes

| Path | Purpose |
|---|---|
| `/` | Landing page, or the ingredient picker once logged in |
| `/recipes/results` | Suggested recipes |
| `/recipes/:id` | Recipe preview |
| `/cook_sessions/:cook_session_id/instructions/:id` | A cooking step |
| `/recipes/:id/finished` | Finished screen |
| `/recipes` | Recent recipes |
| `/favorites` | Favorites |
| `/transcriptions` (POST) | Turn a voice recording into text |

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

## Contributors

- [@ceronediana](https://github.com/ceronediana)
- [@jessames](https://github.com/jessames)
- [@Lila-EV](https://github.com/Lila-EV)

---

Started from the [Le Wagon Rails templates](https://github.com/lewagon/rails-templates).

---

## 🌍 [Visit the app here!](https://cook-with.me/)
