# DECISIONES — asesoria.vinaga.net

> Archivo para que **Cristian** tome las decisiones de producto y plata.
> Cada bloque: **pregunta · contexto · opciones · mi recomendación · casilla para marcar**.
> Al final marcas cada decisión y arrancamos.
>
> Fecha: 2026-05-12.

---

## DECISIÓN 1 · ¿Asesoría separada o fusión con panel-vinaga?

**Contexto:** asesoria.vinaga.net hoy es un HTML monolítico de 167 KB difícil de mantener.
panel-vinaga ya está hecho en Next.js + Supabase, con login para Paula/Javier/etc.
Podemos arreglar la asesoría como está, o reescribirla dentro del panel.

| | Opción A · Separada (mejoramos lo que hay) | Opción B · Fusionada en panel-vinaga |
|---|---|---|
| Tiempo | 1 semana | 4-6 semanas |
| Riesgo | Bajo | Medio (cambio grande, pero gradual) |
| Quién puede editar | Solo Cristian con SSH | Paula y Javier desde el panel |
| Cambiar precio | Editar HTML 167 KB | Click en el panel |
| Ver leads que entraron | Solo si manda WA | Lead grabado al cerrar s6 (manden WA o no) |
| Stock real | "Disponible" siempre | Sincronizado con inventario |
| Continuidad a medidas | Por WhatsApp manual | Botón "Continuar a medidas" en s6 |
| Costo escalar a más productos | Crece la dificultad | Lineal |
| Una sola codebase para todo VINAGA | No | Sí |

**Recomiendo: Opción B** — la separada nos saca de problemas técnicos pero no escala el negocio.

- [ ] A · Separada (1 semana de fixes y listo)
- [ ] B · Fusión en panel-vinaga (recomendado · 4-6 semanas)

---

## DECISIÓN 2 · ¿Cuál herramienta de analytics dejamos?

**Contexto:** la app tiene **3 trackers funcionando al mismo tiempo**:
- Google Analytics GA4 (`G-5LT4WKSFE2`)
- Meta Pixel (`433829739358488`)
- Umami Analytics (cloud.umami.is) — este ni siquiera estaba documentado

3 herramientas = 3 datos distintos = imposible saber cuál creer. Y triple peso en mobile.

**Recomiendo:** dejar **GA4 + Meta Pixel** (GA4 para todo el funnel, Pixel solo para conversiones de ads). Quitar Umami.

- [ ] Solo GA4
- [ ] GA4 + Meta Pixel (recomendado)
- [ ] Solo Meta Pixel
- [ ] Mantener las 3 (no recomendado)

---

## DECISIÓN 3 · ¿Hacemos lazy load de videos esta semana?

**Contexto:** la app carga los 27 videos del home al primer abrir (~66 MB).
En 4G/datos móviles esto demora 10-15 segundos antes de que el cliente vea algo útil.
Cliente abandona antes de ver el catálogo.

**Fix:** los videos solo se cargan cuando entran a la pantalla del cliente. Primera carga baja a <5 MB.

**Recomiendo:** SÍ, esta semana. Independiente de la Decisión 1, este fix vive sano en monolito o en Next.js.

- [ ] Sí, hacemos lazy load esta semana (recomendado)
- [ ] Esperar a la fusión

---

## DECISIÓN 4 · ¿Dónde vive el catálogo de los 193 productos?

**Contexto:** hoy los 193 productos están **escritos a mano en el JS del HTML**.
Cambiar un precio = editar el archivo y desplegar. Paula no puede hacerlo sola.

Opciones:
- **Google Sheet** (como v1/v2 lo tenían): rápido, Cristian/Paula editan en Sheets, app lee con GViz API
- **Supabase** (donde vive el panel): integrado con todo el ecosistema VINAGA, Paula edita desde el panel
- **Shopify** (`vinaga.net`): si lo conectas a Shopify, una sola fuente para web pública y app

**Recomiendo:** **Supabase** si vamos por Opción B (Decisión 1). **Google Sheet** si nos quedamos en Opción A.

- [ ] Google Sheet
- [ ] Supabase (recomendado si va Decisión 1 = B)
- [ ] Shopify

---

## DECISIÓN 5 · ¿Dónde viven las fotos?

**Contexto:** las ~175 fotos de productos están en **imgbb** (gratis pero frágil).
Si imgbb revoca tus links o cierra cuenta, la app rota.

Alternativas:
- **Cloudinary** — free tier 25 GB, optimización automática, fácil de migrar
- **Bunny CDN** — $0.01/GB, más barato a largo plazo
- **Supabase Storage** — si va Decisión 1 = B, lo más integrado
- **Quedarse en imgbb** — gratis pero asumes el riesgo

**Recomiendo:** **Cloudinary** (mejor optimización automática para mobile) **o** **Supabase Storage** si va Decisión 1 = B.

- [ ] Quedarse en imgbb (asumir riesgo)
- [ ] Cloudinary
- [ ] Bunny CDN
- [ ] Supabase Storage

---

## DECISIÓN 6 · ¿Arrancamos esta semana o esperamos a tener todo decidido?

**Recomiendo:** arrancar YA con lo que NO depende de las otras decisiones:
1. Quitar Umami (Decisión 2)
2. Lazy load videos (Decisión 3)
3. Quitar `removeItem` que borra carrito (bug B3 del audit)
4. Decidir analytics y dejar solo una

Eso lo hago en 1 día. Si después decides A o B, no se pierde nada.

- [ ] Sí, arrancamos esta semana con esos 4 fixes
- [ ] Espero a tener todo decidido y ahí arrancamos

---

## Lo que pasa después de que marques

Cuando me devuelvas este archivo con tus casillas marcadas (o me lo digas en el chat),
yo abro una rama por decisión, hago los cambios, te enseño el resultado, y desplegamos.

Si dejas todo en blanco y solo me dices **"recomiendaciones"**,
voy con las opciones marcadas como **(recomendado)** en cada bloque.

---

## Decisiones complementarias (no urgentes, las dejo aquí para cuando estés listo)

- **¿Quieres staging environment?** (`staging.asesoria.vinaga.net` para probar antes de prod)
  - Recomendado: sí, en Opción B viene gratis con Coolify
- **¿Persistir carrito del cliente?** (si vuelve, retoma donde dejó)
  - Recomendado: sí, requiere Supabase (Opción B)
- **¿Personalizar entrada según UTM?** (`?utm_campaign=trajes_grado` arranca directo en s3 grado)
  - Recomendado: sí, es ROI alto si tienes Meta Ads activos
- **¿A/B testing en CTAs?** (probar "Cotizar" vs "Reservar mi outfit")
  - Recomendado: sí, requiere Opción B
