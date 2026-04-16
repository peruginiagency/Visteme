# Vísteme

Probador virtual online. El usuario sube fotos, se genera su avatar 3D personalizado, y puede probarse prendas de un catálogo de tiendas — las prendas encajan en 3D sobre su cuerpo real.

## Modelo de negocio

- **B2C:** suscripción mensual del usuario final
- **Comisión:** % sobre ventas generadas desde la plataforma
- **B2B SaaS:** tiendas/marcas pagan para subir su catálogo y acceder al probador

## Stack

- **Web:** Next.js (React)
- **Móvil:** React Native (futuro)
- **Avatar IA:** MetaHuman Creator / MeshRoom (por decidir definitivamente)
- **Backend:** por decidir

## MVP scope

1. Flujo fotos → avatar 3D del usuario real
2. Probador virtual 3D: prendas encajan sobre el avatar
3. Catálogo de prendas (las tiendas suben sus productos)
4. Armario personal (el usuario guarda outfits y prendas)

## Instrucciones para Claude

- Responder siempre en **español**
- UI **minimalista** — menos es más
- Priorizar **velocidad de validación** sobre perfección técnica
- No crear abstracciones prematuras ni código innecesario
- Si una acción requiere una **skill avanzada**, pedírsela a Miquel antes de proceder

## Decisiones pendientes

- Tecnología definitiva para la generación del avatar 3D
- Stack de backend (Node.js vs Python)
- Modelo de precios exacto (tiers, límites freemium, etc.)
