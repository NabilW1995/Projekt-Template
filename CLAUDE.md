# Project

- **Name**: [PROJECT_NAME]
- **Description**: [Short description of what this app does]
- **Stack**: [e.g. Next.js 15, React 19, TypeScript, Tailwind CSS v4, Supabase]

# Structure

- `src/app/` — App Router pages and layouts
- `src/components/` — Reusable UI components
- `src/lib/` — Utilities, helpers, API clients
- `src/hooks/` — Custom React hooks

# Rules

- Always use TypeScript (strict mode)
- Use functional components with hooks
- Use Tailwind CSS for styling — no CSS modules, no inline styles
- Use `cn()` helper from `src/lib/utils.ts` for conditional classes
- Use named exports, not default exports
- Use `async/await`, never `.then()` chains
- Respond in German when communicating with the user

# Code Style

- File names: kebab-case (e.g. `user-profile.tsx`)
- Component names: PascalCase (e.g. `UserProfile`)
- Variables/functions: camelCase
- Types/Interfaces: PascalCase with prefix (e.g. `type UserData`, `interface ApiResponse`)

# Git

- Commit messages in English
- Use conventional commits (feat:, fix:, refactor:, docs:, chore:)

# Important

- Never commit `.env` files
- Always check for existing patterns in the codebase before creating new ones
- Keep components small and focused — split if over 150 lines
