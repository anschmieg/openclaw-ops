# openclaw-ops

Minimal operations repo for running OpenClaw with Docker Compose.

## Why this repo exists

This repo is intentionally **compose-only** so deployment state stays separate from product code.
Use upstream `openclaw/openclaw` for source development.

## Quick start

```bash
cp .env.example .env
mkdir -p state/config state/workspace
# set OPENCLAW_GATEWAY_TOKEN (and TELEGRAM_BOT_TOKEN if needed)
docker compose up -d
```

Check logs:

```bash
docker compose logs -f openclaw-gateway
```

Run CLI commands:

```bash
docker compose run --rm openclaw-cli status
```

## Security notes

- Never commit `.env`.
- Rotate `OPENCLAW_GATEWAY_TOKEN` and channel bot tokens regularly.
- Keep host-mounted `state/` directory permissions restricted.
