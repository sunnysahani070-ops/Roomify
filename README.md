# Roomify

Roomify is an AI-first design platform built with React Router 7 and Puter. It lets users instantly convert 2D architectural floor plans into photorealistic, top-down 3D renders. Features include local browser storage fallback, a drag-and-drop uploader, and an interactive before/after comparison slider.

---

## 🚀 Features

- **2D-to-3D Conversion**: Instantly transform standard architectural blueprint sketches or floor plans into a photorealistic 3D top-down render using Gemini via Puter's serverless AI engine.
- **LocalStorage Fallback Mode**: Fully functional client-side offline/local mode that saves project history and settings directly to the browser's `localStorage` if the Puter worker URL is not configured.
- **Interactive Before/After Slider**: View and compare the original floor plan alongside the newly rendered 3D plan using a responsive drag-to-reveal slider.
- **Drag-and-Drop Uploader**: Fully custom uploader component with instant validation, analysis animations, and status reporting.

---

## 🛠️ Tech Stack

- **Framework**: [React Router v7](https://reactrouter.com/) (Single Page Application / Server-Side Rendered template)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) & Vanilla CSS variables
- **AI Engine**: [Puter.js SDK](https://puter.com/) (Keyless, serverless AI text-to-image API utilizing the `gemini-2.5-flash-image-preview` model)
- **Icons**: [Lucide React](https://lucide.dev/)
- **UI Components**: custom `Button`, `Upload`, and [React Compare Slider](https://github.com/danielfriyia/react-compare-slider)

---

## 📂 Project Structure

```
├── app/                      # Main React Router application
│   ├── routes/
│   │   ├── home.tsx          # Homepage with file upload and project list
│   │   └── visualizer.$id.tsx# 3D Visualizer page with comparison slider
│   ├── app.css               # App global styling rules
│   ├── root.tsx              # Root app component (handles guest authentication state)
│   └── routes.ts             # Route definitions mapping URLs to pages
├── components/               # UI components
│   ├── ui/
│   │   └── Button.tsx        # Styled button components
│   ├── Navbar.tsx            # Navigation bar with auth toggles
│   └── Upload.tsx            # Drag-and-drop blueprint uploader component
├── lib/                      # Business logic & actions
│   ├── ai.action.ts          # Integrates with Puter.js AI endpoints
│   ├── constants.ts          # System-wide prompts, storage paths, and sizes
│   ├── puter.action.ts       # Main project actions (save, list, fetch)
│   ├── puter.hosting.ts      # Puter.js custom hosting helpers
│   └── utils.ts              # Common utility functions (blobs, slugs, extensions)
├── types/
│   └── type.d.ts             # Global TS definitions (AuthState, AuthContext, DesignItem)
└── tsconfig.json             # TypeScript compiler settings
```

---

## 🛠️ The "Making Of" (Development & Debugging)

This section details key architectural improvements and bugs resolved during the development of Roomify:

### 1. Resolving the "Unresolved Modules" Errors
**Problem**: The compiler flagged errors like `Cannot find module '@heyputer/puter.js'` and `Cannot find module 'react-compare-slider'`.  
**Solution**: These third-party dependencies were missing from the project's dependency manifest. We installed them to register their types and source files:
```bash
npm install @heyputer/puter.js react-compare-slider
```

### 2. Fixing the Editor TypeScript Scopes
**Problem**: TypeScript compiler checks (`npx tsc`) succeeded, but local editor language servers flagged local imports (`../../lib/ai.action` or `./ui/Button`) with errors.  
**Solution**: Editors for React Router v7 configure TS contexts relative to the `app/` folder. Files outside `app/` (in `components/` and `lib/`) could not resolve global types defined in `type.d.ts`. Prepending reference directives forced the TS language server to index the types:
```typescript
/// <reference path="../type.d.ts" />
```

### 3. Implementing the LocalStorage Fallback Layer
**Problem**: The project originally failed to complete uploads because it required a deployed Puter worker backend (`VITE_PUTER_WORKER_URL`). Without it, calls to `createProject` returned `null` and trapped users on the loading state.  
**Solution**: Built a transparent `localStorage` fallback layer in [lib/puter.action.ts](file:///e:/nextjs-projects/roomify/lib/puter.action.ts). If the Puter URL is missing, the application automatically handles listing, reading, and writing projects locally using the browser's data API.

### 4. Coercing Slider Image Types
**Problem**: `ReactCompareSliderImage` rejected `null` values for its `src` property, while the database stored them as `string | null | undefined`.  
**Solution**: Coerced database values to `undefined` before passing them to the slider component:
```tsx
<ReactCompareSliderImage src={currentImage || project?.renderedImage || undefined} ... />
```

---

## ⚙️ Setup and Installation

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Copy the env template or create a `.env` file at the root:
```bash
VITE_PUTER_WORKER_URL=
```
*Note: Leave this blank to run the app in **Local Mode**.*

### 3. Run Development Server
```bash
npm run dev
```
Open [http://localhost:5173/](http://localhost:5173/) (or the port specified in terminal) in your browser.

### 4. Build for Production
```bash
npm run build
npm run start
```
"# Roomify" 
