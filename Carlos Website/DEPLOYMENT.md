# GitHub and Vercel handoff

This project is a static Vite site. The source lives in the repository root, the production build command is `npm run build`, and Vite writes the deployable output to `dist/`.

## 1. Put the project on GitHub

Create a new empty repository on GitHub. Do not add a README, `.gitignore`, or license during repository creation because this project already contains those files.

From the project root, keep the existing Manus `origin` remote if you want Manus checkpoints to continue working, and add GitHub as a second remote:

```bash
git remote add github https://github.com/OWNER/REPOSITORY.git
git push -u github main
```

Replace `OWNER/REPOSITORY` with your GitHub account or organisation and repository name. Verify the connection with:

```bash
git remote -v
git status
git log --oneline -1
```

If you are working from a downloaded copy that has no remote yet, use `git remote add origin ...` instead. GitHub recommends pushing the local branch with `git push REMOTE-NAME BRANCH-NAME`; the commands above use `github` so the Manus remote is not accidentally replaced. Do not commit secrets; this project has no runtime secrets.

## 2. Deploy from GitHub to Vercel

In Vercel, choose **Add New… → Project**, connect GitHub, select the repository, and import it. Vercel’s Git integration can create a deployment for each branch push and Preview Deployments for pull requests.

Use these project settings if Vercel does not detect them automatically:

- Framework preset: **Vite**
- Root directory: `.`
- Install command: `npm install` (or leave the default)
- Build command: `npm run build`
- Output directory: `dist`
- Production branch: `main`

Click **Deploy**. Future pushes to `main` will update the production deployment, while other branches and pull requests can receive preview URLs. Vercel documents the same Vite build flow and GitHub integration in its official guides:

- <https://vercel.com/docs/frameworks/frontend/vite>
- <https://vercel.com/docs/git/vercel-for-github>
- <https://docs.github.com/en/get-started/using-git/pushing-commits-to-a-remote-repository>

## 3. Optional custom domain

After the first deployment, open the Vercel project’s **Settings → Domains**, add the domain, and follow the DNS records Vercel provides. The current Manus URL and the future Vercel URL can coexist while you test the new deployment.
