# druxt/.github

The [Druxt](https://druxtjs.org) organization's profile and its default community files.

- [`profile/README.md`](profile/README.md) is the page on [github.com/druxt](https://github.com/druxt).
- [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md), [`SECURITY.md`](SECURITY.md) and the issue and pull request templates in [`.github/`](.github) apply to every repository in the organization that has no file of its own.

## Checks

```sh
npm ci
npm run lint
```

`npm run lint` runs Prettier, markdownlint, cspell, Vale, a check for links to private hosts and a check for AI attribution. Vale downloads on the first run, version and checksum pinned. Each check also runs alone, as `npm run lint:format`, `lint:md`, `lint:cspell`, `lint:prose`, `lint:private` or `lint:attribution`. `npm run lint:format:fix` applies Prettier's formatting.

`npm run lint:attribution` checks the tracked files only. CI also checks the pull request's commits and its description. To check a branch's commits before pushing, run `bash scripts/check-attribution.sh origin/main`. To check a description as well, put it in `MERGE_REQUEST_DESCRIPTION` first: `MERGE_REQUEST_DESCRIPTION="$(cat description.md)" bash scripts/check-attribution.sh origin/main`.

CI runs the same checks on every pull request, plus commitlint on its commits and actionlint on the workflows. `CODE_OF_CONDUCT.md` is the Contributor Covenant as published, so the Markdown, spelling and prose checks leave it out.
