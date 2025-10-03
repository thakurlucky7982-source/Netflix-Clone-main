# React + Vite

This project is a simple Netflix-style UI built with React and Vite. This project demonstrates a responsive layout with a navigation bar, title cards, a player page, authentication (Firebase), and reusable components. It's intended as a learning/demonstration project rather than a production-ready streaming service.

---

- ## Features

- React + Vite setup for fast development
- Responsive UI components: NavBar, TitleCards, Footer
- Pages: Home, Login, Player
- Static assets (images/icons) organized under `src/assets`
- Simple Firebase integration (see `src/firebase.js`) for authentication

---

## Quick start

Requirements:
- Node.js 16+ (recommended 18+)
- npm (or yarn)

1. Install dependencies

```powershell
cd d:/Netflix-Clone-main/Netflix-Clone-main
npm install
```

2. Start the dev server

```powershell
npm run dev
```

The app will open at the address printed by Vite (usually http://localhost:5173).

3. Build for production

```powershell
npm run build
npm run preview
```

---

## Firebase notes

This project includes `src/firebase.js` for Firebase configuration. The repository does not contain real Firebase credentials. To enable authentication or other Firebase features:

1. Create a Firebase project at https://console.firebase.google.com/
2. Enable the Authentication provider(s) you want (for example, Email/Password or Google)
3. Copy your Firebase config into `src/firebase.js` following the existing file's structure.

Make sure not to commit your real API keys into a public repository. Use environment variables or a separate config file ignored by git for production.

---

## Project structure

- `index.html` - Vite entry HTML
- `src/main.jsx` - React entry
- `src/App.jsx` - App component / routing
- `src/firebase.js` - Firebase initialization (edit with your config)
- `src/Components` - reusable components
	- `NavBar`, `TitleCards`, `Footer`
- `src/Pages` - page-level components
	- `Home`, `Login`, `Player`
- `src/assets` - images and static assets

---

## Scripts

Key scripts from `package.json` (standard Vite setup):

- `npm run dev` - start dev server
- `npm run build` - build production bundle
- `npm run preview` - locally preview production build

---

## Development tips

- Linting/formatting: add ESLint / Prettier if you want consistent style
- Add environment-specific Firebase config using `.env` files and `import.meta.env`
- Add route protection for the `Player` page if you require authenticated access

---

## Contributing

Contributions are welcome. A simple workflow:

1. Fork the repository
2. Create a feature branch
3. Open a pull request with a clear description of the change

---

## License

This project is provided for learning and demonstration. Add a LICENSE file if you plan to publish or share this project publicly.

---

## Contact

If you want help extending this project (adding search, API integration, or a backend), tell me what you'd like to implement and I can help.

## React Compiler

The React Compiler is not enabled on this template. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
