# AJUSTES PENDIENTES — asesoria.vinaga.net

> Documento operativo para decidir:
> **¿Dejamos asesoria.vinaga.net por separado y la mejoramos, o la fusionamos con `panel-vinaga`?**
>
> Cada ítem tiene: prioridad · esfuerzo · si requiere la fusión con panel o no.
> Última actualización: 2026-05-12.

---

## 🧮 Cómo leer este documento

- **Prioridad:** 🔴 alta · 🟡 media · 🟢 baja
- **Esfuerzo:** S (<1 día) · M (1-3 días) · L (1-2 semanas)
- **Dónde:** `[ASES]` se arregla solo en asesoria · `[PANEL]` requiere o se aprovecha de la fusión con panel-vinaga

---

## 1. BUGS CONFIRMADOS HOY (audit 12-may-2026)

### B1 · `console.log('[VINAGA] script loaded')` se imprime 8 veces 🔴 · S · `[ASES]`
- El código tiene 1 sola ocurrencia (línea 1536) pero la consola muestra 8.
- Indica que ese bloque está siendo evaluado 8 veces — probable script duplicado o handler re-bindeado.
- **Impacto:** todo lo que está en ese bloque corre 8 veces (handlers, listeners, init). Bug raro y caro.
- **Fix:** localizar por qué se ejecuta varias veces. Puede ser HMR fantasma, o un `<script>` referenciado por error en múltiples lugares.

### B2 · `window.state = {}` declarado en 9 lugares 🟡 · M · `[ASES]` o `[PANEL]`
- 9 declaraciones con guard `if(!window.state) window.state={};`
- Síntoma de inicialización caótica. Cada feature nueva agrega su propio guard.
- **Fix corto:** consolidar a 1 init al top del JS principal.
- **Fix correcto (fusión):** en Next.js esto desaparece — el state vive en Zustand o Context.

### B3 · `s4Cotizar` borra el carrito al cerrar 🟡 · S · `[ASES]`
- Línea 1494: `localStorage.removeItem('vinaga_state')` antes de `window.open(...)`.
- Si el cliente vuelve atrás después de mandar el WA, pierde su outfit.
- **Fix:** comentar esa línea (ya hay limpieza natural al volver a s0).

### B4 · 27 videos cargan en el home sin lazy load 🔴 · M · `[ASES]`
- ~66 MB en primera visita mobile.
- Lighthouse va a marcar esto en rojo y el cliente abandona en 3G.
- **Fix corto:** `<video loading="lazy" preload="none" poster="...">` + un IntersectionObserver que dispara `play()` solo cuando entra a viewport.
- **Fix correcto:** thumbnail estático de cada video como poster, video solo arranca al tap.

### B5 · 3 herramientas de analytics simultáneas 🔴 · S · DECISIÓN · `[ASES]` o `[PANEL]`
- Google Analytics GA4 `G-5LT4WKSFE2`
- Meta Pixel `433829739358488`
- Umami (`cloud.umami.is/script.js`) ← no estaba documentado, sorpresa del audit
- **Datos divididos · imposible saber a cuál creer · triple peso de scripts en mobile.**
- **Acción:** decidir UNA. Recomendado **GA4** (gratis, completo, Looker Studio). Mantener Meta Pixel solo para ads conversion API.
- **Decisión bloqueante** antes de hacer cualquier funnel real.

### B6 · Google Fonts bloquean render 🟡 · S · `[ASES]`
- `Cormorant Garamond` + `Jost` cargan síncronos.
- **Fix:** `font-display: swap` + `preconnect` a `fonts.gstatic.com` + autohospedar woff2.

---

## 2. PROBLEMAS ESTRUCTURALES (no son bugs pero limitan crecer)

### S1 · 193 productos hardcodeados en JS 🔴 · L · `[PANEL]`
- Cambiar el precio de un blazer = editar 167 KB de HTML.
- Paula/Javier no pueden tocar nada.
- **Solución obvia:** mover a Supabase (tabla `productos` administrada desde el panel).

### S2 · Fotos en imgbb 🟡 · M · `[ASES]` o `[PANEL]`
- imgbb es gratis y frágil. Si revocan links, app rota.
- **Solución:** Cloudinary (free tier 25 GB) o Bunny CDN ($0.01/GB).

### S3 · HTML monolítico de 167 KB 🔴 · L · `[PANEL]`
- 20 bloques `<script>` sueltos.
- 50+ funciones globales sin namespace.
- **Solución única real:** reescribir como app Next.js dentro del repo `panel-vinaga` (ver HANDOFF §10).

### S4 · Sin staging environment 🟡 · M · `[PANEL]`
- Todo cambio va directo a prod.
- Mitigación actual: backups manuales `index.backup.*.html`.
- **Solución:** con Next.js + Coolify, tener `staging.asesoria.vinaga.net` con cada PR.

### S5 · Sin persistencia entre sesiones 🟢 · M · `[PANEL]`
- Cliente arma outfit, cierra el navegador, vuelve → empieza de cero.
- `localStorage` se usa pero se borra en `s4Cotizar` (ver B3).
- **Solución:** persistir en Supabase asociado a fingerprint o cookie.

---

## 3. INTEGRACIONES PENDIENTES

### I1 · Lead en CRM automático 🔴 · M · `[PANEL]`
- Hoy: cliente abre WA con `#VINAGA-APP` → n8n detecta → Kommo. Funciona pero depende del cliente apretar enviar.
- **Mejora:** server action al completar s6 crea lead en Supabase + dispara webhook a Kommo **antes** de que el cliente abra WA. Si no manda WA, igual queda el lead.

### I2 · Inventario en tiempo real 🟡 · L · `[PANEL]`
- Hoy: la app dice "disponible" siempre.
- **Mejora:** consultar stock real del panel → mostrar "Disponible inmediata" vs "Sobre medida 15 días".

### I3 · Continuidad asesoría → medidas 🟡 · L · `[PANEL]`
- Hoy: cliente que completó asesoría no tiene puente al módulo de medidas.
- **Mejora:** botón "Continuar a tomar medidas" en s6 que crea el perfil y abre `/medidas`.

### I4 · Personalización por UTM 🟢 · M · `[ASES]` o `[PANEL]`
- Hoy: todos arrancan en s0 splash.
- **Mejora:** `?utm_campaign=trajes_grado` → arranca directo en s3 ocasión grado.

---

## 4. DECISIÓN: SEPARADA vs FUSIONADA

### Opción A — Mantener `asesoria.vinaga.net` separada y mejorarla

**Hacer:**
- B1, B3, B4, B5, B6 (todos los `[ASES]`)
- Migrar productos a un Google Sheet leído por GViz API (ya tenías esto en v1/v2)
- Migrar fotos a Cloudinary

**No hacer:** S1, S3, I1, I2, I3

**Pros:** menor riesgo · cambio en producción gradual · no toca panel
**Contras:** sigue siendo monolito · sigues editando HTML · Paula/Javier siguen sin poder tocar nada · funnel asesoría↔panel sigue desconectado

**Esfuerzo total:** ~1 semana de fixes técnicos.

### Opción B — Fusionar dentro de `panel-vinaga` (RECOMENDADA)

**Hacer:**
- Fase A: catálogo en Supabase (1-2 semanas) — sin tocar asesoría live
- Fase B: recrear pantallas s0-s6 en Next.js dentro de `panel-vinaga/app/(public)/` (2-3 semanas)
- Fase C: switchover de DNS (1 día)
- Aplicar B3, B4, B5 en la versión nueva
- B1, B2, S3 desaparecen solos (no existen en Next.js)

**Pros:** una sola codebase · catálogo unificado · panel administra todo · funnel completo medible · escalable real
**Contras:** 4-6 semanas de trabajo · necesita disciplina para no tocar el monolito durante la migración

**Esfuerzo total:** ~4-6 semanas, pero queda escalable para 3-5 años.

### Mi recomendación clara

**B**, con esta secuencia mínima de mientras tanto:

1. **Esta semana** (en el monolito, sin riesgo):
   - 🔴 B5 — DECIDIR analytics (probablemente quitar Umami y dejar solo GA4 + Meta Pixel para ads)
   - 🔴 B4 — lazy load de videos
   - 🟡 B3 — quitar `removeItem` que borra el carrito

2. **Las siguientes 4-6 semanas** (en `panel-vinaga`, sin tocar el monolito):
   - Fase A: tabla `productos` en Supabase + módulo `/inventario` en el panel
   - Fase B: recrear asesoría en Next.js

3. **Día del switchover:**
   - Apunta DNS al deploy nuevo
   - Apaga container `asesoria-vinaga`
   - Backup en VPS por 30 días por si toca rollback

---

## 5. Lo que se gana en `panel-vinaga` con la fusión

| Capacidad | Hoy en asesoría | Con fusión en panel |
|---|---|---|
| Cambiar precio de un producto | Editar 167 KB de HTML | UI del panel, 1 click |
| Ver leads que entraron por la app | Solo si llegan a WA y mandan mensaje | Lead grabado al completar s6, vea WA o no |
| Stock real | "Disponible" siempre | Consulta `inventario` table |
| Métricas de funnel s0→s6 | 3 herramientas, datos divididos | 1 dashboard, una verdad |
| Continuidad a medidas | Manual por WhatsApp | Botón "Continuar a medidas" en s6 |
| A/B testing | Imposible | Trivial con feature flags |
| Quién puede editar | Solo Cris con SSH | Paula/Javier con su PIN |

---

## 6. Próxima acción concreta

> Decide UNA de estas dos cosas, y arrancamos esta semana:
>
> **(a)** "Vamos por Opción B (fusión)" → mando a la otra instancia a empezar Fase A: tabla productos en Supabase
>
> **(b)** "Quiero ver más fixes inmediatos en el monolito primero" → aplico B3, B4, B5, B6 esta semana y después decidimos
