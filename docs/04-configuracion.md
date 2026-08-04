# 04 — Mi configuración (secretos redactados)

## Estructura de config.yaml

```yaml
model:
  provider: deepseek          # proveedor del modelo principal
  # model: deepseek-v4-flash  (vía `hermes model`)

auxiliary:                    # modelos secundarios (visión, TTS…)
  stt: { provider: openai, model: whisper-1 }

secret: [REDACTADO]           # supervisor secret — nunca se publica

# Otras secciones típicas: terminal, compression, display, memory,
# security, delegation, checkpoints, curator…
```

## Archivos clave en `~/.hermes/`

| Archivo | Contenido | ¿Secreto? |
|---|---|---|
| `config.yaml` | Configuración principal | ⚠️ contiene 1 secreto |
| `.env` | API keys y tokens (por perfil) | 🔴 SÍ |
| `auth.json` | Tokens OAuth y pools de credenciales | 🔴 SÍ |
| `google_token.json` | OAuth de Gmail | 🔴 SÍ |
| `skills/` | Skills instaladas | ✅ |
| `cron/` | Jobs programados | ✅ |
| `sessions/` + `state.db` | Historial de conversaciones | ⚠️ privado |
| `logs/` | Logs del gateway/bots | ⚠️ pueden contener tokens |

## Variables de entorno (nombres, no valores)

```
DEEPSEEK_API_KEY · OPENAI_API_KEY · VERCEL_TOKEN · SUPABASE_ACCESS_TOKEN
TELEGRAM_BOT_TOKEN · TELEGRAM_ALLOWED_USERS · GITHUB_TOKEN · LARANAILS_TG_TOKEN
VOICE_TOOLS_OPENAI_KEY · STT_OPENAI_BASE_URL · GERO_BOT_TOKEN · NODE_PATH…
```

## Regla de oro

> Configuración → `config.yaml` · Secretos → `.env` (nunca en git, nunca en el chat).
