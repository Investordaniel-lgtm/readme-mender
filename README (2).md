# README Mender

An agent that follows your README on a brand new machine, fixes what breaks, **proves the fix on another brand new machine**, and only then opens a pull request.

## The problem

Setup instructions rot. They still work for the author, whose machine already has everything installed, and fail for the next person.

## How it works

```
git push -> webhook -> mender (Sprite "elf-fix")
  1. read the README through the GitHub connector
  2. run its shell steps on a temporary Sprite
  3. step failed? ask a model (OpenRouter connector) for a small fix
  4. apply the fix and run everything again on a new temporary Sprite
  5. passed -> pull request      failed -> discard the fix and try again
     nothing passed -> GitHub issue
```

## Guardrails

- A fix may only change the failing step: replace it, add a setup command before it, or remove it.
- Fixes longer than three lines are rejected, as are ones that only hide the error (`echo`, `true`, `|| true`).
- No fix is proposed until it has actually run successfully.
- A removed step is flagged in the pull request for a human to check.
- The mender never merges. A person does.
- It only writes to repositories owned by the connected GitHub account.
- README commands run on temporary Sprites named `mend-run-...`, which cannot use the connectors limited to `elf-`.
- The README is passed to the model as data, with an instruction to ignore anything it says to do.

## Failure handling and state

- If a model errors, is rate limited or returns a rejected fix, the next free model is tried (up to five).
- Up to four fixes are tested per commit, and rejected ones are sent back to the model so they are not repeated.
- Temporary Sprites are deleted after each run, and leftovers from an interrupted run are removed before the next.
- A small JSON file records the last commit checked. A commit that ends in an error is not retried.
- Checks run one at a time.

## Check the code

```bash
node --version
node --check mender.mjs
```

## Setup

You need Fly.io Sprites, a GitHub connector and an OpenRouter connector, both limited to Sprite names starting with `elf-`.

1. `fly sprites create --skip-console elf-fix`
2. Put a Sprites API token in `/home/sprite/.elf-token` on `elf-fix`. Never commit it.
3. Upload `mender.mjs` to `/home/sprite/`.
4. Start it, with your repo in place of `owner/repo`:

```powershell
fly sprites exec -s elf-fix -- sprite-env services create mender --cmd node --args "/home/sprite/mender.mjs,watch,owner/repo" --http-port 8080
fly sprites config update --url-auth public -s elf-fix
```

5. Add a GitHub push webhook pointing at `https://YOUR-SPRITE-URL/push`.

To run once: `node mender.mjs owner/repo`

## Limits

- It only reads `bash`, `sh`, `shell` and `console` code blocks, not instructions in prose.
- It skips cloning its own repo and commands that start a server.
- Passing means the commands exited successfully. It does not prove they did what you meant, so review the pull request.
- The guardrails are simple checks, not a security review.
- Free models change and have daily limits.
- A run is cut off after 4 minutes.
- The report page is public and shows command output. `POST /push` is not authenticated, but only checks the listed repos.

## Disclosure

- Built between 27 and 31 December 2026.
- The README runner is adapted from my own project [Some Assembly Required](https://github.com/Investordaniel-lgtm/some-assembly-required), built in the same week for Fly.io Hack-mas. The model fix loop, guardrails, proof run and pull requests are new in this project.
- Third-party services: Fly.io Sprites and connectors, GitHub API, OpenRouter free models (including NVIDIA Nemotron). No npm packages.
- Written with AI assistance (Claude).
- Related work: [README Check](https://github.com/Driedsandwich/readme-check) and [readme-stranger](https://github.com/rogerwangdev/readme-stranger) also run README instructions in a clean environment.
