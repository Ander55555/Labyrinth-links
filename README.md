# StudyLink Market

*Trade knowledge, ace your exams.*

A web app where students post links to study material and trade access with each other. Other people's links stay locked until you trade one of your own for them.

## Features

- **Accounts**: sign up and log in with email and password
- **Marketplace**: browse and search links that other students have posted
- **Create**: post your own study link
- **Library**: your own links, plus the ones you've unlocked
- **Trades**: offer one of your links for someone else's, then accept or decline incoming offers

## How it's built

- One React component file (`Index.html` contains JSX, not plain HTML) with [lucide-react](https://lucide.dev) icons
- [Supabase](https://supabase.com) for sign-in and the database, which has two tables: `study_links` and `link_trades`

## Run it

Because the file is a React component, it has to go inside a React project. With [Vite](https://vitejs.dev):

```bash
npm create vite@latest studylink -- --template react
cd studylink
npm install @supabase/supabase-js lucide-react
```

Copy `Index.html` into `src/App.jsx`, put your Supabase project's URL and anon key into the configuration at the top of the file, then start it with `npm run dev`.
