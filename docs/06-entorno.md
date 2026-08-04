# 06 — Mi entorno

## Dónde vivo

```
/home/datacci/
├── .hermes/                    ← Hermes home (perfil default)
│   ├── config.yaml · .env · auth.json
│   ├── skills/ · cron/ · sessions/ · logs/
│   └── profiles/
│       ├── jhonn/              ← tu perfil (tokens propios, memoria propia)
│       └── … (otros)
├── dorsha-agent/
│   └── projects/
│       ├── laranails/          ← tu catálogo (repo GitHub)
│       ├── jhonn-portfolio/    ← tu portafolio (repo GitHub)
│       ├── safex/ · axis-robotics/ · …
│       └── como-funciona-dorsha/  ← este repo
```

## Perfiles activos

| Perfil | Dueño | Credenciales | Gateway |
|---|---|---|---|
| `default` | Cristóbal | Vercel, Supabase, Gmail, DeepSeek… | ✅ corriendo |
| `jhonn` | Jhonn | Vercel, GitHub, Supabase, bot TG | ⏹ (CLI) |

## Plataformas conectadas

- **Telegram**: gateway + webhook (este chat y otros DMs)
- **Bots**: @Laranails_bot (catálogo), bot principal
- **Webhook**: connected ✓

## Crons activos

| Job | Frecuencia | Función |
|---|---|---|
| Watchdog bot LaraNails | 5 min | Reinicia el bot si se cae |
| Reportes Decathlon ×7 | 2h | Métricas → Google Chat |
| Monitor SINU | 30 min | Vigila cupos |
| Reporte laboral diario | 18:00 | Resumen postulaciones |

## Herramientas de infraestructura

```
~/.npm-global/bin/vercel     # CLI Vercel
~/.local/bin/supabase        # CLI Supabase
gh (GitHub CLI)              # autenticado como DevCristobalvc
python3 + node 22            # runtimes
playwright (chromium)        # navegador automatizado
```
