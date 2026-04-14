# Superprompt 1 — Clonar proyecto map workspace desde cero

## Cuándo usarlo
Cuando quieres crear un nuevo proyecto de monitoreo en tiempo real con mapa full-viewport,
partiendo del patrón SUANET. Entrégalo completo a Claude al inicio de la conversación.

---

```
Voy a crear un nuevo proyecto de monitoreo en tiempo real llamado [NOMBRE].
El frontend debe seguir EXACTAMENTE el patrón SUANET que ya conozco:

## Identidad
- Nombre sistema: [NOMBRE]
- Entidad / cliente: [ENTIDAD]
- Dominio: [ej. tráfico / energía / emergencias / flotas / agua / medioambiente]
- Ciudad / región: [CIUDAD]
- Color acento (reemplaza indigo #6366f1): [ej. #0ea5e9 para agua, #22c55e para energía]
- Color logo gradient: [ej. linear-gradient(135deg, #0ea5e9, #06b6d4)]
- Color botón CTA login (verde SDM original = #a9ba18): [COLOR o mantener el mismo]
- Nombre corto para topbar: [ej. WATNET / GRIDMON / EMERGENCIAS]
- Subtítulo topbar: [ej. "Monitoreo Red Hídrica · Bogotá"]

## Capas del mapa (adaptar los grupos)
- Grupo "alertas": [lista de capas con nombre, color, icono emoji]
- Grupo "activos": [lista]
- Grupo "condiciones": [lista]
- Grupo "servicios": [lista]

## Herramientas (Tools bar)
- [nombre herramienta, color acento, tipo: panel o fullscreen-modal]

## Módulos del sidebar (además de Home)
- [lista de módulos adicionales con nombre e ícono]

## Backend
- URL base: [ej. http://localhost:8080]
- Auth: [Google OAuth / JWT / ninguna para MVP]
- Endpoints principales:
  - [GET /api/XXX → datos para capa YYY]

## Entregables que necesito (en orden, confirmar entre cada uno)
1. package.json con todas las dependencias del stack SUANET
2. tailwind.config.js con los tokens del proyecto
3. postcss.config.js
4. src/app/globals.css con las variables CSS adaptadas al nuevo color acento
5. src/app/layout.tsx + client-layout.tsx con providers (MantineProvider, AuthContext)
6. components/auth/AuthContext.tsx (mock para dev, con usuario demo)
7. components/map-viewer/feature-flags.ts (newMapHome:true, hideLegacyAlertsPanel:true, newSidebar:true)
8. components/map-viewer/store/map-store.ts (Zustand)
9. components/map-viewer/layers/index.ts con LAYER_REGISTRY adaptado
10. components/map-viewer/tools/index.ts con TOOL_REGISTRY adaptado
11. components/map-viewer/components/MapWorkspaceTopbar.tsx
12. components/map-viewer/components/MapWorkspaceSidebar.tsx
13. components/map-viewer/components/GoogleMap.tsx
14. components/map-viewer/components/LayerBar.tsx
15. components/map-viewer/components/ToolsBar.tsx
16. components/map-viewer/components/FeatureInfoPanel.tsx
17. components/map-viewer/components/MapViewer.tsx
18. components/auth/LoginScreen.tsx (adaptada al color acento nuevo)
19. src/app/page.tsx (home)
20. Dockerfile + railway.toml para deploy en Railway

## Restricciones
- NO modificar archivos sin pedirme permiso primero
- NO hacer git commit sin pedirlo
- Build TypeScript limpio antes de cerrar cada entregable
- Variables de entorno: nunca hardcodear, siempre process.env.NEXT_PUBLIC_*
- Respuestas concisas: mostrar código, no explicaciones largas
- Si algo no está claro, preguntar ANTES de escribir código

## Design tokens obligatorios (solo cambiar el color acento)
--glass-bg: rgba(15, 15, 30, 0.92)
--glass-blur: backdrop-filter: blur(16px)
--glass-border: 1px solid rgba(255,255,255,0.06)
--bar-bg: linear-gradient(135deg, #1e293b, #334155)
--sidebar-collapsed: 56px
--sidebar-expanded: 220px
--topbar-h: 60px
--spring: cubic-bezier(0.34, 1.56, 0.64, 1)
Login bg: linear-gradient(135deg, #eff6ff 0%, #e0e7ff 100%)
```

---

# Superprompt 2 — Agregar una capa nueva al mapa

```
En el proyecto [NOMBRE] que ya tenemos, necesito agregar una nueva capa al mapa.

## Capa
- ID único: [ej. "lluvia-sensores"]
- Nombre visible: [ej. "Sensores de lluvia"]
- Grupo: [trafico | alertas | activos | condiciones | servicios]
- Orden dentro del grupo: [número]
- Tipo de render: [markers | polylines | polygons | native]
- Icono botón (tabler icon o emoji): [ej. IconDroplet o 🌧]
- Color activo (hex): [ej. #0ea5e9]
- Endpoint: [GET /api/sensores-lluvia]
- Icono marcador en mapa: [svg en /public/icons/lluvia.svg]
- Campos de detalle (FeatureInfoPanel):
  - [key: "nivel", label: "Nivel (mm/h)", format: number]
  - [key: "estacion", label: "Estación"]
  - [key: "estado", label: "Estado"]

## Archivos a tocar
1. `components/map-viewer/layers/index.ts` — agregar LayerDefinition al LAYER_REGISTRY
2. `components/map-viewer/hooks/use-layer-fetcher.ts` — agregar fetch para este layer id
3. `components/map-viewer/hooks/use-layer-renderer.ts` — agregar render de marcadores/polilíneas
4. Opcionalmente `public/icons/lluvia.svg` si el ícono no existe

Pide confirmación antes de modificar cada archivo.
Primero muéstrame el diff del LAYER_REGISTRY para validar.
```

---

# Superprompt 3 — Agregar una herramienta nueva (ToolsBar)

```
En el proyecto [NOMBRE], necesito agregar una nueva herramienta al ToolsBar.

## Herramienta
- ID único: [ej. "exportar-datos"]
- Nombre visible: [ej. "Exportar datos"]
- Icono (tabler): [ej. IconDownload]
- Color acento: [ej. #22c55e]
- Presentación: [panel (lateral 400px) | fullscreen-modal]
- Funcionalidad: [descripción de lo que hace]
- Si es panel: ¿qué controles/inputs necesita?
- Si es modal: ¿qué vista muestra?

## Archivos a tocar
1. `components/map-viewer/tools/index.ts` — agregar al TOOL_REGISTRY
2. Crear `components/map-viewer/tools/[nombre]/index.tsx` — componente de la herramienta
3. `components/map-viewer/components/ToolPanel.tsx` o `ToolFullscreen.tsx` — revisar si hay cambios

Pide confirmación antes de modificar cada archivo.
```

---

# Superprompt 4 — Generar solo el mockup estático (sin build)

```
Genera un mockup HTML estático en un solo archivo que represente fielmente
el diseño visual del proyecto [NOMBRE] siguiendo el patrón SUANET.

## Adaptaciones
- Nombre: [NOMBRE]
- Subtítulo topbar: [ej. "Monitoreo Red Hídrica · Bogotá"]
- Color acento (reemplaza #6366f1 indigo): [COLOR]
- Color logo gradient: linear-gradient(135deg, [C1], [C2])
- Tipos de marcadores en el mapa: [lista: ej. sensor, alerta, estacion, activo]
- Grupos de capas: [lista con nombre y emoji de cada botón]
- Herramientas (Tool hub): [lista]
- Módulos del sidebar: [lista]

## Requisitos técnicos
- Un solo archivo index.html, sin dependencias externas (solo Google Fonts CDN)
- CSS vanilla con variables (sin Tailwind)
- Glassmorphism oscuro: rgba(15,15,30,0.92) + backdrop-filter blur(16px)
- Mapa simulado con CSS grid + divs de calles + marcadores absolute
- LayerBar: píldora bottom-center con botones circulares, glow activo por color
- ToolsBar: hub button top-right + columna vertical animada (CSS transition)
- Sidebar: hover-expand 56→220px con CSS transition
- Topbar fijo 60px oscuro glassmorphism
- FeatureInfoPanel: panel derecho que aparece al click
- LayersListPanel: slide-up con grid de capas
- Login screen sobre fondo blue/indigo → card blanca → botón verde (#a9ba18)
- Interacciones: login, sidebar pin, tools toggle, layer toggles, info panel, layers list
- Funcionar como file:// sin servidor

Primero dame el código completo del HTML. No expliques, solo código.
```

---

# Superprompt 5 — Diagnosticar / desplegar en Railway

```
Necesito desplegar el proyecto [NOMBRE] en Railway. Stack: Next.js 15 + TypeScript.

## Infraestructura objetivo
- Servicio frontend: Railway (Dockerfile o Nixpacks)
- Variable de entorno: NEXT_PUBLIC_BACKEND_URL=[URL del backend]
- Dominio Railway automático o custom: [si aplica]

## Archivos necesarios (generar si no existen)
1. Dockerfile:
   - Base: node:20-alpine
   - Build: npm ci → npm run build
   - Start: node server.js (custom server con Express para WebSocket)
   - Puerto: 3000

2. railway.toml:
   - builder: DOCKERFILE
   - startCommand: node server.js
   - healthcheckPath: /api/health
   - restartPolicyType: ON_FAILURE

3. src/app/api/health/route.ts:
   - GET → 200 { status: "ok", version: process.env.npm_package_version }

4. next.config.js:
   - output: standalone NO (usamos server.js custom)
   - env: NEXT_PUBLIC_BACKEND_URL

## Checklist antes de hacer push
- [ ] npm run build pasa sin errores TypeScript
- [ ] Variables de entorno documentadas en .env.example
- [ ] server.js usa Express + http-proxy para el backend
- [ ] .gitignore incluye .env.local y .next/

Genera los archivos y dime exactamente qué variables configurar en Railway.
```
