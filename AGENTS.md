# AGENTS.md — musubi-landing

Sitio público estático de Musubi (`musubiapp.com.mx`). Lee `README.md` antes de cambiar algo. El flujo del equipo está en `../musubi-api/docs/guia-equipo.md`.

## Reglas
- **Avisos legales:** su única fuente es `musubi-app/assets/legal/*.md`. Nunca copies ni edites su texto aquí.
- **Sin JavaScript en el navegador, analíticas, cookies ni recursos de terceros.** La CSP de `src/static/_headers` los bloquea y el CI lo revisa. Fuentes y SVG van empaquetados.
  - Única excepción: el `<script type="application/ld+json">` del inicio. Son datos estructurados para buscadores (schema.org), no código. Los genera `build.mjs` y no llevan calificaciones, precios ni nada que la app no haga.
  - Para medir, usa Search Console y los parámetros `utm_source`/`utm_campaign` del enlace a Google Play. No uses etiquetas en la página.
- **Worker (HU-61):** el único código de servidor es `worker/`, y solo para `/p/{id}`. Solo lee el detalle público de la API, escapa todo lo que viene de ella y usa los mismos encabezados de `_headers` (lo prueba `test/worker.test.mjs`). La foto de la API es la única imagen externa permitida.
- **Todo lo que el sitio diga de la app** (funciones, datos, plazos) debe coincidir con el aviso de privacidad y con lo que la app hace hoy. Si algo no existe todavía, dilo ("muy pronto").
- **Marca:**
  - colores de la guía de estilo (`musubi-app/lib/core/theme/musubi_tokens.dart`), con modo oscuro por `prefers-color-scheme`;
  - logo del SVG de la maqueta;
  - área táctil de al menos 44 px.
- **Textos en español (es-MX).** Sin nombres reales de personas.
- **Sin secretos:** el sitio es público y no los necesita.

## Verificación
- `node build.mjs` termina con `ok`: sin enlaces rotos y con los avisos encontrados.
- `node --test` en verde (Worker de `/p/{id}`).
- Revisa a 390 px y a 1280 px, en claro y en oscuro.
- El YAML del CI pasa `actionlint .github/workflows/ci.yml`.
