---
name: getcookbook-recipe-api
description: >
  Guides modifications to the getCookbook-backend Express API in index.js — recipe CRUD,
  ingredient search, user-specific recipe retrieval, and editor data fetch. Use when adding,
  modifying, or debugging recipe endpoints, the dual-collection data model, or MongoDB query
  patterns. Triggers: "add a delete recipe endpoint", "modify recipe search in getCookbook-backend",
  "fix regex injection in recipe search", "add a new field to recipes",
  "change how user recipes are fetched". Does not apply to generic Express middleware setup,
  MongoDB connection string configuration, Vercel deployment, or package dependency management.
metadata:
  source-commit: "b82446510b1c645a1a2ec48dc82402f57ff108de"
---

# getCookbook Recipe API

## Activation

Single skill: `USING getcookbook-recipe-api SKILL — <current action>`

Composed (if a development companion is later accepted):
`USING <development-name> getcookbook-recipe-api SKILLS — <current action>`

No development companion is currently accepted for this repository.

## Scope

This skill covers the recipe domain API in `index.js`:

- Recipe creation (`POST /make_a_recipe`) with dual-collection writes
- Recipe retrieval (`GET /get_all_recipes`, `GET /get_recipes_per_user`)
- Ingredient search (`POST /search_ingredients`)
- Editor data retrieval (`GET /get_editor_data`) with dual-collection merge
- MongoDB connection middleware (`connectMiddleware`)

### Exclusions

- Generic Express.js middleware or routing patterns
- MongoDB connection string or cluster configuration
- Vercel deployment configuration (`vercel.json`)
- Package dependency management (`package.json`, `package-lock.json`)

## Inputs

- The route handler or endpoint to modify, add, or debug
- The recipe data model change or query pattern adjustment needed

## Ordered workflow

1. **Identify the affected collections.** Recipes span two MongoDB collections in the
   `get-cookbook-cluster` database:
   - `recipes` — recipe metadata (all fields from `req.body` except `recipe`)
   - `recipe_data` — Editor.js block data (stored as `editorjs_data`, keyed by same `_id`)
   See `index.js:connect_to_db` for database and collection names, and
   `index.js:POST /make_a_recipe` for the dual-collection split.

2. **Check the dual-collection invariant.** When creating or deleting a recipe, both
   collections must be written to or deleted from. The create handler at
   `index.js:POST /make_a_recipe` inserts metadata into `recipes` and editor data into
   `recipe_data` as separate operations. Any new endpoint that creates or removes recipes
   must respect this split to avoid orphaned data.

3. **Check user-recipe association.** The `_id` field in the `recipes` collection encodes
   the user identity. `GET /get_recipes_per_user` filters by applying `new RegExp(user)` to
   `_id`. Any endpoint that filters by user must use this `_id` regex pattern, and any
   change to the `_id` format will break user-specific retrieval.

4. **Check regex usage.** Both `/get_recipes_per_user` and `/search_ingredients` construct
   `new RegExp()` directly from user input without escaping special characters. When
   modifying these endpoints, preserve or improve this behavior intentionally — do not
   introduce new unescaped regex from user input without noting the injection risk.

5. **Check the connection middleware.** `connectMiddleware` creates a new MongoDB client
   connection on every request via `connect_to_db()`, attaching `req.db` and
   `req.collection` to the request. New endpoints must use this middleware to access the
   database. Do not introduce connection pooling or persistent connections without
   understanding this per-request pattern.

6. **Check the editor data merge.** `GET /get_editor_data` fetches from both
   `recipe_data` (editor blocks) and `recipes` (metadata), deletes `_id` from the metadata
   result, and spreads both into a single response object. Any modification to recipe
   retrieval must account for this merge pattern.

7. **Verify the serverless export.** `module.exports = app` at the end of `index.js` is
   required for Vercel's serverless runtime. `app.listen(6000)` is for local development
   only. Do not remove the export when modifying the server setup.

## Validation

- Confirm any new or modified recipe endpoint writes to or reads from the correct
  collection(s) — `recipes` for metadata, `recipe_data` for editor blocks
- Confirm user-specific endpoints use the `_id` regex filtering pattern
- Confirm `module.exports = app` remains at the end of `index.js`
- Confirm no new unescaped `new RegExp()` from user input is introduced unintentionally

## Failure handling

- If `connect_to_db` fails, `connectMiddleware` does not catch the error — the request will
  hang or throw an unhandled rejection. New middleware additions should consider error
  handling.
- If a recipe exists in `recipes` but not `recipe_data` (or vice versa), the dual-collection
  invariant is violated. Report this as a data integrity issue.
- If `MONGODB_URI` is not set, the server logs `undefined` and fails on first database
  operation.

## Source index

- `index.js:connect_to_db` — MongoDB connection setup, database name `get-cookbook-cluster`,
  primary collection `recipes`
- `index.js:connectMiddleware` — per-request connection middleware, attaches `req.db` and
  `req.collection`
- `index.js:POST /make_a_recipe` — recipe creation with dual-collection insert (`recipes` +
  `recipe_data`)
- `index.js:GET /get_all_recipes` — all recipes retrieval from `recipes` collection
- `index.js:GET /get_recipes_per_user` — user-specific retrieval via `new RegExp(user)` on
  `_id`
- `index.js:POST /search_ingredients` — ingredient search via `new RegExp(search_term)` on
  `name` field in `ingredients` collection
- `index.js:GET /get_editor_data` — editor data and metadata merge from `recipe_data` and
  `recipes` collections
- `index.js:app.listen` — local development server on port 6000
- `index.js:module.exports` — Vercel serverless function export
- `package.json:dependencies` — MongoDB driver `mongodb` ^6.2.0, Express ^4.18.2,
  body-parser ^1.20.2
- `vercel.json:builds` — `@vercel/node` builder for `index.js`
- `vercel.json:routes` — catch-all route `/(.*)` dest `index.js`

## Freshness triggers

This skill becomes stale when:

- Route handlers in `index.js` are added, removed, or restructured
- MongoDB collection names or the database name `get-cookbook-cluster` change
- The dual-collection data model is unified or split further
- The `_id` format or user-association pattern changes
- The `connectMiddleware` per-request connection pattern is replaced with pooling
- The Vercel deployment configuration in `vercel.json` changes the entry point
