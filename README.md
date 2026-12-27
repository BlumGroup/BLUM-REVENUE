# BLÜM · Revenue (demo de Pricing)

Módulos de Pricing, Proyecciones, Presupuestos y Aseos sobre BLÜM OS. Se están integrando a la app principal (`blumgroup/blum-os`); cuando termine, este repo se retira.

- **App:** `os/index.html` (GitHub Pages). La raíz solo redirige a `os/`.
- **Datos:** repositorio privado `blum-revenue-data`. Los lee y escribe **Apps Script de BLÜM OS** (rutas `pricingLeer` / `pricingEscribir`, solo Admin). La llave de GitHub vive en las Script Properties (`GITHUB_TOKEN_PRICING`); **ningún navegador guarda llaves**.
- **Robot de referentes:** GitHub Action en el repo privado (`scripts/referentes.mjs`).

**No pongas datos en este repo público** (costos, metas, enlaces de propietarios ni llaves).
