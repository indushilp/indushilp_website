# Indushilp

Code for the Indushilp website and Indushilp Arc (CRM). Code lives here and on GitHub; catalogues, documents and photo originals stay in Google Drive.

## Folders

| Folder | What it is |
| --- | --- |
| `apps/website` | Public website at indushilp.com. Currently the single-file prototype (`index.html` + `img/`). |
| `apps/arc` | Indushilp Arc CRM (later phase). |
| `docs` | Notes and runbooks. |
| `CLAUDE.md` | Rules Claude follows when working in this repo. |

## Run the website locally

Open `apps/website/index.html` in VS Code, right-click and choose **Open with Live Server**. It opens at http://127.0.0.1:5500.

## Publish

Push to `main` on GitHub. Vercel builds and publishes automatically (Vercel project Root Directory: `apps/website`, Framework: Other).
