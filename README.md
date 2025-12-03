# DevLog: Developer's Daily Journal

A specialized journal for developers to log what they learned, bugs they fixed, and ideas they had each day.

## Features

- **Daily Entries**: Quick entry form with fields for "Learned", "Built", "Struggled With"
- **Code Snippets**: Syntax-highlighted code blocks in entries
- **Search**: Full-text search across all entries
- **Stats**: Track how many days you've coded, most productive days, etc.
- **GitHub Integration**: Optionally pull in your commits for the day

## Tech Stack

- **Frontend**: Next.js, TailwindCSS
- **Editor**: Monaco Editor or CodeMirror for code snippets
- **Database**: SQLite
- **API**: GitHub API for commit data

## Setup

```bash
npm install
npm install @monaco-editor/react better-sqlite3
npm run dev
```

## Development

```bash
npm run dev
```
