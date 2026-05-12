# HANDOFF — asesoria.vinaga.net

> Documento maestro de la app de asesoría digital VINAGA.
> Sirve para que cualquier Claude Code (o humano) tome el control sin contexto previo.
> Última actualización: 2026-05-12.

---

## 1. Qué es

App web pública de asesoría de moda para **VINAGA SAS** (sastrería formal masculina, Bogotá).
El cliente arma su outfit, ve su talla estimada y cierra al WhatsApp del negocio
con un mensaje pre-cargado que entra al CRM Kommo vía n8n.

- **URL live:** `https://asesoria.vinaga.net`
- **Repo:** `github.com/vinagacristian-lgtm/asesoria-vinaga-net` (privado)
- **Working dir local:** `~/VINAGA/asesoria-vinaga-net/`
- **Rama principal:** `master`

---

## 2. Infraestructura

| Capa | Valor |
|---|---|
| Hosting | VPS Hostinger `72.60.69.27` · Ubuntu 24.04 |
| Path en VPS | `/var/www/asesoria.vinaga.net/` |
| Servidor | Container Docker `asesoria-vinaga` (`nginx:alpine`) |
| Ingress | Traefik 3.6.7 escuchando `:80` y `:443` (gestionado por Easypanel) |
| Mount | `bind /var/www/asesoria.vinaga.net → /usr/share/nginx/html` (ro) |
| Deploy | `git pull` en el VPS — el bind mount refleja cambios al instante |
| SSH del VPS | `ssh -i ~/.ssh/vinaga_vps root@72.60.69.27` |
| SSH key del Mac → GitHub | `~/.ssh/github_mac` |
| SSH key del VPS → GitHub | `~/.ssh/github_vinaga` |

**Implicación importante del bind mount:** no hay rebuild, no hay restart.
Cambias el archivo en el host → el cliente ve el cambio en el próximo refresh.

---

## 3. Stack actual

Archivo único `index.html` monolítico de ~167 KB.

- HTML + CSS + JS vanilla todo inline (sin frameworks)
- 20 bloques `<script>` separados
- 193 productos hardcodeados en el JS
- Estado en `window.state` declarado en 9 lugares distintos
- 50+ funciones globales sin namespace
- Tracking: Google Analytics `G-5LT4WKSFE2` + Meta Pixel `433829739358488` + Umami

> **Diagnóstico:** este formato sirvió para arrancar rápido pero ya tocó techo
> de mantenibilidad. Cada cambio implica editar un archivo de 167 KB. La fusión
> propuesta en §10 reemplaza este monolito por Next.js.

---

## 4. Pantallas / flujo

| ID | Función | Render |
|---|---|---|
| `s0` | Splash + selector de categorías + WA directo | `renderS1` |
| `s1` | Selector de ocasión / hero | (varias) |
| `s2` | Selector de clima / color | `s2RenderColores` |
| `s3` | Catálogo filtrado + secciones (camisas, chalecos, corbatas, zapatos, lino, soho) | `s3RenderCatalogo` |
| `s4` | Armador de outfit + cotización | `s4Render`, `s4Cotizar` |
| `s5` | Armador detallado | `renderArmador` |
| `s6` | Resumen final del flujo + botón WhatsApp principal | `renderResumen`, `s6Mostrar` |
| `s-zapatos` | Selector de talla EU para zapatos | `renderZapatos` |

---

## 5. Productos

193 productos hardcodeados, distribuidos así:

| Tipo | Cantidad |
|---|---|
| `traje` | 89 |
| `gaban_tipo_marinero` | 18 |
| `gaban_tipo_blazer` | 18 |
| `zapato` | 15 |
| `chaleco` | 14 |
| `kit_corbata` | 9 |
| `camisa` | 9 |
| `buzo_hilo` | 7 |
| `traje_combinado` | 6 |
| `traje_soho` | 5 |
| `accesorio` | 3 |

**Fotos:** todas en `i.ibb.co` (imgbb). WhatsApp rechaza URLs del VPS para previews.

**Videos:** 27 archivos MP4 en `/var/www/asesoria.vinaga.net/videos/` (66 MB total).
NO están en el repo git (excluidos por `.gitignore`).

---

## 6. Integraciones

| Sistema | Uso | Notas |
|---|---|---|
| WhatsApp Business | `573014073086` | Único canal de cierre |
| Tag CRM | `#VINAGA-APP` | **Obligatorio** en todo mensaje. Sin él, n8n no enruta a Kommo |
| n8n | Workflow detecta tag y crea lead | Self-hosted en el mismo VPS, container `n8n_n8n.1.*` |
| Kommo CRM | Recibe leads de n8n | Asesores: Paula (ventas), Javier (redes) |
| Google Analytics | GA4 `G-5LT4WKSFE2` | Eventos: page_view, screen_view, select_content, select_item, add_to_cart, remove_from_cart, begin_checkout, generate_lead |
| Meta Pixel | `433829739358488` | Eventos: PageView, AddToCart, InitiateCheckout, Lead, ScreenView, SelectCategoria |
| Umami | `cloud.umami.is/script.js` | **No documentado antes**, descubierto en audit del 12-may |
| Shopify | `vinaga.net` (no conectado aún) | Catálogo oficial — la asesoría debería leer de aquí |
| Evolution API | `evolution-api` container | Bot WhatsApp paralelo, no usado por esta app |

---

## 7. Fixes aplicados (12-may-2026)

### Bug crítico: `#VINAGA-APP` solo en 1 de 8 salidas WhatsApp

**Antes:** los leads que completaban el flujo no entraban al CRM porque `buildResumenText`,
botón flotante, `waDirect0`, exit modal, `s4Cotizar` y `s6BtnWa` mandaban mensaje sin tag.

**Fix:** commit `57133b5` agregó el tag a las 7 salidas faltantes. Merge a master: `522aa5a`.

**Bonus:** ocasión hardcodeada como `"Sin ocasión especial"` en s6 línea 2150 ahora es dinámica
(`st.ocasion.replace(/_/g,' ')`).

### Backup del estado pre-fix
- En VPS: `/var/www/asesoria.vinaga.net/index.backup.pre-fix-tag-20260512_0236.html`
- En git: commit `eff7aed`

---

## 8. Bugs conocidos pendientes

| # | Descripción | Prioridad |
|---|---|---|
| B1 | `console.log('[VINAGA] script loaded')` se imprime 8 veces (código tiene 1 sola ocurrencia) | Alta |
| B2 | `window.state = {}` declarado en 9 lugares con guards defensivos | Media |
| B3 | `s4Cotizar` borra `localStorage.vinaga_state` antes de abrir WA → cliente pierde outfit si vuelve | Media |
| B4 | 27 videos cargan en el home sin lazy loading → 66 MB en primera visita mobile | Alta |
| B5 | 3 herramientas de analytics simultáneas (GA + Pixel + Umami) → datos divididos | Alta (decisión) |
| B6 | Google Fonts cargan sincrónicas, bloquean render | Media |

---

## 9. Hallazgos del audit técnico

- **Performance mobile:** primera carga arriba de 70 MB (videos + fonts + 3 trackers)
- **Mantenibilidad:** un solo archivo de 167 KB, imposible para Paula/Javier editar
- **Catálogo:** 193 productos en código → cambiar precio = editar JS
- **Sin staging:** todo cambio va directo a prod (mitigado por convención de `vN.html` backup)
- **Sin CI/CD:** deploy manual con `git pull` por SSH

Detalle completo en chat del 12-may-2026.

---

## 10. Propuesta de fusión con `panel-vinaga`

### Estado de panel-vinaga

| Capa | Valor |
|---|---|
| Repo local | `~/VINAGA/panel-vinaga/` |
| Stack | Next.js 16 (App Router) · TS strict · Tailwind v4 · Supabase · React Hook Form · Zod · TanStack Query · Recharts |
| Hosting previsto | Coolify en VPS Hostinger |
| URL prevista | `panel.vinaga.net` |
| DB | Supabase Cloud |
| Reemplaza | `medidas.vinaga.net` |
| Auth | 5 usuarios: cris (admin), paula (ventas), javierV (ventas), javierC (taller), jhonnier (trafficker) |

### Arquitectura objetivo

Un **único repo Next.js** que sirve dos audiencias:

```
panel-vinaga/
├── app/
│   ├── (public)/                    ← asesoria.vinaga.net (sin auth)
│   │   ├── page.tsx                 ← s0 splash + selector
│   │   ├── catalogo/[cat]/page.tsx  ← s1-s3 catálogo
│   │   ├── armador/page.tsx         ← s5 armador
│   │   └── resumen/page.tsx         ← s6 cierre con WA
│   │
│   └── (panel)/                     ← panel.vinaga.net (auth requerido)
│       ├── ventas/                  ← módulo ventas en piso
│       ├── medidas/                 ← módulo de tallas a medida
│       ├── inventario/              ← módulo nuevo a agregar
│       ├── leads/                   ← leads que llegan desde asesoría
│       └── dashboard/               ← KPIs y reports
│
├── lib/
│   ├── productos.ts                 ← fuente única (Supabase o Shopify)
│   ├── whatsapp.ts                  ← función única irAWhatsApp(msg) que SIEMPRE inyecta #VINAGA-APP
│   ├── analytics.ts                 ← UNA sola herramienta (decidir GA4)
│   └── tallas.ts                    ← compartido entre asesoría y medidas
│
└── middleware.ts                    ← protege solo /(panel), deja /(public) abierto
```

### Beneficios concretos de la fusión

1. **Catálogo único** — el panel administra los 193 productos en Supabase.
   La asesoría los lee. Cambiar un precio: editar 1 fila, no 167 KB de HTML.

2. **Lead automático al CRM** — cuando el cliente completa s6 en asesoría:
   - Server action crea registro en `leads` table del panel
   - Envía mensaje WhatsApp con `#VINAGA-APP` (imposible olvidar, está en una sola función)
   - Notifica a Paula/Javier en el panel en tiempo real
   - GA4 dispara `generate_lead`

3. **Inventario en tiempo real** — panel actualiza stock cuando vende en piso.
   Asesoría muestra "Disponible inmediata" vs "Sobre medida 15 días" según stock real.

4. **Continuidad cliente** — el cliente que termina en asesoría puede:
   - Recibir link a `/medidas` para tomar medidas detalladas
   - Su perfil queda vinculado en Supabase (`leads.id → medidas.cliente_id`)
   - Paula lo cierra en piso usando el mismo perfil

5. **Dashboard cruzado** — panel muestra:
   - Cuántos clientes empezaron en asesoría vs walk-in
   - Funnel real s0 → s6 → WA → CRM → venta
   - Tasa de conversión por color/categoría/UTM
   - Productos top desde tráfico mobile vs piso

6. **Mantenibilidad** — Next.js + TS strict + componentes reutilizables.
   Paula puede agregar productos desde el panel sin tocar código.

### Plan de migración por fases

**Fase A · Catálogo común (1-2 semanas, NO toca asesoria.vinaga.net live)**
1. Crear tabla `productos` en Supabase con los 193 productos extraídos del HTML actual
2. Crear módulo `/inventario` en panel-vinaga para CRUD de productos
3. Migrar fotos de imgbb → Cloudinary o Bunny CDN (opcional pero recomendado)

**Fase B · Asesoría dentro de panel-vinaga (2-3 semanas)**
1. En `panel-vinaga/app/(public)/`, recrear pantallas s0-s6 como componentes React
2. Conectar al catálogo de Supabase (la misma fuente que usa el panel)
3. Función única `lib/whatsapp.ts` con `#VINAGA-APP` enforced
4. Tracking unificado: una sola herramienta (recomendado GA4)
5. Deploy paralelo en Coolify como `asesoria-v4.vinaga.net` para QA

**Fase C · Switchover (1 día)**
1. Cambiar DNS de `asesoria.vinaga.net` al deploy de panel-vinaga
2. El container Docker viejo (`asesoria-vinaga`) queda apagado pero el archivo `index.html` queda intacto en VPS por 30 días como rollback
3. Migrar workflow n8n si cambian endpoints

**Fase D · Features nuevas (continuo)**
- Persistencia de carrito (cliente vuelve y retoma)
- Personalización por UTM (FB Ads de "trajes para grado" arranca en s3 grado)
- A/B testing en CTAs
- Microsoft Clarity para grabaciones de sesión

### Lo que NO recomiendo

- Reescribir asesoría a Next.js **sin** que el panel esté funcionando en prod primero
- Mantener las 3 herramientas de analytics — hay que elegir una
- Migrar productos a Shopify si el panel ya va a ser la fuente única
- Tocar el `index.html` actual una vez que la Fase B esté lista (congelar)

---

## 11. Comandos útiles

```bash
# Conectarse al VPS
ssh -i ~/.ssh/vinaga_vps root@72.60.69.27

# Ver el HTML que está sirviendo
ssh -i ~/.ssh/vinaga_vps root@72.60.69.27 'sha256sum /var/www/asesoria.vinaga.net/index.html'

# Pull en el VPS (deploy)
ssh -i ~/.ssh/vinaga_vps root@72.60.69.27 'cd /var/www/asesoria.vinaga.net && git pull origin master'

# Rollback rápido al backup pre-fix
ssh -i ~/.ssh/vinaga_vps root@72.60.69.27 'cd /var/www/asesoria.vinaga.net && cp index.backup.pre-fix-tag-20260512_0236.html index.html'

# Servir local en Mac
cd ~/VINAGA/asesoria-vinaga-net && python3 -m http.server 8766

# Audit rápido del HTML público (conteo del tag)
curl -sS https://asesoria.vinaga.net/ | grep -oE "(#VINAGA-APP|%23VINAGA-APP)" | sort | uniq -c
```

---

## 12. Contactos / responsables

| Rol | Persona |
|---|---|
| GM / fundador / dev principal | Cristian Niño Guevara |
| Asesor WhatsApp | Paula |
| Asesor Redes | Javier |
| Trafficker (Meta Ads) | Jhonnier |
| Patronista | Angie |

GitHub: `vinagacristian-lgtm` (id 252085835)

---

## 13. Estado del repo al cierre de este documento

```
522aa5a merge: fix #VINAGA-APP en 7 salidas WhatsApp + ocasión dinámica
57133b5 fix: incluir #VINAGA-APP en las 7 salidas a WhatsApp que faltaban
eff7aed checkpoint: estado v3 LIVE (abr-26 2026) pre-fix #VINAGA-APP
39a69b0 S4: trajes big (200x255), catálogos sm (90x115)
```

SHA256 del `index.html` desplegado: `90b2e90aa173fca0d868c7c5235bace41606b9d721626269bdc57d00c600fb31`
