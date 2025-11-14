# CLAUDE.md - AI Assistant Guide for Next.js Enterprise Boilerplate

This document provides comprehensive guidance for AI assistants working with this Next.js enterprise boilerplate. Last updated: 2025-11-14

## Table of Contents

- [Project Overview](#project-overview)
- [Codebase Structure](#codebase-structure)
- [Tech Stack](#tech-stack)
- [Development Workflows](#development-workflows)
- [Code Patterns & Conventions](#code-patterns--conventions)
- [Component Development](#component-development)
- [Testing Strategy](#testing-strategy)
- [API Development](#api-development)
- [Styling Guidelines](#styling-guidelines)
- [Git & CI/CD](#git--cicd)
- [Common Tasks](#common-tasks)
- [Important Constraints](#important-constraints)

---

## Project Overview

**Project Name:** Next.js Enterprise Boilerplate
**Framework:** Next.js 13.3.0 (Pages Router)
**Package Manager:** Yarn 1.22.19 (enforced via preinstall hook)
**Node Version:** >=18.15.0

This is a production-ready enterprise boilerplate with comprehensive tooling for:
- Type-safe development with strict TypeScript
- Component-driven development with Storybook
- Multi-layer testing (unit, integration, E2E, visual)
- Automated code quality and releases
- Kubernetes-ready health checks
- OpenTelemetry observability

---

## Codebase Structure

```
/home/user/next-enterprise/
├── components/              # Reusable React components
│   ├── Button/
│   │   ├── Button.tsx      # Component implementation
│   │   └── Button.stories.tsx  # Storybook stories
│   └── Tooltip/
│       └── Tooltip.tsx
├── pages/                   # Next.js pages (Pages Router)
│   ├── _app.tsx            # App wrapper
│   ├── _app.test.tsx       # App tests (colocated)
│   ├── index.tsx           # Landing page
│   └── api/                # API routes
│       └── health.ts       # Health check endpoint
├── styles/
│   └── tailwind.css        # Tailwind directives
├── e2e/                    # Playwright E2E tests
├── .storybook/             # Storybook configuration
├── .github/
│   └── workflows/          # CI/CD pipelines
├── env.mjs                 # Type-safe environment variables
├── instrumentation.ts      # OpenTelemetry setup
├── lp-items.tsx            # Landing page content
├── next.config.mjs         # Next.js configuration
├── tsconfig.json           # TypeScript configuration
├── tailwind.config.js      # Tailwind theme
├── jest.config.mjs         # Jest configuration
├── playwright.config.ts    # Playwright configuration
├── .eslintrc.js            # ESLint rules
├── prettier.config.js      # Prettier rules
└── .pre-commit-config.yaml # Git hooks
```

### Key Characteristics

- **Colocation:** Test files are colocated with source files (`.test.tsx`)
- **Component folders:** Each component has its own folder with related files
- **Pages Router:** Uses Next.js Pages Router (not App Router)
- **Absolute imports:** Enabled via `baseUrl: "."` in tsconfig.json

---

## Tech Stack

### Core

| Technology | Version | Purpose |
|------------|---------|---------|
| Next.js | 13.3.0 | React framework with SSR/SSG |
| React | 18.2.0 | UI library |
| TypeScript | 5.1.6 | Type-safe development (strict mode) |

### UI & Styling

| Technology | Purpose |
|------------|---------|
| Tailwind CSS 3.2.7 | Utility-first CSS framework |
| Radix UI | Headless accessible UI components |
| Class Variance Authority (CVA) | Type-safe component variants |
| tailwind-merge | Smart Tailwind class merging |
| PostCSS + Autoprefixer | CSS processing |

### Testing

| Technology | Purpose |
|------------|---------|
| Jest 29.5.0 | Unit/integration testing |
| React Testing Library 14.0.0 | Component testing |
| Playwright 1.32.3 | E2E testing (Chrome, Firefox, Safari) |
| Storybook 7.0.5 | Component development & documentation |
| @storybook/test-runner | Automated visual testing |

### Code Quality

| Technology | Purpose |
|------------|---------|
| ESLint 8.44.0 | Linting |
| Prettier | Code formatting |
| @typescript-eslint | TypeScript-specific linting |
| prettier-plugin-tailwindcss | Tailwind class sorting |

### DevOps & Observability

| Technology | Purpose |
|------------|---------|
| @t3-oss/env-nextjs | Type-safe environment variables |
| Zod 3.21.4 | Schema validation |
| @vercel/otel | OpenTelemetry integration |
| Semantic Release | Automated versioning |
| Patch-package | Dependency patching |

---

## Development Workflows

### Available Scripts

```bash
# Development
yarn dev                    # Start development server (localhost:3000)
yarn build                  # Production build
yarn start                  # Start production server
yarn analyze                # Analyze bundle size

# Code Quality
yarn lint                   # Run ESLint
yarn lint:fix              # Fix ESLint errors
yarn prettier              # Check formatting
yarn prettier:fix          # Fix formatting
yarn format                # Format all files

# Testing
yarn test                  # Run Jest tests
yarn e2e:headless          # Run Playwright tests (headless)
yarn e2e:ui                # Run Playwright tests (UI mode)
yarn test-storybook        # Run Storybook tests

# Storybook
yarn storybook             # Start Storybook (localhost:6006)
yarn build-storybook       # Build Storybook

# Analysis
yarn coupling-graph        # Generate dependency graph (graph.svg)
```

### Pre-commit Hooks

This project enforces **conventional commits** via pre-commit hooks:

```bash
# Install pre-commit (macOS)
brew install pre-commit
pre-commit install -t commit-msg
```

**Commit Format:**
- `feat:` - New feature
- `fix:` - Bug fix
- `chore:` - Maintenance
- `docs:` - Documentation
- `test:` - Tests
- `style:` - Formatting
- `refactor:` - Code refactoring

### Environment Setup

1. Install dependencies: `yarn install --frozen-lockfile`
2. Install pre-commit hooks: `pre-commit install -t commit-msg`
3. Start development: `yarn dev`

---

## Code Patterns & Conventions

### Naming Conventions

| Type | Convention | Example |
|------|-----------|---------|
| Components | PascalCase | `Button`, `Tooltip` |
| Component folders | PascalCase | `Button/`, `Tooltip/` |
| Files | Component.tsx | `Button.tsx`, `Button.stories.tsx` |
| API routes | kebab-case | `health.ts` |
| Variables/functions | camelCase | `getUserData`, `isLoading` |
| Types/Interfaces | PascalCase | `ButtonProps`, `TooltipProps` |

### File Naming

- Component: `Component.tsx`
- Stories: `Component.stories.tsx`
- Tests: `Component.test.tsx`
- API routes: `route-name.ts`

### Import Organization

ESLint enforces import ordering:

```typescript
// 1. External packages
import { useState } from "react"
import { cva } from "class-variance-authority"

// 2. Internal imports (auto-detected directories)
import { Button } from "components/Button/Button"
import { env } from "env"

// 3. Relative imports
import { helper } from "./utils"
```

**Rule Configuration:** `.eslintrc.js:37-66`

### TypeScript Guidelines

**Strict Mode Enabled:**
- All strict TypeScript options are ON
- Use `@total-typescript/ts-reset` for improved type defaults
- Avoid `any` - use `unknown` or proper types
- Unused vars prefixed with `_` are allowed

**Type Safety Examples:**

```typescript
// Component props - extend HTML attributes + variants
export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLAnchorElement>,
          VariantProps<typeof button> {
  underline?: boolean
  href: string
}

// Radix UI integration
export interface TooltipProps
  extends VariantProps<typeof tooltipContent>,
          RadixTooltip.TooltipProps {
  explainer: React.ReactElement | string
  children: React.ReactElement
}
```

---

## Component Development

### Component Architecture

This boilerplate uses **CVA (Class Variance Authority)** for type-safe component variants.

**Standard Pattern:**

```typescript
import { cva, type VariantProps } from "class-variance-authority"
import { twMerge } from "tailwind-merge"

// 1. Define variants with CVA
const button = cva(
  // Base styles
  ["justify-center", "inline-flex", "items-center", "rounded-xl"],
  {
    // Variants
    variants: {
      intent: {
        primary: ["bg-blue-500", "text-white", "hover:bg-blue-600"],
        secondary: ["bg-transparent", "text-blue-500", "hover:bg-blue-50"],
      },
      size: {
        sm: ["text-sm", "py-1.5", "px-4"],
        lg: ["text-lg", "py-2.5", "px-6"],
      },
    },
    // Default variants
    defaultVariants: {
      intent: "primary",
      size: "lg",
    },
  }
)

// 2. Define props interface
export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLAnchorElement>,
          VariantProps<typeof button> {
  underline?: boolean
  href: string
}

// 3. Implement component
export function Button({
  className,
  intent,
  size,
  underline,
  ...props
}: ButtonProps) {
  return (
    <a
      className={twMerge(button({ intent, size, underline, className }))}
      {...props}
    >
      {props.children}
    </a>
  )
}
```

**Reference:** `components/Button/Button.tsx:1-75`

### Radix UI Integration

For accessible components, wrap Radix UI primitives:

```typescript
import * as RadixTooltip from "@radix-ui/react-tooltip"

export function Tooltip({
  children,
  explainer,
  side = "top",
  className,
}: TooltipProps) {
  return (
    <RadixTooltip.Provider>
      <RadixTooltip.Root>
        <RadixTooltip.Trigger asChild>{children}</RadixTooltip.Trigger>
        <RadixTooltip.Portal>
          <RadixTooltip.Content
            side={side}
            className={twMerge(tooltipContent({ className }))}
          >
            {explainer}
            <RadixTooltip.Arrow />
          </RadixTooltip.Content>
        </RadixTooltip.Portal>
      </RadixTooltip.Root>
    </RadixTooltip.Provider>
  )
}
```

**Reference:** `components/Tooltip/Tooltip.tsx`

### Storybook Stories

Create stories for every component:

```typescript
import type { Meta, StoryObj } from "@storybook/react"
import { Button } from "./Button"

const meta: Meta<typeof Button> = {
  title: "Button",
  component: Button,
  args: {
    intent: "primary",
    size: "lg",
    children: "Button",
  },
  argTypes: {
    intent: {
      options: ["primary", "secondary"],
      control: { type: "select" },
    },
    size: {
      options: ["sm", "lg"],
      control: { type: "select" },
    },
  },
}

export default meta
type Story = StoryObj<typeof Button>

export const Default: Story = {
  render: (args) => <Button {...args} />,
}

export const Secondary: Story = {
  args: {
    intent: "secondary",
  },
}
```

**Reference:** `components/Button/Button.stories.tsx`

### Component Checklist

When creating a new component:

- [ ] Create component folder: `components/ComponentName/`
- [ ] Implement component: `ComponentName.tsx`
- [ ] Define type-safe props with CVA variants
- [ ] Use `twMerge` for className merging
- [ ] Create Storybook stories: `ComponentName.stories.tsx`
- [ ] Add unit tests if complex logic: `ComponentName.test.tsx`
- [ ] Export from component folder if needed

---

## Testing Strategy

### Unit & Integration Tests (Jest)

**Configuration:** `jest.config.mjs`

**Pattern:**
- Colocate tests with source files (`.test.tsx`)
- Use React Testing Library for component tests
- Mock Next.js router when needed

**Example:**

```typescript
import { render } from "@testing-library/react"
import MyApp from "./_app"

describe("MyApp", () => {
  it("should render component with props", () => {
    const props = {
      Component: ({ title }) => <div>{title}</div>,
      pageProps: { title: "Test" },
      router: mockRouter,
    }
    const { getByText } = render(<MyApp {...props} />)
    expect(getByText("Test")).toBeInTheDocument()
  })
})
```

**Reference:** `pages/_app.test.tsx`

### E2E Tests (Playwright)

**Configuration:** `playwright.config.ts`

**Features:**
- Tests 3 browsers: Chrome, Firefox, Safari
- Auto-starts dev server
- HTML reports with traces
- Retries on CI

**Example:**

```typescript
import { expect, test } from "@playwright/test"

test("has title", async ({ page }) => {
  await page.goto("./")
  await expect(page).toHaveTitle(/Next.js Enterprise/)
})
```

**Location:** `e2e/*.spec.ts`

### Storybook Testing

**Smoke Testing:** `yarn test-storybook`
- Verifies all stories render without errors
- **Important:** Only works with JSX/TSX stories, not MDX

**Interaction Testing:**

```typescript
export const FilledForm: Story = {
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement)
    const input = canvas.getByLabelText("email")
    await userEvent.type(input, "test@example.com")
    const button = canvas.getByRole("button")
    await userEvent.click(button)
  },
}
```

### Testing Best Practices

- Write tests for complex logic and critical paths
- Use Storybook for visual regression testing
- E2E tests for user flows
- Colocate unit tests with source files
- Use `--passWithNoTests` flag (configured)

---

## API Development

### API Route Pattern

**Location:** `pages/api/`

**Standard Implementation:**

```typescript
import { NextApiRequest, NextApiResponse } from "next"

export default function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  // Handle request
  res.status(200).json({ status: "ok" })
}
```

**Reference:** `pages/api/health.ts`

### Health Check Endpoints

Multiple health check routes are configured for Kubernetes compatibility:

```javascript
// next.config.mjs
rewrites() {
  return [
    { source: "/healthz", destination: "/api/health" },
    { source: "/api/healthz", destination: "/api/health" },
    { source: "/health", destination: "/api/health" },
    { source: "/ping", destination: "/api/health" },
  ]
}
```

**Reference:** `next.config.mjs:11-18`

### API Best Practices

- Always type with `NextApiRequest` and `NextApiResponse`
- Use appropriate HTTP status codes
- Return JSON responses
- Handle errors gracefully
- Validate input with Zod
- Use environment variables via `env.mjs`

---

## Styling Guidelines

### Tailwind CSS

**Configuration:** `tailwind.config.js`

**Key Settings:**
- Dark mode: `class` (toggle via className)
- Custom color palette (primary: blue shades)
- Extended theme with minHeight/minWidth
- Custom font: Inter

**Global Styles:** `styles/tailwind.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### CVA + Tailwind Merge

**Pattern:**

```typescript
import { cva } from "class-variance-authority"
import { twMerge } from "tailwind-merge"

const styles = cva(["base-class"], {
  variants: {
    color: {
      blue: ["text-blue-500"],
      red: ["text-red-500"],
    },
  },
})

// Usage
<div className={twMerge(styles({ color: "blue" }), className)} />
```

**Why twMerge?**
- Intelligently merges Tailwind classes
- Prevents conflicts (e.g., `px-2 px-4` → `px-4`)
- Allows className prop override

### Prettier Integration

**Auto-formatting:**
- Tailwind classes automatically sorted via `prettier-plugin-tailwindcss`
- Run `yarn prettier:fix` to format

**Configuration:** `prettier.config.js`

---

## Git & CI/CD

### Branch Strategy

- Main branch: `main`
- Feature branches: Use descriptive names
- Conventional commits enforced via pre-commit hook

### GitHub Actions Workflows

**1. Check Workflow** (`.github/workflows/check.yml`)
- Runs on: Push to main/master, PRs
- Steps: lint → prettier → test → build-storybook → test-storybook

**2. Playwright Tests** (`.github/workflows/playwright.yml`)
- Runs on: Push to main/master
- Browsers: Chrome, Firefox, Safari
- Uploads HTML reports (30-day retention)

**3. Bundle Analysis** (`.github/workflows/nextjs_bundle_analysis.yml`)
- Analyzes bundle size on PRs
- Posts comparison comments
- Caches `.next/cache`

**4. Code Review** (`.github/workflows/cr.yml`)
- AI-powered code reviews via ChatGPT
- Requires `OPENAI_API_KEY` secret

### Semantic Release

**Configuration:** `.releaserc`

**Automated:**
- Version bumping based on commits
- Changelog generation
- GitHub releases
- Git tagging

**Plugins:**
- Commit analyzer
- Release notes generator
- Git commits
- Changelog
- GitHub releases
- NPM (publish disabled)

### Renovate Bot

**Configuration:** `renovate.json`
- Auto-creates PRs for dependency updates
- Uses base configuration

---

## Common Tasks

### Creating a New Component

```bash
# 1. Create component folder
mkdir components/MyComponent

# 2. Create component file
# components/MyComponent/MyComponent.tsx
# (Use CVA pattern from Component Development section)

# 3. Create stories
# components/MyComponent/MyComponent.stories.tsx

# 4. Test in Storybook
yarn storybook

# 5. Add unit tests if needed
# components/MyComponent/MyComponent.test.tsx
```

### Creating a New Page

```bash
# 1. Create page file
# pages/my-page.tsx

# 2. Implement page component
export default function MyPage() {
  return <div>My Page</div>
}

# 3. Test locally
yarn dev
# Visit http://localhost:3000/my-page
```

### Adding Environment Variables

```typescript
// 1. Edit env.mjs
export const env = createEnv({
  server: {
    DATABASE_URL: z.string().url(),
  },
  client: {
    NEXT_PUBLIC_API_URL: z.string().url(),
  },
  runtimeEnv: {
    DATABASE_URL: process.env.DATABASE_URL,
    NEXT_PUBLIC_API_URL: process.env.NEXT_PUBLIC_API_URL,
  },
})

// 2. Create .env.local
DATABASE_URL=postgresql://...
NEXT_PUBLIC_API_URL=https://api.example.com

// 3. Use in code
import { env } from "env"
const dbUrl = env.DATABASE_URL
```

### Patching Dependencies

```bash
# 1. Modify package in node_modules
# Edit node_modules/package-name/file.js

# 2. Create patch
npx patch-package package-name

# 3. Commit patch file
git add patches/package-name+version.patch
git commit -m "fix: patch package-name for X"

# Patches auto-apply on yarn install (postinstall hook)
```

### Analyzing Bundle Size

```bash
# Generate bundle analysis
yarn analyze

# Opens bundle analyzer in browser
# Shows size breakdown by route and package
```

### Viewing Component Relationships

```bash
# Generate coupling graph
yarn coupling-graph

# Opens graph.svg
# Shows component dependencies and relationships
```

---

## Important Constraints

### Package Manager

- **MUST use Yarn 1.22.19** (enforced via preinstall hook)
- npm/pnpm will fail
- Always use `--frozen-lockfile` in CI

### Node Version

- **Minimum:** Node 18.15.0
- Specified in `package.json` engines

### Next.js Router

- Uses **Pages Router**, NOT App Router
- Pages go in `pages/` directory
- API routes in `pages/api/`

### TypeScript

- Strict mode enabled
- Cannot disable strict checks
- Use proper types, avoid `any`

### Import Paths

- Absolute imports enabled via `baseUrl: "."`
- Can import from root: `import { Button } from "components/Button/Button"`

### Conventional Commits

- Pre-commit hook enforces format
- Commit will fail without proper prefix
- Required for semantic release

### Storybook

- Write stories in **TSX only**, not MDX
- Smoke testing doesn't work with MDX
- All stories in `components/**/*.stories.tsx`

### Testing

- Jest tests must not conflict with E2E tests
- E2E tests in `e2e/` directory only
- Storybook tests require built Storybook

---

## State Management Recommendations

This boilerplate doesn't include state management. Recommended options:

### Zustand
- **Best for:** Small to medium apps
- **Pros:** Simple, fast, small bundle
- **Use when:** Need straightforward global state

### Jotai
- **Best for:** Atomic state management
- **Pros:** Minimal API, granular updates
- **Use when:** Need fine-grained reactivity

### Recoil
- **Best for:** Complex state with derived values
- **Pros:** Atoms + selectors, Facebook-backed
- **Use when:** Need sophisticated state derivation

---

## Observability

### OpenTelemetry Integration

**Setup:** `instrumentation.ts`

```typescript
import { registerOTel } from "@vercel/otel"

export function register() {
  registerOTel("next-app")
}
```

**Enabled in:** `next.config.mjs`

```javascript
experimental: { instrumentationHook: true }
```

**Tracks:**
- Request performance
- Server-side rendering metrics
- API route latency
- Custom spans (can be added)

---

## Key Files Reference

| File | Purpose | Location |
|------|---------|----------|
| Package manifest | Dependencies & scripts | `package.json` |
| TypeScript config | Compiler options | `tsconfig.json` |
| Next.js config | Framework settings | `next.config.mjs` |
| Tailwind config | Theme & styling | `tailwind.config.js` |
| ESLint config | Linting rules | `.eslintrc.js` |
| Prettier config | Formatting rules | `prettier.config.js` |
| Jest config | Test setup | `jest.config.mjs` |
| Playwright config | E2E testing | `playwright.config.ts` |
| Environment vars | Type-safe env | `env.mjs` |
| Storybook config | Component docs | `.storybook/main.ts` |
| Pre-commit hooks | Git hooks | `.pre-commit-config.yaml` |
| Semantic release | Versioning | `.releaserc` |
| Observability | Telemetry | `instrumentation.ts` |

---

## Additional Resources

- **Documentation:** See README.md for user-facing documentation
- **Discord:** https://blazity.com/discord
- **Contributing:** Follow conventional commits and create PRs
- **License:** MIT

---

## AI Assistant Guidelines

When working with this codebase:

1. **Always use Yarn**, never npm or pnpm
2. **Follow CVA pattern** for component variants
3. **Create Storybook stories** for new components
4. **Use conventional commits** for all changes
5. **Maintain type safety** - avoid `any`, use proper types
6. **Colocate tests** with source files
7. **Use absolute imports** from project root
8. **Extend Radix UI** for accessible components
9. **Test across layers** - unit, integration, E2E, visual
10. **Run `yarn lint:fix && yarn prettier:fix`** before committing

**Common Issues:**
- Import errors → Check ESLint import order rules
- Test failures → Ensure mocked router for Next.js components
- Bundle size → Use `yarn analyze` to identify heavy packages
- Tailwind conflicts → Use `twMerge` for className merging
- Type errors → Check `@total-typescript/ts-reset` for type improvements

---

**Last Updated:** 2025-11-14
**Repository:** next-enterprise
**Maintained by:** Blazity
