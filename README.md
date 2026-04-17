<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/112c1ea9-7216-4398-8e04-6e40b0522bfb

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## Publish to GitHub Pages

1. Create a new empty GitHub repository.
2. Initialize Git locally and push this folder to the `main` branch:
   `git init`
   `git add .`
   `git commit -m "Initial commit"`
   `git branch -M main`
   `git remote add origin https://github.com/<your-username>/<your-repo>.git`
   `git push -u origin main`
3. In GitHub, open `Settings` -> `Pages` and set `Source` to `GitHub Actions`.
4. Every push to `main` will build and deploy the site automatically with the workflow in `.github/workflows/deploy-pages.yml`.
