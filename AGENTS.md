# AGENTS.md — ctg-psicologia-next

Contexto breve y determinista para agentes que trabajen en este repositorio.

## Stack
- Tipo detectado por auditoría: next
- Dependencias clave: next, react, typescript, tailwindcss
- Ecosistemas: npm, github-actions

## Comandos
- `npm run build` — next build --webpack && node -e "require('fs').cpSync('.next/static','.next/standalone/.next/static',{recursive:true}); if(require('fs').existsSync('public')) require('fs').cpSync('public','.next/standalone/public',{recursive:true});"
- `npm run check` — tsc --noEmit
- `npm run dev` — next dev --webpack
- `npm run lint` — node scripts/lint.mjs
- `npm run start` — node .next/standalone/server.js
- `npm run test` — node --test

## Reglas para agentes
- No reescribir historia ni hacer force-push.
- No tocar assets de audio, vídeo, letras, prompts ni composiciones.
- Cambios pequeños y verificables; ejecutar lint/test si existen.
- No commitear secretos ni ficheros `.env`.
