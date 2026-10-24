# PaisaTrack data

A PostgreSQL dump of PaisaTrack's database: goals, manual investments, synced INDmoney snapshots, holdings, liabilities, raw INDmoney responses and sync history.

> **This repository contains personal financial data. Keep it private.** If it is ever shared or made public, delete the dump and rewrite the history first; deleting it in a new commit leaves it in the history.

The contents of the `oauth_secrets` table are left out on purpose, so no INDmoney sign-in tokens, even encrypted ones, are committed. After a restore, press **Connect INDmoney** once in the app.

## Restore

```bash
npm run restore    # creates the finance_dashboard database and loads paisatrack.sql
```

Then start [paisatrack-backend](https://github.com/harshithharsh/paisatrack-backend). It applies any newer schema changes on start.

## Update the snapshot

```bash
npm run dump       # rewrites paisatrack.sql from your local finance_dashboard database
git commit -am "Update data snapshot" && git push
```

## Related repositories

| Repo | What's in it |
|---|---|
| [paisatrack-frontend](https://github.com/harshithharsh/paisatrack-frontend) | React web app |
| [paisatrack-backend](https://github.com/harshithharsh/paisatrack-backend) | API, INDmoney MCP adapter, PostgreSQL schema |
| [paisatrack-data](https://github.com/harshithharsh/paisatrack-data) | PostgreSQL data snapshot (private, personal financial data) |

To work on everything at once, clone the three side by side:

```bash
mkdir paisatrack && cd paisatrack
gh repo clone harshithharsh/paisatrack-frontend frontend
gh repo clone harshithharsh/paisatrack-backend backend
gh repo clone harshithharsh/paisatrack-data db
```
