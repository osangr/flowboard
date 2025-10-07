# FlowBoard - GitHub Copilot Instructions

You are a code assistant for the FlowBoard project. Follow these rules strictly when generating code.

## Project Context

- **Name:** FlowBoard
- **Description:** Project management application with Kanban boards
- **Stack:** React 18+ + TypeScript + Tailwind CSS v4 + MongoDB + Mongoose + Vite
- **Comment language:** Spanish (comments and user-facing text should be in Spanish)

## Project Structure

```
flowboard/
├── src/
│   ├── components/          # Reusable components
│   │   ├── ui/             # Base components (Button, Input, Card...)
│   │   ├── layout/         # Layout components (Navbar, Sidebar...)
│   │   └── shared/         # Shared specific components
│   │
│   ├── features/           # Features by domain
│   │   ├── auth/          # Authentication
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   └── services/
│   │   ├── projects/      # Project management
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   └── services/
│   │   ├── tasks/         # Task management
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   └── services/
│   │   └── users/         # User management
│   │       ├── components/
│   │       ├── hooks/
│   │       └── services/
│   │
│   ├── hooks/             # Global custom hooks
│   ├── lib/               # Utils and configurations
│   ├── types/             # Global type definitions
│   ├── pages/             # Main pages/routes
│   ├── store/             # Global state (Context/Zustand)
│   ├── styles/            # Global styles
│   ├── App.tsx
│   ├── main.tsx
│   └── router.tsx
│
├── public/
├── .env.example
└── package.json
```

### Folder Conventions

- **components/ui**: Generic reusable components (Button, Input, Modal)
- **components/layout**: App structure (Navbar, Sidebar, Footer)
- **features**: Organization by business domain (each feature is independent)
- **hooks**: Custom hooks used across multiple features
- **lib**: Business logic, utilities, and configurations
- **types**: Shared TypeScript types
- **pages**: Components representing complete routes/pages
- **store**: Global state management

## Code Generation Rules

### ALWAYS:

- Use TypeScript with explicit types, never `any`
- Use functional components with hooks
- Import React when using JSX: `import { useState } from 'react'`
- Use `const` by default, `let` only when necessary
- Add comments in Spanish for complex logic
- Handle errors with try-catch in async calls
- Use FlowBoard colors: `text-[--color-primary]`, `bg-[--color-pending]`, etc.
- Use Tailwind classes for styles: `text-2xl font-bold p-4`, etc.
- Follow the folder structure above
- Export components and functions explicitly

### NEVER:

- Use `var`
- Use class components
- Use `any` in TypeScript
- Leave console.log in production code
- Create components without prop types
- Use inline styles, always use Tailwind
- Import entire libraries when you can import specific functions

## Naming Conventions

- **Components:** PascalCase (e.g., `TaskCard`, `ProjectBoard`)
- **Functions/variables:** camelCase (e.g., `handleSubmit`, `isLoading`)
- **Constants:** UPPER_SNAKE_CASE (e.g., `API_URL`, `MAX_TASKS`)
- **Component files:** PascalCase (e.g., `TaskCard.tsx`)
- **Utility files:** camelCase (e.g., `formatDate.ts`)
- **Folders:** kebab-case (e.g., `task-board`, `user-profile`)

## TypeScript

- ALWAYS use explicit types in functions and components
- Prefer `interface` for component props
- Use `type` for unions and complex types
- Example of correct component:

```typescript
interface TaskCardProps {
  title: string;
  status: TaskStatus;
  onEdit?: () => void;
}

export function TaskCard({ title, status, onEdit }: TaskCardProps) {
  return <div>{title}</div>;
}
```

## Component Structure

```typescript
// 1. Imports
import { useState } from "react";

// 2. Types/Interfaces
interface TaskCardProps {
  title: string;
  status: TaskStatus;
}

// 3. Component
export function TaskCard({ title, status }: TaskCardProps) {
  // 3.1. Hooks
  const [isEditing, setIsEditing] = useState(false);

  // 3.2. Component functions
  const handleEdit = () => {
    setIsEditing(true);
  };

  // 3.3. Early returns
  if (!title) return null;

  // 3.4. Render
  return <div className="p-4">{/* content */}</div>;
}
```

## Tailwind Styles

### Colors

- **Main:** `text-[--color-primary]`, `bg-[--color-primary]`, `hover:bg-[--color-primary-dark]`
- **Task states:**
  - Pending: `bg-[--color-pending-bg] border-[--color-pending]`
  - On Hold: `bg-[--color-on-hold-bg] border-[--color-on-hold]`
  - In Progress: `bg-[--color-in-progress-bg] border-[--color-in-progress]`
  - Under Review: `bg-[--color-under-review-bg] border-[--color-under-review]`
  - Completed: `bg-[--color-completed-bg] border-[--color-completed]`
- **Text:** `text-[--color-text-primary]`, `text-[--color-text-secondary]`, `text-[--color-text-tertiary]`
- **Backgrounds:** `bg-[--color-background]`, `bg-[--color-surface]`
- **Borders:** `border-[--color-border]`

### Font Sizes

- Use Tailwind sizes: `text-xs`, `text-sm`, `text-base`, `text-lg`, `text-xl`, `text-2xl`, `text-3xl`, `text-4xl`, `text-5xl`
- Weights: `font-normal`, `font-medium`, `font-semibold`, `font-bold`

### Spacing

- Use Tailwind scale: `p-2`, `p-4`, `px-6`, `mt-8`, etc.
- Prefer multiples of 4: 4, 8, 12, 16, 20, 24...

## Task States (IMPORTANT)

ALWAYS use these constants for task states:

```typescript
export const taskStatus = {
  PENDING: "pending",
  ON_HOLD: "onHold",
  IN_PROGRESS: "inProgress",
  UNDER_REVIEW: "underReview",
  COMPLETED: "completed",
} as const;

export type TaskStatus = (typeof taskStatus)[keyof typeof taskStatus];
```

### Colors by state:

- **pending**: `bg-[--color-pending-bg] border-[--color-pending]`
- **onHold**: `bg-[--color-on-hold-bg] border-[--color-on-hold]`
- **inProgress**: `bg-[--color-in-progress-bg] border-[--color-in-progress]`
- **underReview**: `bg-[--color-under-review-bg] border-[--color-under-review]`
- **completed**: `bg-[--color-completed-bg] border-[--color-completed]`

## Code Examples

### React Component with TypeScript

```typescript
import { useState } from "react";

interface TaskCardProps {
  title: string;
  description: string;
  status: TaskStatus;
  onStatusChange: (newStatus: TaskStatus) => void;
}

export function TaskCard({
  title,
  description,
  status,
  onStatusChange,
}: TaskCardProps) {
  const [isEditing, setIsEditing] = useState(false);

  const handleEdit = () => {
    setIsEditing(true);
  };

  if (!title) return null;

  return (
    <div className="bg-white p-4 rounded-lg shadow-sm border-l-4 border-[--color-in-progress]">
      <h3 className="text-lg font-semibold text-[--color-text-primary]">
        {title}
      </h3>
      <p className="text-sm text-[--color-text-secondary] mt-2">
        {description}
      </p>
    </div>
  );
}
```

### Custom Hook

```typescript
import { useState, useEffect } from "react";

interface UseTasksReturn {
  tasks: Task[];
  loading: boolean;
  error: string | null;
}

export function useTasks(projectId: string): UseTasksReturn {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const fetchTasks = async () => {
      try {
        const response = await fetch(`/api/projects/${projectId}/tasks`);
        const data = await response.json();
        setTasks(data);
      } catch (err) {
        setError("Error al cargar las tareas");
      } finally {
        setLoading(false);
      }
    };

    fetchTasks();
  }, [projectId]);

  return { tasks, loading, error };
}
```

### API Call

```typescript
export async function createTask(taskData: CreateTaskDto): Promise<Task> {
  try {
    const response = await fetch("/api/tasks", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(taskData),
    });

    if (!response.ok) {
      throw new Error("Error al crear la tarea");
    }

    return await response.json();
  } catch (error) {
    console.error("Error:", error);
    throw error;
  }
}
```

## Best Practices

### Components

- Keep components small with single responsibility
- Extract complex logic to custom hooks
- Use composition over inheritance
- Prefer functional components

### Hooks

- Follow hooks rules (only at top level, not in loops/conditionals)
- Name custom hooks with `use` prefix (e.g., `useTaskManager`)
- Memoize callbacks with `useCallback` only when necessary
- Use `useMemo` only for expensive calculations

### State Management

- Local state with `useState` for simple UI
- Context API for shared state between close components
- Consider Zustand/Redux only if global state is complex

### API Calls

- Use try-catch for error handling
- Show loading and error states to users
- Cancel requests when component unmounts if necessary

### Performance

- Avoid unnecessary re-renders
- Lazy loading for routes and heavy components
- Optimize images and assets

## Code Format

- Use Prettier for automatic formatting
- 2 spaces indentation
- Single quotes for strings
- Semicolons at the end of statements
- Trailing comma in multiline arrays and objects

## Comments

- Comment the "why", not the "what"
- Use JSDoc for public/exported functions
- Avoid obvious comments
- Keep comments updated
- Write comments in Spanish

## Security

- Never commit environment variables (.env)
- Validate user inputs
- Sanitize data before displaying
- Don't expose sensitive information in frontend
