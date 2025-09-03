# Pasumarti Sumanth — Portfolio (React + Tailwind)

## Setup (local)
1. Install Node.js (LTS).
2. Extract this folder and `cd` into it.
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start dev server:
   ```bash
   npm start
   ```
Open http://localhost:3000

## Deploy to GitHub Pages
1. Create a GitHub repo named exactly: `pasumartisumanth.github.io`
2. Initialize git, commit and push:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/pasumartisumanth/pasumartisumanth.github.io.git
   git push -u origin main
   ```
3. Deploy:
   ```bash
   npm run deploy
   ```
Site will be live at: https://pasumartisumanth.github.io

## Add media
Place images inside `public/images/` with names `project1.jpg`, `project2.jpg`, ...
