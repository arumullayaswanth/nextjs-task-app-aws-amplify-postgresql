323630# Deploying to AWS Amplify (Git-based CI/CD)

Amplify Gen 3 builds and deploys this app on every push once the GitHub repository is connected. There is no workflow file in the repo. The build is defined by the `deploy` block in `amplify.jsonc`.

## How the pipeline works

| Item | Value |
| --- | --- |
| Repository | https://github.com/arumullayaswanth/nextjs-task-app-aws-amplify-postgresql |
| Production branch | `master` |
| Install | `npm ci` |
| Build | `npx @aws-amplifygen3/adapter-nextjs` |
| Output directory | `.amplify` |

| Git event | Deploys to |
| --- | --- |
| Push to `master` | `production` |
| Push to any other branch | `preview` |
| Pull request from a branch in this repo | `preview` |
| Pull request from a fork | Never (the app has a backend) |

Put `[skip ci]` in a commit message to skip a deployment.

## Prerequisites

- AWS CLI v2 with credentials (`aws amplifygen3 app list` works).
- Latest code pushed to GitHub.
- `npm run build` passes locally.

## One-time setup

### Option A: Amplify console

1. Open https://console.aws.amazon.com/amplify/ and choose **Create app**.
2. Choose **Continue with GitHub** and authorize the AWS Amplify GitHub app for this repository.
3. Select the repository and choose `master` as the production branch.
4. On the **Configure your app** screen (configure the app name and optional settings), the repository `arumullayaswanth/nextjs-task-app-aws-amplify-postgresql` is shown:
   - **Branch:** `master`.
   - **App name:** `tasks`, which matches `name` in `amplify.jsonc`.
   - **Database and authentication:** tick **Add a database and authentication**. The app needs it for sign-in and `/tasks`.

5. Choose **Save and deploy**. This starts the first production deployment from `master`.

### Option B: CLI

Run from the project folder:

```
aws amplifygen3 create --git . --git-branch master
```

To connect an app that already exists:

```
aws amplifygen3 app edit --git . --git-branch master
```

## Day-to-day use

```
git add .
git commit -m "Describe the change"
git push origin master
```

Watch builds and logs in the Amplify console under the app's deployments.

## Configuration

- Show an environment's branches and triggers:
  `aws amplifygen3 env get --env production --output json`
- Change branches or events:
  `aws amplifygen3 env edit --env preview --git-branch '*' --git-branch '!master' --deploy-on-push enable`
  The patterns you pass replace the current list.
- Disconnect Git:
  `aws amplifygen3 app edit --git ""`

## After the first deploy

1. Open the deployed URL printed by Amplify and test sign-up, sign-in and creating tasks.
2. If sign-in fails, add the deployed URL to `backend.auth.trustedOrigins` in `amplify.jsonc`, then commit and push.

## Secrets

- Never commit `.secrets/`, `.env*` or `*.pem`. They are in `.gitignore`.
- Set deployed secrets with `aws amplifygen3 var set <NAME> --secret`.
- Never put secrets in `NEXT_PUBLIC_*` variables.

## Database changes

- Add schema changes as new files in `migrations/`. Never edit a migration that has been applied.
- Every new table's migration must grant access, enable row level security and add policies.
