### Sanity Studio Setup

This app uses Sanity.io to manage content for categories, restaurants, and dishes.

#### 1) Install the CLI and dependencies
```bash
npm i -g @sanity/cli
cd sanity
npm install
```

#### 2) Configure your project
- Log in: `sanity login`
- Create or link a project: `sanity init` (choose the existing folder)
- Note your `projectId` and `dataset` (usually `production`)

Update the mobile app `sanity.js` with your values:
```startLine:endLine:/workspace/sanity.js
// see file for actual content; replace projectId and dataset with yours
```

#### 3) Start Sanity Studio
```bash
sanity start
```
Studio will run at `http://localhost:3333`.

#### 4) Deploy (optional)
```bash
sanity deploy
```

### Schemas
Schemas are located in `sanity/schemas`:
- `categorie.ts`: food categories
- `dish.ts`: individual dishes
- `restaurant.ts`: restaurants with references to categories and dishes
- `blockContent.ts`: rich text blocks
- `index.ts`: schema aggregator

### Seeding Content
Create a few categories, dishes, and restaurants via the Studio UI.

### Querying from the App
The app uses a configured client in `sanity.js` and GROQ queries inside components to fetch categories, featured rows, restaurants, and dishes. Ensure CORS is enabled for `localhost` in your Sanity project settings if developing locally.

