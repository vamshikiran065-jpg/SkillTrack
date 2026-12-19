# SkillTrack — Personal Learning Dashboard

A responsive React app to organise skills, record learning hours, set targets and monitor progress. Data is saved in the browser with `localStorage`; no account or backend is required.

## Features
- Dashboard with skill count, learning hours, average progress and completed skills.
- Add, edit and delete skills.
- Skill categories, proficiency levels, progress percentage, hours, target hours and notes.
- Search and category filters.
- Learning goals view comparing hours invested with target hours.
- Responsive desktop and mobile layouts.
- Browser persistence using localStorage.

## Tech stack
- React + JavaScript
- HTML5
- CSS3 (custom responsive styling)
- Vite
- Lucide React icons

## Run locally
1. Install Node.js (LTS).
2. Extract this folder and open it in VS Code.
3. Open the terminal in the project folder.
4. Run:
   ```bash
   npm install
   npm run dev
   ```
5. Open the local URL printed by Vite (usually http://localhost:5173).

## Production build
```bash
npm run build
npm run preview
```
The production website is generated in `dist/`.

## Deploy to Vercel
1. Push this project folder to a GitHub repository.
2. In Vercel choose **Add New → Project** and import the repository.
3. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. Deploy. No environment variables are required.

## Data and limitations
- Skill data is stored in the current browser and device only.
- Clearing browser site data removes saved skills.
- This version does not include authentication, cloud sync or multi-user collaboration.
- The starter dashboard data is sample data. Delete or edit it and add your own skills.

## Suggested future improvements
User accounts and cloud database, weekly learning streaks, reminders, charts, CSV export, and project links per skill.
