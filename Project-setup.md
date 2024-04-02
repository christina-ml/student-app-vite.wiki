# 1. Project setup
Create a Vite app with React and TypeScript
```node
npm create vite@latest
```
✔ Project name: … `student-app-vite`

✔ Select a framework: › `React`

✔ Select a variant: › `TypeScript`

```node
cd student-app-vite
npm install
npm run dev
```

# 2. Remove starter code
- replace title `Vite + React + TS` to the name of this project in `index.html`

inside `public` folder:
- delete `vite.svg`

inside `src` folder:
- delete `assets` folder with `react.svg` inside of it
- remove all css in `App.css` and `index.css`
- in `App.tsx` remove starter code and imports

# 3. Install SASS/SCSS
```node
npm install sass
```
Update `.css` files to `.scss`

[Install SASS](https://sass-lang.com/install/)

# 4. Env variables
- Add `.env` file to `.gitignore`
- Add your backend API url to `.env` file. It should look something like this:
```node
VITE_API_URL = https://backendAPI...
```

[Env Variables](https://vitejs.dev/guide/env-and-mode)