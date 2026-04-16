# Plan Maestro — Vísteme 0 → 100

**Equipo:** Miquel + Claude  
**Horizonte:** ~18 meses  
**Principio:** validar antes de construir, construir antes de optimizar

---

## Decisiones técnicas resueltas

| Decisión | Elección | Razón |
|---|---|---|
| Avatar MVP | Ready Player Me SDK | Integración web nativa, rápido |
| Avatar Fase 2+ | PIFuHD + SMPLify-X | Cuerpo real del usuario, medidas reales |
| GPU inference | Modal.com | Serverless pay-per-use, sin ops |
| Backend | Python + FastAPI | Ecosistema IA nativo |
| Base de datos | Supabase (PostgreSQL) | Auth + storage + RLS integrado |
| Jobs asíncronos | Celery + Redis | Cola para avatares y prendas |
| Rendering 3D | Three.js + React Three Fiber | Estándar en React |
| Pagos | Stripe | Subscriptions + webhooks |
| CDN assets 3D | Cloudflare R2 | Sin egress fees para GLB |

---

## Roadmap por fases

### FASE 0 — Setup (Semanas 1–3)
**Objetivo:** entorno listo para construir sin fricciones.

**Entregables:**
- Monorepo: `/apps/web` (Next.js 14), `/apps/api` (FastAPI), `/packages/shared`
- Supabase: proyecto creado, auth configurada, schema inicial
- Deploy pipeline: Vercel (web) + Railway (API)
- CI/CD básico: lint + type-check en PR
- `.env.example` documentado

**Criterio de éxito:** `dev` levanta web + API en local. Deploy en un comando.

---

### FASE 1 — MVP Técnico (Semanas 4–12)
**Objetivo:** los 4 pilares funcionando en producción.

#### Pilar 1 — Fotos → Avatar 3D (Semanas 4–6)
- Usuario sube 1 foto frontal
- Ready Player Me API genera avatar GLB
- Renderizado en web con React Three Fiber
- Avatar almacenado en Supabase Storage

**Archivos clave:**
- `apps/api/routers/avatar.py` — `POST /avatar/generate`
- `apps/web/app/onboarding/` — flujo subida de fotos
- `apps/web/components/AvatarViewer.tsx` — canvas Three.js

#### Pilar 2 — Probador Virtual 3D (Semanas 6–9)
Las prendas encajan en 3D sobre el avatar usando puntos de anclaje (hombros, cintura, cadera) y morph targets por talla. No física de tela en MVP — draping simplificado.

**Formato de prenda estándar:** GLB + UV mapping + metadata JSON con puntos de anclaje.

**Archivos clave:**
- `apps/web/components/VirtualFittingRoom.tsx` — escena principal
- `apps/web/lib/garment-fitter.ts` — posicionamiento y deformación

#### Pilar 3 — Catálogo de Prendas (Semanas 7–9)
Panel admin para subir prendas manualmente (no portal de tiendas aún).

**Schema:**
```
garments: id, brand_id, name, category, sizes[], price, affiliate_url, glb_url, thumbnail_url, metadata_json
brands: id, name, logo_url, website
```

**Archivos clave:**
- `apps/web/app/catalog/` — catálogo con filtros
- `apps/web/app/admin/garments/` — panel de subida

#### Pilar 4 — Armario Personal (Semanas 9–11)
Guardar prendas favoritas + crear outfits + ver outfits en el avatar.

**Schema:**
```
wardrobe_items: id, user_id, garment_id, saved_at
outfits: id, user_id, name, garment_ids[], preview_image_url, created_at
```

**Autenticación (transversal, Semana 4):** Supabase Auth (email + Google OAuth) + RLS en todas las tablas desde el día 1.

**Criterio de éxito:** Video demo de 2 min mostrando flujo completo. Compartible con inversores.

---

### FASE 2 — Validación de Mercado (Semanas 13–20)
**Objetivo:** 100 usuarios reales, primeras tiendas piloto.

#### 2A — Portal B2B para tiendas (Semanas 13–16)
Solo construir si 3 tiendas confirman interés primero.

- `apps/web/app/brands/` — portal de marca
- Pipeline de conversión asíncrona: fotos/FBX/OBJ → GLB (Blender headless + Python)
- `apps/api/jobs/garment_processor.py` — job con Celery + Redis
- Dashboard de analytics: probados, clics a tienda

#### 2B — Avatar realista con PIFuHD (Semanas 15–18)
- Usuario sube foto frontal + lateral
- PIFuHD inference en Modal.com → mesh 3D real del cuerpo
- Medidas extraídas (pecho, cintura, cadera, altura)
- Prendas ajustadas con medidas reales

**Archivos clave:**
- `apps/api/jobs/avatar_generator.py` — job asíncrono PIFuHD
- `GET /avatar/{id}/measurements` — medidas del usuario

#### 2C — Mejoras UX
- Onboarding guiado (cómo posar para las fotos)
- Compartir outfit en redes (imagen renderizada)
- Mobile-first responsive

**Criterio de éxito:** 1 tienda piloto dice "esto nos trae ventas". 20 usuarios activos semanales.

---

### FASE 3 — Monetización (Semanas 21–28)
**Objetivo:** primeros euros recurrentes.

#### 3A — Suscripción B2C (Stripe)
| Tier | Precio | Features |
|---|---|---|
| Free | 0€ | 1 avatar, probarse sin guardar |
| Estilo | 9.99€/mes | Armario ilimitado, compartir outfits |
| Premium | 19.99€/mes | Todo + recomendaciones IA |

**Archivos clave:**
- `apps/api/routers/subscriptions.py` — webhook Stripe
- `apps/web/app/pricing/`
- `apps/web/middleware.ts` — gate de features por tier

#### 3B — Afiliación y comisiones
Click en "Comprar" → redirect con tracking. Integrar Awin o acuerdos directos (5–15%).

#### 3C — B2B SaaS para tiendas
| Tier | Precio | Features |
|---|---|---|
| Starter | 99€/mes | 50 prendas, analytics básicos |
| Growth | 299€/mes | Ilimitado, analytics avanzados, widget embebible |
| Enterprise | Custom | API propia, integración ecommerce |

El **widget embebible** (`<script>` tag) permite que cualquier tienda Shopify/WooCommerce integre el probador en su web.

**Criterio de éxito:** MRR > 500€. Al menos 10 suscriptores + 2 tiendas de pago.

---

### FASE 4 — Escala Técnica (Semanas 29–40)
**Objetivo:** 10.000 usuarios posibles sin intervención manual.

**Mejoras de infraestructura:**
- Railway → Fly.io (autoscaling multi-región)
- Redis para caché y rate limiting
- Cloudflare R2 para assets 3D
- Sentry + PostHog

**IA de recomendación de estilo:**
- Filtrado colaborativo + embeddings de outfits con pgvector en Supabase
- Justifica el tier Premium

**App React Native:**
Solo cuando la web tenga retención probada. Cámara nativa + flujo de fotos más fluido.

**Integraciones ecommerce:**
- Plugin Shopify (App Store)
- Plugin WooCommerce
- API pública documentada

**Criterio de éxito:** MRR > 5.000€. P95 latency < 2s. Sistema sin intervención manual.

---

### FASE 5 — Crecimiento y Defensibilidad (Mes 12–18)
**Objetivo:** moats que hacen Vísteme difícil de copiar.

**Los tres moats:**
1. **Datos de cuerpo** — dataset de cuerpos reales más grande de España → modelos propios de fitting, predicción de tallas
2. **Red de tiendas** — 50 tiendas = catálogo que retiene usuarios = más datos para tiendas (efecto red)
3. **Modelo propio de avatar** — fine-tune de PIFuHD específico para moda

**Expansión geográfica:** Portugal, Italia, Francia. Usar `next-intl` desde el inicio.

**Criterio de éxito:** 50 tiendas, MRR > 20.000€.

---

## Resumen

| Fase | Semanas | Métrica clave |
|---|---|---|
| 0 — Setup | 1–3 | Deploy en producción |
| 1 — MVP Técnico | 4–12 | Video demo grabable |
| 2 — Validación | 13–20 | 100 usuarios, 3 tiendas piloto |
| 3 — Monetización | 21–28 | MRR > 500€ |
| 4 — Escala técnica | 29–40 | MRR > 5.000€ |
| 5 — Crecimiento | Mes 12–18 | 50 tiendas, MRR > 20.000€ |

---

## Riesgos principales

| Riesgo | Mitigación |
|---|---|
| Avatar no convence a usuarios | Empezar con Ready Player Me (estilizado) antes de apostar por hiperrealismo |
| Marcas no tienen prendas en 3D | Ofrecer conversión como servicio (fotogrametría desde fotos) |
| Rendering lento en móvil | El share es siempre imagen estática; el 3D interactivo es experiencia premium |
| Founder se quema antes de monetizar | MVP en < 12 semanas sin excepciones. Feo y lanzado > perfecto y sin lanzar |

---

## Próximos 3 pasos

1. Crear el monorepo (Next.js 14 + FastAPI + pnpm workspaces)
2. Crear proyecto Supabase, configurar auth y schema inicial
3. Probar API de Ready Player Me con una foto real — si genera algo en < 30s, la Fase 1 es viable
