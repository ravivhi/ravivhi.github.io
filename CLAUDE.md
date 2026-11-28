# ravivh.com (the site root)

This repo is the root of https://ravivh.com (the `ravivhi` user site; the custom domain is in `CNAME`). README.md has the details.

- `index.html` redirects to /guessingGame/.
- `.well-known/assetlinks.json` lets the Android apps open full screen: guessingGame, englishQuiz, alfi, ehadi and butz. It must stay at the domain root.
- Every other `ravivhi` repo publishes itself at `ravivh.com/<repo>/`: guessingGame, englishQuiz, alfi, ehadi and butz.

## Rules

- **Never remove or change an app's entry in `assetlinks.json`** without asking. That breaks the app's full-screen mode on every phone. After any edit, check that the JSON is valid: `jq . .well-known/assetlinks.json`.
- **Never add a folder named like another repo** (guessingGame, englishQuiz, alfi, ehadi, butz). It would conflict with that repo's site.
- **Never change or remove `CNAME`.** That takes the whole domain down.
- **Other sessions' commits:** if one has a problem, fix it in a new commit on top; never rewrite it.

## Auto-push

Every time you finish a request, check the change: JSON is valid, and the page opens in a browser. If it is OK, commit and push right away, without asking. Ask first for anything risky, which here means any change to `CNAME` or `assetlinks.json`.

## After every push: watch the GitHub checks

1. Find the run: `gh run list --repo ravivhi/ravivhi.github.io --commit $(git rev-parse HEAD)` (it is GitHub's "pages build and deployment"). If none is listed yet, wait a few seconds and retry.
2. Watch it in the background: `gh run watch <id> --exit-status`.
3. When it finishes, tell the user whether it passed or failed.
4. If it failed: read `gh run view <id> --log-failed`, fix the problem, push again and watch the new run too.
