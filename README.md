# firstmerge

A "good first issue" label doesn't tell you whether anyone will actually reply. firstmerge
looks at real pull-request history for active open-source repos and scores them on how they
actually treat outside contributors: how often their PRs get merged, how fast maintainers
reply, and how many just get ignored.

- **Signed out:** a free preview of the top 2 repos.
- **Signed in with GitHub:** the full ranked list, re-ranked for the languages and topics in
  your own public repos, plus open first issues, a realistic timeline, and each repo's
  contributing guide and AI-contribution policy.

[Try it live](https://firstmerge-ten.vercel.app/)

![firstmerge's live preview, with outside-PR merge rates and maintainer reply times](docs/1-firstmerge-preview.png)

## How scores are computed

The data pipeline reads real PR history through GitHub GraphQL. The score is a signal
for where to start, not a promise that your PR will be merged.

- **Who counts as outside:** non-draft PRs from `NONE`, `FIRST_TIME_CONTRIBUTOR`,
  `FIRST_TIMER`, or `CONTRIBUTOR` authors in the last 180 days. Authors with 3 or more
  PRs in the sample are excluded as regulars, since private org membership can make
  staff look like outside contributors.
- **What counts as a reply:** a comment or review from an `OWNER`, `MEMBER`, or
  `COLLABORATOR`. Bot accounts and automated-looking logins are filtered out, and
  replies less than 60 seconds after a PR opens are ignored as likely automation.
- **Merge rate:** merged outside PRs divided by closed or merged outside PRs, plus
  open PRs left without a maintainer reply for at least 14 days. Those ignored PRs
  count as misses rather than disappearing from the denominator.
- **Unanswered PRs:** among outside PRs at least 7 days old, the share with no
  maintainer reply and no merge. A merge counts as an answer; a silent close doesn't.
- **The 0-100 score:** merge rate (35 points), median first-reply speed (25), answered
  PRs (15), available good first issues (10), a contributing guide (5), and outside-PR
  volume (10). Merge rate is smoothed toward 50% with a 5-PR prior so small samples
  don't dominate. Reply speed gets full points at 24 hours or less and none at 14 days.
- **Which repos make the list:** active public repos are searched across four star
  bands per language, starting at 200 stars. The pipeline keeps repos with at least
  10 outside PRs and medium or high confidence, reserves up to 15 qualifying repos
  per language, then adds 40 top-scoring repos overall.

**Known limits:** these are heuristics, not verified team identities. Frequent outside
contributors can be excluded, and unusually fast human replies can be missed. The
pipeline samples up to 300 recent PRs, with only the first 4 comments and 3 reviews
per PR, so busy repos can have a shorter window than 180 days; windows under 14 days
are skipped. Reply-time medians cover answered PRs only, and data is a snapshot from
the last refresh, not a live feed. The selected repos aren't a representative sample
of all open source.

## Run it locally

```bash
npm install
npm run data:sample      # generates 40 FICTIONAL sample repos, so it runs with no GitHub token
npm run dev              # http://localhost:3000
```

Copy `.env.example` to `.env.local` first. With `AUTH_DEV_LOGIN=1` set there, a "Dev login"
button appears locally so you can see the signed-in view without setting up GitHub OAuth.

### Optional: sign in with real GitHub

1. Create an OAuth app at github.com/settings/developers — homepage `http://localhost:3000`,
   callback `http://localhost:3000/api/auth/callback/github`.
2. Put its client ID and secret in `.env.local` as `AUTH_GITHUB_ID` / `AUTH_GITHUB_SECRET`.
3. Set `AUTH_SECRET` to a random value
   (`node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"`).

### Optional: pull real repo data instead of the sample set

```bash
# .env.local: GITHUB_TOKEN=...   (a fine-grained token, no extra permissions needed)
npm run data
```

This takes a few minutes and hits the GitHub API, so it's a separate step from `npm install`.
