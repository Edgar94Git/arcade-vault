# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Proyecto

Arcade Vault es una plataforma para jugar online y competir por la mayor cantidad de puntos. Por ahora el repositorio es el scaffold recién generado por `create-next-app` (solo `app/layout.tsx`, `app/page.tsx` y `app/globals.css`), así que casi toda la aplicación está por construir.

El desarrollo sigue **Spec-Driven Design** (`/spec` → `/spec-impl`) con las buenas prácticas del conjunto de skills `Klerith/fernando-skills` (`npx skills@latest add Klerith/fernando-skills`). Para funcionalidades no triviales, escribe o actualiza la spec antes de implementar.

## Comandos

```bash
npm run dev       # next dev (Turbopack)
npm run build     # next build
npm run start     # sirve el build de producción
npm run lint      # eslint (config plana: next core-web-vitals + typescript)
npx tsc --noEmit  # comprobación de tipos
```

Todavía no hay ningún runner de tests configurado.

## Stack y configuración no evidente

- **Next.js 16.5 (App Router) + React 19.3 + TypeScript (strict)**. Esta versión de Next.js trae cambios incompatibles con versiones anteriores: consulta `node_modules/next/dist/docs/` (`app/`, `architecture/`, `messages/`) antes de usar cualquier API de Next.js (ver AGENTS.md).
- `next.config.ts` activa `cacheComponents` y `partialPrefetching`, por lo que el caché y el renderizado siguen el modelo de Cache Components (`"use cache"`, datos dinámicos dentro de `<Suspense>`). Lee la documentación de ambos antes de escribir código de obtención de datos.
- `experimental.agentFeedback` está activado y `next dev` regenera los bloques de AGENTS.md. Haz commit de AGENTS.md junto con tus cambios en vez de revertirlo.
- **Tailwind CSS v4** se carga mediante la regla del loader `@tailwindcss/turbopack` para `*.css` en `next.config.ts` (no hay configuración de PostCSS ni `tailwind.config`). Los tokens del tema se declaran con `@theme inline` en `app/globals.css`.
- Las props de las rutas usan los tipos globales generados (por ejemplo `LayoutProps<"/">`, `PageProps<...>`) en lugar de interfaces escritas a mano.
- Alias de rutas: `@/*` apunta a la raíz del repositorio.
