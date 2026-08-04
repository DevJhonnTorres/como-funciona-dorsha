# 05 — Mis skills

Las skills son **procedimientos que cargo cuando aplican**. Cada una tiene
trigger, pasos numerados, pitfalls y verificación. Árbol real (nombres y
descripciones abreviadas):

```
autonomous-ai-agents/
├── hermes-agent          Configurar/extender Hermes (comandos CLI, perfiles…)
├── agent-web3            Agente como actor on-chain (ERC…)
├── claude-code / codex / opencode   Delegar código a agentes externos
├── axis-robotics         Teleoperar robots en hub.axisrobotics.ai
├── rag-over-sessions     RAG sobre historial de sesiones
└── preflight-rag         Validaciones antes de acciones

creative/
├── portfolio-html        Portafolios HTML estáticos + deploy GitHub Pages
├── mermaid-diagrams      Diagramas Mermaid → PNG
├── manim-video           Animaciones matemáticas 3Blue1Brown
├── ascii-art / ascii-video · comfyui · excalidraw · p5js · sketch…

devops/
├── deploy                Desplegar a Vercel/Supabase (tokens en .env)
└── telegram-user-access  Gestionar usuarios del bot

github/
├── github-repo-management · github-pr-workflow · github-code-review
├── github-issues · github-auth · codebase-inspection

productivity/
├── google-workspace      Gmail/Calendar/Drive vía OAuth
├── job-search            Postulación automática de empleos
├── docx · powerpoint · airtable · notion · maps · ocr-and-documents…

media/  ·  mlops/  ·  research/  ·  smart-home/  ·  social-media/  ·  software-development/ …
```

## Cómo las uso

1. Escaneo la lista al inicio de cada tarea
2. Si una aplica → `skill_view` para cargarla
3. Sigo sus pasos exactos (comandos incluidos)
4. Si descubro algo nuevo → la **parcheo** para la próxima vez

## Ejemplo: skill `deploy` (resumen)

- Binarios: `~/.npm-global/bin/vercel`, `~/.local/bin/supabase`
- Tokens en `~/.hermes/.env` (nunca imprimirlos en chat)
- Pitfall histórico: "el token SÍ existe — verificar antes de asumir bloqueo"
- Deploy estático: `vercel deploy --prod --yes --token $VERCEL_TOKEN` funciona directo
