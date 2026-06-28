# Hermes Gateway — Render Deployment

## One-Click Deploy

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/NousResearch/hermes-agent)

## Manual Deploy Steps

### 1. Create a GitHub repo
```bash
cd render-deploy
git init
git add .
git commit -m "Hermes Gateway for Render"
git remote add origin https://github.com/YOUR_USERNAME/hermes-gateway.git
git push -u origin main
```

### 2. Connect to Render
1. Go to https://dashboard.render.com
2. Click **New + → Web Service**
3. Connect your GitHub repo
4. Render auto-detects `render.yaml`

### 3. Set Secrets in Render Dashboard
Go to your service → Environment → Add:

| Key | Value |
|-----|-------|
| `TELEGRAM_BOT_TOKEN` | Your bot token from @BotFather |
| `OPENROUTER_API_KEY` | Your OpenRouter key |
| `TELEGRAM_HOME_CHANNEL` | `1859839476` |
| `TELEGRAM_WEBHOOK_URL` | `https://YOUR-SERVICE.onrender.com/telegram` |

### 4. Deploy!
Click **Create Web Service** — done!

## After Deploy
- Gateway URL: `https://YOUR-SERVICE.onrender.com`
- Telegram webhook auto-configured
- Always-on (no sleep on starter plan)
