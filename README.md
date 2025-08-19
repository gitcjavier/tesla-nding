# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a Tesla landing page built with Astro 5, designed as a static site with modern web development practices. The project uses TypeScript with strict configuration and follows Astro's component-based architecture.

## Development Commands

### Essential Commands
- `pnpm install` - Install dependencies
- `pnpm dev` - Start development server at `localhost:4321`
- `pnpm build` - Build production site to `./dist/`
- `pnpm preview` - Preview production build locally

### Astro CLI Commands
- `pnpm astro add <integration>` - Add Astro integrations (e.g., tailwind, react, vue)
- `pnpm astro check` - Run TypeScript type checking
- `pnpm astro sync` - Generate TypeScript types for content collections
- `pnpm astro -- --help` - Get help with Astro CLI

### Development Server
The development server runs on `http://localhost:4321` with hot module replacement enabled.

## Architecture & Structure

### Project Structure
```
src/
├── assets/          # Static assets (images, icons)
├── components/      # Reusable Astro components
├── layouts/         # Page layouts
└── pages/           # File-based routing (pages)
public/              # Static files served directly
```

### Key Architectural Patterns

**Component-Based Architecture**: Uses `.astro` files which combine HTML templates, JavaScript logic, and scoped CSS in a single file format.

**File-Based Routing**: Pages in `src/pages/` automatically become routes. `index.astro` serves as the root page.

**Layout System**: Base layouts in `src/layouts/` provide consistent structure across pages. The main `Layout.astro` handles document structure and global styles.

**Asset Handling**: Assets in `src/assets/` are processed and optimized by Astro. Use `import` to reference them in components.

### TypeScript Configuration
- Uses `astro/tsconfigs/strict` for enhanced type safety
- Auto-generates types in `.astro/types.d.ts`
- Excludes `dist/` directory from compilation

### VSCode Integration
- Configured with Astro extension recommendation
- Debug configuration available for development server
- Launch configuration: "Development server" runs `./node_modules/.bin/astro dev`

## Component Development

### Astro Component Structure
```astro
---
// Component script (runs server-side)
import Component from './Component.astro';
const data = await fetchData();
---

<!-- Template (HTML with components) -->
<div>
  <Component prop={data} />
</div>

<style>
/* Scoped CSS - automatically scoped to this component */
div { margin: 1rem; }
</style>
```

### Asset Imports
```astro
---
import logo from '../assets/logo.svg';
---
<img src={logo.src} alt="Logo" />
```

## Adding Integrations

To add popular integrations:
- `pnpm astro add tailwind` - Tailwind CSS
- `pnpm astro add react` - React support
- `pnpm astro add vue` - Vue support
- `pnpm astro add svelte` - Svelte support

## Build & Deployment

### Production Build
- Run `pnpm build` to generate static files in `dist/`
- Files are optimized, minified, and ready for deployment
- Use `pnpm preview` to test the production build locally

### Static Site Generation
This project builds to static HTML/CSS/JS files, making it suitable for deployment on:
- Static hosting (Netlify, Vercel, GitHub Pages)
- CDN platforms
- Traditional web servers

## Development Notes

- Astro components render server-side by default for optimal performance
- Client-side JavaScript is only sent when explicitly needed with client directives
- CSS is automatically scoped to components unless using global styles
- TypeScript is fully supported without additional configuration
