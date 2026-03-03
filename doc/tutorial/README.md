# React + TypeScript Application Setup Tutorial

This tutorial will guide you through creating a basic React + TypeScript application from scratch, starting from an empty directory:

- Create a new Node project
- Install React
- Install and configure Vite
- Install TypeScript and type definitions
- Add TypeScript configuration files:
  - `tsconfig.json`
  - `tsconfig.node.json`
  - `src/vite-env.d.ts`
- Add main scripts and styles:
  - `index.html`
  - `src/main.tsx`
  - `src/index.css`
- Create the main React component:
  - `src/App.tsx`
  - `src/App.css`

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- **Node.js** (version 18 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js)
- A code editor (VS Code recommended)

Verify your installation by running:

```bash
node --version
npm --version
```

## Step 1: Create Project Directory

Create a new directory for your React application and navigate into it:

```bash
mkdir my-first-react-ts-app
cd my-first-react-ts-app
```

## Step 2: Initialize a Node.js Project

Initialize a new Node.js project with npm:

```bash
npm init -y
```

This creates a `package.json` file with default settings. It contains project dependencies and scripts.

## Step 3: Install React

Install React and ReactDOM:

```bash
npm install react react-dom
```

## Step 4: Install and Configure Vite

**Vite** is a build tool used during development and for production builds.

### Step 4.1: Install Vite and React Plugin

```bash
npm install --save-dev vite @vitejs/plugin-react
```

### Step 4.2: Configure Vite

Create a `vite.config.ts` file in the root directory:

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
	plugins: [react()],
	server: {
		port: 3100,
		open: true
	}
});
```

**Note:** If port 3100 is already in use by another application, change it to one that is available.

### Step 4.3: Add Build Scripts

Open `package.json` and add the following scripts:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview"
  }
}
```

## Step 5: Install TypeScript

### Step 5.1: Install TypeScript and Types

Install TypeScript and React type definitions:

```bash
npm install --save-dev typescript @types/react @types/react-dom
```

### Step 5.2: Add TypeScript Configuration

Create `tsconfig.json` in the root directory:

```json
{
	"compilerOptions": {
		"target": "ES2020",
		"useDefineForClassFields": true,
		"lib": [
			"ES2020",
			"DOM",
			"DOM.Iterable"
		],
		"module": "ESNext",
		"skipLibCheck": true,
		"moduleResolution": "Bundler",
		"allowImportingTsExtensions": true,
		"resolveJsonModule": true,
		"isolatedModules": true,
		"noEmit": true,
		"jsx": "react-jsx",
		"strict": true,
		"noUnusedLocals": true,
		"noUnusedParameters": true,
		"noFallthroughCasesInSwitch": true
	},
	"include": [
		"src"
	],
	"references": [
		{
			"path": "./tsconfig.node.json"
		}
	]
}
```

Create `tsconfig.node.json` in the root directory:

```json
{
	"compilerOptions": {
		"composite": true,
		"skipLibCheck": true,
		"module": "ESNext",
		"moduleResolution": "Bundler",
		"allowSyntheticDefaultImports": true
	},
	"include": [
		"vite.config.ts"
	]
}
```

Create `src/vite-env.d.ts`:

```ts
/// <reference types="vite/client" />
```

## Step 6: Create Root index.html

Create `index.html` in the root directory:

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My First React TypeScript App</title>
</head>

<body>
  <div id="root"></div>
  <script type="module" src="/src/main.tsx"></script>
</body>

</html>
```

## Step 7: Create main.tsx (Entry Point)

This is the entry point that renders React into the DOM.

Create `src/main.tsx`:

```tsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import './index.css';

ReactDOM.createRoot(document.getElementById('root')!).render(
	<React.StrictMode>
		<App />
	</React.StrictMode>
);
```

## Step 8: Add Root Styling

Create `src/index.css`:

```css
* {
	margin: 0;
	padding: 0;
	box-sizing: border-box;
}

body {
	font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
		'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
		sans-serif;
	-webkit-font-smoothing: antialiased;
	-moz-osx-font-smoothing: grayscale;
}

code {
	font-family: source-code-pro, Menlo, Monaco, Consolas, 'Courier New',
		monospace;
}
```

## Step 9: Create App Component

React apps are built using components. `App.tsx` is your main component.

Create `src/App.tsx`:

```tsx
import './App.css';

function App() {
	return (
		<div className="App">
			<header className="App-header">
				<h1>Welcome to React + TypeScript!</h1>
				<p>This is your first React TypeScript application.</p>
			</header>
		</div>
	);
}

export default App;
```

Create `src/App.css`:

```css
.App {
	text-align: center;
	min-height: 100vh;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.App-header {
	color: white;
}

.App-header h1 {
	font-size: 3rem;
	margin-bottom: 1rem;
}

.App-header p {
	font-size: 1.2rem;
	margin-bottom: 2rem;
}
```

## Step 10: Run the Development Server

Start the development server:

```bash
npm run dev
```

## Step 11: Build for Production

When you're ready to deploy, create a production build:

```bash
npm run build
```

This creates an optimized `dist` folder with your production-ready files.

## Step 12: Preview Production Build

To preview your production build locally:

```bash
npm run preview
```

## Troubleshooting

### Port Already in Use

If the port used by Vite is already in use by another app, change it in `vite.config.ts`.

### Module Not Found

Ensure all dependencies are installed before running the app:

```bash
npm install
```

### Clear Cache and Reinstall

If you encounter weird errors, reinstall dependencies:

**macOS/Linux**

```bash
rm -rf node_modules package-lock.json
npm install
```

**Windows PowerShell**

```powershell
Remove-Item -Recurse -Force node_modules
Remove-Item -Force package-lock.json
npm install
```

## Congratulations! 🎉

You've successfully created your first React + TypeScript application!

## Additional Resources

- [React Official Documentation](https://react.dev/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [Vite Documentation](https://vitejs.dev/)
- [MDN Web Docs](https://developer.mozilla.org/)

Happy coding! 🚀
