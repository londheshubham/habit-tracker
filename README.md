# Habit Ledger

A small device-local habit tracker that can be installed as a PWA.

## Deploy on Vercel

1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New Project** and import that repository.
3. Keep the framework preset as **Other**.
4. Leave the build command empty and deploy the project root.

After deploy, share the Vercel URL. On Android, open it in Chrome and choose **Install app** or **Add to Home screen**. On iPhone, open it in Safari, tap Share, then choose **Add to Home Screen**.

Habit data is stored locally in each person's browser using IndexedDB, with localStorage as a fallback mirror. Sharing the link does not share habit data between users.
