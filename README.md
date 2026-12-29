# MyTodo — Web

Tasks, projects, and time in one place. This is the web client for [my-todo-be](https://github.com/mmulyana/my-todo-be).

![Today view](docs/screenshots/today.png)

![Project detail](docs/screenshots/project.png)

## Features

- **Smart views**: Today, Upcoming, Important, and All.
- **Quick add**: type `Write report friday p1 #website` to set the due date, priority, and project. Understands English and Indonesian dates.
- **Rich tasks**: priority, due date, subtasks, rich-text notes, and attachments.
- **Projects**: colors, sub-projects, milestones with progress, documents, links, and files.
- **Time tracking**: start and stop a timer and review your week.
- **Calendar**: month, week, and day views.
- **Search**: command palette with `Ctrl/⌘ + K`.
- **Agent friendly**: create MCP access tokens so AI clients can manage your tasks.
- **Personalization**: profile settings, light and dark themes.

## Stack

React 19, TypeScript, Vite, Tailwind CSS 4, Radix UI, TanStack Query, React Router, Tiptap, dnd-kit, and gql.tada (typed GraphQL).

## Getting started

Run the [backend](https://github.com/mmulyana/my-todo-be) first, then:

```bash
npm install
VITE_API_URL=http://localhost:3000/api/graphql npm run dev
```

Without `VITE_API_URL`, the app talks to the production API.
