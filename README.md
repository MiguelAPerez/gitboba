# GitBoba

> [!NOTE]
> The [public beta](https://gitboba.app/beta/) is open: try new builds on TestFlight before they reach the App Store, and help us improve GitBoba with real-world feedback. We aim to release about every two weeks, and App Review can add a few days before an update reaches everyone.

A native Gitea and Forgejo client for iPhone and iPad.

Browse and manage your self-hosted [Gitea](https://gitea.io) or [Forgejo](https://forgejo.org) server — including [Codeberg](https://codeberg.org) — or try **Demo mode** with sample repos, issues, pull requests, and Actions. Repos, pull requests, issues, Actions, and notifications in a clean SwiftUI app.

<img src="images/screenshot-home.png" alt="GitBoba Home Screen" width="300">

## Features

- **Home** — personalized feed of your repos, open PRs, and issues
- **Notifications** — inbox for your Gitea or Forgejo account
- **Explore** — browse organizations, teams, webhooks, and labels
- **Repos** — repo detail, branches, commits, file tree, PRs, issues
- **Actions** — live workflow runs, job logs, and artifact downloads
- **Demo** — explore the app without connecting a server (1.18+)

## Requirements

- iOS / iPadOS 26+
- A Gitea or Forgejo instance **or** Demo mode (no account)
- An API token from your server (Settings → Applications → Generate Token) when not using Demo

## Open source

Two of the pieces built for GitBoba are public:

- **[HighlightBoba](https://github.com/MiguelAPerez/HighlightBoba)** — the grammar-driven syntax highlighter behind GitBoba's code views. Swift, MIT licensed.
- **[openstash](https://github.com/MiguelAPerez/openstash)** — a command-line tool that caches OpenAPI and Swagger specs. We use it to track GitBoba's coverage of the Gitea API from one server release to the next.

## Privacy

GitBoba collects no data. All credentials are stored locally in the system Keychain. All network traffic goes directly to your own server.

[Full Privacy Policy](privacy)

## Support

Open an issue in the project tracker for bugs and feature requests. Markdown rendering problems (formatting, Mermaid, previews) have a [dedicated template](https://github.com/MiguelAPerez/gitboba/issues/new?template=markdown_rendering.yml); everything else starts from [New issue](https://github.com/MiguelAPerez/gitboba/issues/new/choose). We aim to assign reports within **72 hours** and use status labels (`investigating`, `in-progress`, `upcoming-release`, `v2`) so you can follow progress.

We aim to release about every two weeks, when there's something to ship. [TestFlight betas](https://gitboba.app/beta/) come out in between.

**[How we handle issues →](SUPPORT.md)**

Questions or sensitive reports: [contact@miguelaperez.dev](mailto:contact@miguelaperez.dev)
