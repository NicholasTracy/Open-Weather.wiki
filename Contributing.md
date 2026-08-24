# Contributing

See **[CONTRIBUTING.md](https://github.com/NicholasTracy/Open-Weather/blob/master/CONTRIBUTING.md)** in the repo.

Short version:

1. Open an issue with a template when the change is more than a small fix.
2. Branch from `master`.
3. Run `npm run typecheck` in `software/` if you touched the app.
4. Send a pull request. CI and path labels run automatically.

Do not add cloud accounts, required subscriptions, or telemetry. Weather stays on the user’s machine.

Dependabot PRs are auto-merged only when CI is green and an AI / safety review approves. If `master` goes red after that merge, automation reverts it and opens a **needs-human-review** issue.
