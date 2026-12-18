# HELP ME UGET – VS Code starter project

## Open the project
1. Extract `HELP-ME-UGET.zip`.
2. Open the extracted `HELP-ME-UGET` folder in Visual Studio Code.
3. Open `index.html` in a browser. Recommended: install the **Live Server** extension in VS Code, right-click `index.html`, then choose **Open with Live Server**.
4. Navigate using the menu.

## Included pages
- `index.html` – Home / introduction to UGET
- `questions.html` – Student questions and manager answers
- `news.html` – News and announcements
- `members.html` – Member directory, departments and profiles
- `login.html` – Student registration/login and UGET member access

## Demo access keys
- `UGET-ISET` – UGET member access
- `UGET-UGET` – Manager access (can answer questions and manage member directory)

## Important limitations – read before publishing
This version is a **front-end localStorage prototype**, not a secure production platform:
- Accounts, questions, answers, news and member profiles are saved only in the browser that created them.
- Visitors on another device/browser will NOT see the same data.
- Passwords and access keys are stored/checked in browser JavaScript and are NOT secure.
- Anyone can inspect the source code and discover the demo access keys.
- Do not use real passwords, private information or confidential student data.
- Photo fields accept an image URL; they do not upload a file.

GitHub Pages can host this front-end, but it does not add a shared database or secure authentication. For the real public platform, connect a backend such as Supabase (still no Node.js required) and enforce roles and permissions in database policies.

## Publish with GitHub Pages
1. Create a GitHub repository named `HELP-ME-UGET`.
2. Upload all files and folders from this project (keep the folder structure).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish and open the URL shown in Settings → Pages.

## Reset demo data
In the browser, open Developer Tools → Console and run:
`localStorage.removeItem("helpMeUgetDataV1"); sessionStorage.removeItem("helpMeUgetSessionV1"); location.reload();`
This removes the local demo data from that browser.
