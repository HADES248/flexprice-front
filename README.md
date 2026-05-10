# Storybook Deployment & Component Documentation

# Deploying Storybook on Vercel

This guide explains how to deploy a Storybook setup built with React, Vite, Tailwind CSS, React Router, and TanStack Query to Vercel.

---

# Why Storybook?

Storybook was used to:

* Build UI components independently
* Test component states in isolation
* Create reusable design system components
* Improve collaboration between developers and designers
* Document UI behavior visually
* Validate provider-dependent components like Router and React Query

---

# Architecture Overview

The application uses:

* React
* TypeScript
* Vite
* Storybook
* Tailwind CSS
* React Router
* TanStack Query
* Context Providers

Many components depended on application-level providers such as:

* `MemoryRouter`
* `ReactQueryProvider`
* `SidebarProvider`

To make these components work inside Storybook, custom decorators were added.

---

# Provider Strategy Used in Stories

Several components failed initially because Storybook renders components in isolation.

Errors encountered included:

```txt
useNavigate() may be used only in the context of a <Router>
```

```txt
No QueryClient set, use QueryClientProvider to set one
```

```txt
useGlobalLoading must be used within ReactQueryProvider
```

These issues were solved by wrapping stories with required providers.

---

# Final Storybook Decorator Setup

```tsx
import { MemoryRouter } from 'react-router-dom';
import ReactQueryProvider from '@/core/services/tanstack/ReactQueryProvider';
import { SidebarProvider } from '@/components/ui';

export const decorators = [
  (Story) => (
    <MemoryRouter>
      <ReactQueryProvider>
        <SidebarProvider defaultOpen={true}>
          <Story />
        </SidebarProvider>
      </ReactQueryProvider>
    </MemoryRouter>
  ),
];
```

---

# Example: AppSidebar Story

```tsx
import type { Meta, StoryObj } from '@storybook/react';
import { MemoryRouter } from 'react-router-dom';

import AppSidebar from './AppSidebar';
import ReactQueryProvider from '@/core/services/tanstack/ReactQueryProvider';
import { SidebarProvider } from '@/components/ui';

const meta: Meta<typeof AppSidebar> = {
  title: 'Layout/AppSidebar',
  component: AppSidebar,

  decorators: [
    (Story) => (
      <MemoryRouter>
        <ReactQueryProvider>
          <SidebarProvider defaultOpen={true}>
            <div className='h-screen w-[280px] bg-white'>
              <Story />
            </div>
          </SidebarProvider>
        </ReactQueryProvider>
      </MemoryRouter>
    ),
  ],
};

export default meta;

type Story = StoryObj<typeof AppSidebar>;

export const Default: Story = {};
```

---

# Running Storybook Locally

Install dependencies:

```bash
npm install
```

Run Storybook:

```bash
npm run storybook
```

Storybook runs at:

```txt
http://localhost:6006
```

---

# Building Storybook for Production

Generate the static Storybook build:

```bash
npm run build-storybook
```

This creates a:

```txt
storybook-static/
```

folder containing the production-ready Storybook site.

---

# Deploying Storybook on Vercel

## Step 1: Push Project to GitHub

```bash
git add .
git commit -m "storybook deployment"
git push origin main
```

---

## Step 2: Login to Vercel

Open:

```txt
https://vercel.com
```

Sign in with GitHub.

---

## Step 3: Import Repository

* Click "Add New"
* Click "Project"
* Select your GitHub repository

---

## Step 4: Configure Build Settings

Use these settings:

## Framework Preset

```txt
Other
```

## Build Command

```bash
npm run build-storybook
```

## Output Directory

```txt
storybook-static
```

## Install Command

```bash
npm install
```

---

# Recommended package.json Scripts

```json
{
  "scripts": {
    "storybook": "storybook dev -p 6006",
    "build-storybook": "storybook build"
  }
}
```

---

# Optional: vercel.json

If needed, create:

```json
{
  "buildCommand": "npm run build-storybook",
  "outputDirectory": "storybook-static"
}
```

---

# Deployment Result

After deployment, Vercel provides a public URL such as:

```txt
https://your-project.vercel.app
```

The Storybook UI becomes accessible online for:

* Team reviews
* QA testing
* UI documentation
* Component demonstrations
* Design validation

---

# Folder Structure Example

```txt
src/
 ├── components/
 │    ├── atoms/
 │    ├── molecules/
 │    ├── organisms/
 │    └── ui/
 │
 ├── stories/
 │
 ├── hooks/
 ├── providers/
 ├── core/
 └── types/
```

---

# Key Learnings

## 1. Components often depend on app-level providers

Storybook renders components independently, so providers must be recreated.

---

## 2. Decorators are essential

Decorators allow wrapping stories with:

* Routers
* Query providers
* Theme providers
* Authentication contexts
* Sidebar contexts

---

## 3. Storybook improves scalability

Benefits include:

* Faster UI development
* Easier debugging
* Reusable components
* Better design consistency
* Easier onboarding for new developers

---

# Technologies Used

* React
* TypeScript
* Vite
* Storybook
* Tailwind CSS
* React Router DOM
* TanStack React Query
* Lucide Icons

---

# Future Improvements

Potential enhancements:

* Dark mode stories
* Accessibility testing
* Visual regression testing
* Storybook Docs addon
* Chromatic integration
* Theme switching
* Responsive viewport testing

---

# Author

Shivansh Singh
