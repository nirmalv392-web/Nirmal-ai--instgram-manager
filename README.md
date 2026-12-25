# Nirmal AI — Instagram Manager (Starter)

A mobile-friendly, static web starter for planning Instagram content.

## What works now
- Caption idea generator (local templates for Hindi, Gujarati, English, and Hinglish)
- Editable captions and hashtags
- Save, edit, copy, review, approve, and delete drafts
- Toast notifications for quick mobile feedback
- Drafts stored in this browser using localStorage
- Clear connection status and publishing safety notice

## Important limitations
- This is a starter/demo. It does **not** connect to Instagram, read insights, publish posts, schedule posts, or manage comments/DMs.
- Approving a draft does not publish it.
- Demo metrics are not live Instagram analytics.
- Never put Instagram passwords, Meta access tokens, or API secrets in this public repository or browser code.

## Run it
Open `index.html` in a browser. No build tools or package installation are required.

## Put it in your GitHub repository
1. Open your repository on GitHub (`https://github.com/nirmalv392/<your-repo-name>`).
2. Choose **Add file → Upload files**.
3. Upload `index.html` and `README.md`.
4. Commit the changes to the `main` branch.

## Publish with GitHub Pages
In the repository, open **Settings → Pages**. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save. GitHub will show the live URL when deployment finishes.

## Next development milestone
Add a secure backend and official Meta Instagram Graph API OAuth for eligible Professional accounts. Keep tokens server-side, request only the permissions needed, and keep publishing behind explicit user approval until the user chooses otherwise.
