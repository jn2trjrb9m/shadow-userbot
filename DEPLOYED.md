# Deployed — Render (free tier)

| Cheez | Value |
|---|---|
| Service | `shadow-userbot` |
| URL | https://shadow-userbot-0q3s.onrender.com |
| Health | https://shadow-userbot-0q3s.onrender.com/health |
| Dashboard | https://dashboard.render.com/web/srv-dce2l3dg1s2s73ber12g |
| Repo | https://github.com/jn2trjrb9m/shadow-userbot (public) |
| Region / Plan | Singapore / Free |
| Build | `pip install --no-cache-dir -r requirements.txt` |
| Start | `python bot.py` |
| Env vars | koi zaroori nahi (token file ke andar) |

## UptimeRobot (free tier ko jaga rakhne ke liye)
Add New Monitor → **HTTP(s)** → URL: `https://shadow-userbot-0q3s.onrender.com/health`
→ Interval **5 minutes**.

## Update karna
```bash
cd render-deploy
# bot.py edit karo, phir:
git add -A && git commit -m "update" && git push
```
Render auto-deploy karega (`autoDeploy: yes`).

## Note
Free tier 15 min idle par sota hai — UptimeRobot ping se jagi rehti hai.
`settings.json` ephemeral hai (redeploy par prefix/admin/muted list reset).
