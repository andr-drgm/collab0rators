# Collaborators

Collaborators connects GitHub issues to bounties. Contributors submit a pull request in the dashboard. When GitHub reports a qualifying merge, the app credits the contributor's account.

## Submit a solution

1. Sign in through Privy with the GitHub account that will author the pull request.
2. Pick an active bounty posted by someone else. Check the repository owner, repository name and issue number.
3. Open your pull request against that repository. Explain the change and how to verify it. Reference the issue in the PR description.
4. **Before the merge**, choose **Submit Solution** on the bounty card. Paste the upstream pull request URL, for example `https://github.com/owner/project/pull/42`. Double-check it before sending. Each user gets one submission per bounty.
5. Look for “Solution submitted successfully!” and keep the PR link. The submission starts as `PENDING`.

A GitHub issue comment alone does not create a submission. The [submission route](src/app/api/bounties/submissions/route.ts) reads the PR number from the URL and checks the repository. The [merge handler](src/app/api/github/webhook/route.ts) checks the PR author later.

### What counts as payment?

The merge handler increments `User.unclaimedTokens` by the bounty amount. The [account endpoint](src/app/api/user/me/route.ts) exposes that balance. A credit in this database is separate from a wallet transfer. Confirm settlement terms with the maintainer before starting paid work.

## Run locally

Use Node.js 22, pnpm 9, a development PostgreSQL database and a Privy app configured for GitHub login. See the [package scripts](package.json), [Prisma schema](prisma/schema.prisma) and [login provider](src/app/PrivyProviders.tsx).

Create a local `.env` in the repository root. Replace these example values and keep the file out of version control.

```dotenv
DATABASE_URL=postgresql://user:password@localhost:5432/collaborators_dev
NEXT_PUBLIC_PRIVY_APP_ID=your_app_id
PRIVY_APP_SECRET=your_server_secret
GITHUB_WEBHOOK_SECRET=your_development_webhook_secret
```

Set a server-side `GITHUB_TOKEN` for authenticated issue search, labels and issue details. The [commits route](src/app/api/github/commits/route.ts) can use `GITHUB_ACCESS_TOKEN` if the linked GitHub account does not supply an access token. Keep credentials out of variables prefixed with `NEXT_PUBLIC_`.

```sh
pnpm install --frozen-lockfile
pnpm exec prisma generate
pnpm exec prisma migrate deploy
pnpm dev
```

Use a dedicated development database. The migration command applies pending migrations to the database in `DATABASE_URL`. Open [localhost:3000](http://localhost:3000), sign in and visit [the dashboard](http://localhost:3000/dashboard).

## Verify a merge in a test repository

Configure a GitHub webhook with a reachable HTTPS URL ending in `/api/github/webhook`, JSON payloads, and the same secret as the server. Subscribe to issues and pull requests. Inspect delivery status in GitHub and the resulting records in the development database with `pnpm exec prisma studio`.

Start with an active test bounty and a pending submission from a second account. Record that user's starting balance. Use the following checks with a test repository and test data only.

| GitHub delivery | Expected result |
| --- | --- |
| Signed ping | The endpoint acknowledges the delivery. |
| PR closed without merging | No credit. |
| Issue closes before the matching merge event | An active bounty can become `CANCELLED`. The matching merge can still solve it. |
| Merged PR with matching repository, PR number and author | Bounty becomes `SOLVED`, submission becomes `APPROVED` and verified, and the balance increases by the bounty amount. |
| Redelivery of that merge | No second credit. |

If a delivery returns 401, check the [signature verifier](src/lib/github-webhook.ts) and the webhook secret on both sides. If delivery succeeds but the PR stays pending, compare the repository, PR number and author login with the saved submission. A successful HTTP response alone does not show that a submission matched.
