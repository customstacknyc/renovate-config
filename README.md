# CustomStack Renovate config

Shared [Renovate](https://docs.renovatebot.com/) rules for the sites CustomStack manages. This repo is public on purpose so repos in any GitHub org can use it. It contains rules only: no secrets, no customer details.

## Use it in a repo

1. Install the [Renovate GitHub app](https://github.com/apps/renovate) on the repo's org, for that repo.
2. Add `renovate.json` to the repo:

   ```json
   {
     "$schema": "https://docs.renovatebot.com/renovate-schema.json",
     "extends": ["github>customstacknyc/renovate-config"]
   }
   ```

Anything specific to one site goes in that site's own `renovate.json`, not here.

## What the defaults do (`default.json`)

- Opens update PRs on Mondays (New York time), at most 5 at a time, with a Dependency Dashboard issue listing everything pending. The window is the whole day because the hosted Renovate app doesn't run every hour and can miss a short one.
- Waits 3 days after a release before proposing it, so broken or compromised releases are usually pulled first.
- Security fixes skip both the schedule and the wait.
- Groups updates: dev tools (minor and patch) in one PR; Next.js and React together; Node in `.nvmrc`, the Dockerfile and `engines` together.
- Refreshes the lockfile weekly (also on Mondays) and pins GitHub Actions to exact commits.
- Never merges anything by itself.

### Held back

- **ESLint stays on 9.** The plugins Next.js's lint config uses (`eslint-plugin-react`, `eslint-plugin-import`, `eslint-plugin-jsx-a11y`) don't support ESLint 10 yet: npm has to override their peer requirements to install it. Remove the rule from `default.json` once all three list ESLint 10 in `peerDependencies`; Renovate then offers ESLint 10 again in every repo.

## Automerge (`automerge.json`)

Turn it on per repo, and only once branch protection on `main` requires CI (tests and Docker build) **and** the Vercel check, so both the primary and the failover are tested:

```json
"extends": ["github>customstacknyc/renovate-config", "github>customstacknyc/renovate-config:automerge"]
```

Minor, patch and lockfile updates then merge once all required checks pass. Majors, Next.js/React and Node always wait for review.
