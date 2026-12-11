# Skilta Piikki

Skilta Piikki is a Telegram Mini App that runs a student organisation's drinks tab. Members open it inside Telegram, log what they take from the shared fridge, and see their balance. Admins approve members and payments, manage products, close fiscal periods and send messages through the organisation's Telegram bot.

This wiki is the developer and maintainer documentation. It is built from the [`docs/`](https://github.com/jerealeksanteri/skilta-piikki/tree/main/docs/) folder of the repository and republished on every push to `main`. To change a page, edit the file in `docs/` in a pull request, not here. See [Contributing](Contributing#documentation).

## What the app does

| For members | For admins |
|---|---|
| Register by opening the Mini App and wait for approval | Approve, deactivate, promote, delete members |
| Log drinks with a quantity, then change or undo them during a short undo window | Approve or reject payment requests, with their own undo window |
| Pin favourite products | Log payments on behalf of members |
| See balance, rank, the leaderboard and their full history | Manage products, prices and cost prices |
| Request payments, and pay off debts from closed fiscal periods | Close fiscal periods: negative balances become debts and are reset to zero |
| Get Telegram messages on approvals, rejections and rewards | Run rewards (one-off or recurring), the slot machine, newsletters and message templates |
| Play the slot machine, when an admin has turned it on | Read reports, the ledger check and the audit log; export CSVs |

## Where to start

- **New to the code?** Read [Architecture](Architecture), then [Getting Started](Getting-Started) to run it locally.
- **Working on the backend?** [Data Model](Data-Model), [Money and Ledger](Money-and-Ledger), [API Reference](API-Reference), [Testing](Testing).
- **Working on the frontend?** [Frontend](Frontend).
- **Shipping a change?** [Contributing](Contributing), [CI/CD and Releases](CI-CD-and-Releases), [Deployment](Deployment).

## All pages

**Overview**
- [Architecture](Architecture): components, request flow, repository layout
- [Getting Started](Getting-Started): local development with Docker Compose
- [Configuration](Configuration): environment variables and runtime settings

**Backend**
- [Data Model](Data-Model): tables, relationships, migrations
- [Money and Ledger](Money-and-Ledger): balances, purchases, payments, undo windows, fiscal periods, the ledger
- [Reports and Exports](Reports-and-Exports): admin reports and CSV exports
- [API Reference](API-Reference): every HTTP endpoint
- [Authentication and Roles](Authentication-and-Roles): Telegram login, approval, admin rights

**Features**
- [Members Lifecycle](Members-Lifecycle): registration to deletion
- [Rewards](Rewards): one-off and recurring balance rewards
- [Slot Machine](Slot-Machine): the optional game
- [Messaging and Newsletters](Messaging-and-Newsletters): bot messages, templates, newsletters
- [Audit Log](Audit-Log): who changed what
- [Scheduled Jobs](Scheduled-Jobs): background work

**Frontend**
- [Frontend](Frontend): pages, API client, UI kit, Telegram integration

**Operations**
- [Testing](Testing): backend tests, linting, frontend checks
- [CI/CD and Releases](CI-CD-and-Releases): workflows, release process
- [Deployment](Deployment): production setup
- [Contributing](Contributing): branching, PRs, conventions, docs

## License

[PolyForm Noncommercial License 1.0.0](https://github.com/jerealeksanteri/skilta-piikki/blob/main/LICENSE): free for non-commercial use. Commercial use needs the author's permission.
