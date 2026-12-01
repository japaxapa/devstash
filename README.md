# DevStash

DevStash is an early-stage developer knowledge hub prototype built with Next.js. The planned product is a place to organize code snippets, prompts, commands, notes, files, images, and useful links into searchable collections.

> **Project status:** UI prototype. The current implementation focuses on the dashboard layout and sidebar. Core item and collection workflows, persistence, authentication, and search are not implemented yet.

## Current Implementation

- Next.js App Router application using TypeScript and React.
- Dashboard layout with a top bar and responsive content area.
- Collapsible desktop sidebar and mobile navigation drawer.
- Sidebar sections for item types, favorite collections, and recent collections.
- Mock data and TypeScript interfaces for users, items, item types, and collections.
- Reusable UI primitives built with Base UI, shadcn/ui, and Tailwind CSS.
- Light and dark theme tokens, with the dashboard styled for a dark-first experience.

### Not implemented yet

- Creating, editing, viewing, deleting, or searching items and collections.
- Database integration or persistent storage; the current sidebar uses local mock data.
- Authentication and user accounts.
- Functional search, new collection, and new item actions (the top-bar controls are disabled).
- The planned dashboard overview with statistics, pinned items, and recent items.
- File uploads and AI-powered features.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Framework | Next.js 16, React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| UI | Base UI, shadcn/ui, Lucide React |
| Code quality | ESLint |

## Getting Started

### Requirements

- Node.js (compatible with the installed Next.js version)
- npm

### Installation

```bash
npm install
```

### Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |

## Project Structure

```text
devstash/
├── context/             # Project overview, feature specs, and development notes
└── src/
    ├── app/             # App Router pages, layouts, and global styles
    ├── components/      # Dashboard components and reusable UI primitives
    └── lib/             # Mock data and shared utilities
```

## Project Direction

The longer-term plan is to build a single place for developers to save and organize reusable knowledge. The project notes describe planned capabilities such as item and collection management, full-text search, authentication, file storage, and optional AI tools. These are product goals, not features available in the current codebase.

See the `context/` directory for the project overview and dashboard phase specifications.

---

**Status:** Work in progress.
