# Skill: Map Workspace — Plataforma de monitoreo urbano en tiempo real

## Descripción
Patrón de aplicación donde el mapa ocupa 100% del viewport y toda la navegación es
oscura / glassmorphism flotando sobre él. Basado en la arquitectura real de SUANET
(Secretaría Distrital de Movilidad, Bogotá). NO es un dashboard: es un workspace de mapa.

## Mockup de referencia
`C:\Users\jhona\Desarrollos\FRONTS\mockup\index.html`
Servidor local: `python -m http.server 8080` en esa carpeta → `http://localhost:8080`

---

## Arquitectura de la UI (5 capas, de fondo a frente)

```
z:0   MAP           Google Maps / Mapbox / OSM full-viewport (posición fija)
z:10  LAYER BAR     Píldora bottom-center, scrollable, botones circulares con glow
z:11  LAYERS LIST   Panel slide-up con todas las capas en grid (mutuamente exclusivo con bar)
z:12  FEATURE PANEL Panel derecho slide-in al hacer click en un feature del mapa
z:15  TOOLS BAR     Hub button top-right + columna vertical de herramientas
z:50  TOPBAR        Header fijo 60px (glassmorphism, navegación principal)
z:50  SIDEBAR       Aside fijo izquierda hover-expand 56→220px (glassmorphism)
```

---

## Design tokens exactos

```css
/* Glassmorphism base */
--glass-bg:      rgba(15, 15, 30, 0.92);
--glass-blur:    backdrop-filter: blur(16px);
--glass-border:  1px solid rgba(255, 255, 255, 0.06);
--glass-border2: 1px solid rgba(255, 255, 255, 0.08);
--glass-shadow:  0 2px 12px rgba(0, 0, 0, 0.3);

/* Acento indigo/purple (activo, hover, logo) */
--active-grad:   linear-gradient(135deg, rgba(99,102,241,.25), rgba(168,85,247,.18));
--active-border: rgba(168, 85, 247, 0.35);
--logo-grad:     linear-gradient(135deg, #6366f1, #a855f7);
--brand-text:    linear-gradient(135deg, #fff 30%, #c4b5fd 100%); /* texto SUANET */

/* Layer/Tool bar */
--bar-bg:        linear-gradient(135deg, #1e293b, #334155);
--bar-border:    2px solid rgba(255, 255, 255, 0.12);
--bar-shadow:    0 4px 24px rgba(0,0,0,.5), 0 0 0 1px rgba(255,255,255,.05);

/* Tool hub activo */
--hub-active:    linear-gradient(135deg, #312e81, #4338ca);
--hub-glow:      0 0 20px rgba(99, 102, 241, 0.4);

/* Layer buttons (circular) */
--lbtn-off-bg:   rgba(255, 255, 255, 0.06);
--lbtn-off-border: 2px solid rgba(255, 255, 255, 0.08);
/* ON: cada capa tiene su color activo + glow */
--lbtn-on-border: 2px solid rgba(255, 255, 255, 0.5);

/* Topbar */
--topbar-h: 60px;

/* Sidebar */
--sidebar-collapsed: 56px;
--sidebar-expanded:  220px;
--sidebar-transition: width 220ms cubic-bezier(0.34, 1.56, 0.64, 1);

/* Spring animation (botones, sidebar, panels) */
--spring: cubic-bezier(0.34, 1.56, 0.64, 1);
```

## Colores por tipo de capa/marcador

| Tipo | Color | Uso |
|---|---|---|
| Incidentes / Alertas | `#ef4444` | Marcadores, glow rojo |
| Velocidad / Waze | `#f59e0b` amber | Layer buttons |
| Tráfico Google | `#6366f1` indigo | Layer button |
| Cámaras / Streaming | `#6366f1` indigo | Marcadores, layer |
| Body-cams | `#0ea5e9` sky | Layer button |
| Semáforos | `#14b8a6` teal | Layer button |
| PMV | `#22c55e` green | Layer button |
| Lluvias | `#0ea5e9` sky | Layer button |
| Desvíos | `#22c55e` green | Layer button |
| Eventos | `#f97316` orange | Layer button |
| PMT alertas | `#f97316` orange | Layer button |
| Irregularidades | `#a855f7` purple | Layer button |
| Expansión | `#6366f1` indigo | Layer button |
| Predicción | `#6366f1` indigo | Tool button |
| Análisis corredores | `#06b6d4` cyan | Tool button |
| Streaming modal | `#ec4899` pink | Tool button |
| Conteo archivo | `#f97316` orange | Tool button |

## Login screen (esquema diferente al app)
```css
/* Fondo */
background: linear-gradient(135deg, #eff6ff 0%, #e0e7ff 100%); /* blue-50 → indigo-100 */

/* Card */
background: #ffffff;
border-radius: 16px;
box-shadow: 0 20px 60px rgba(99,102,241,.18), 0 4px 20px rgba(0,0,0,.08);

/* Botón CTA — verde SDM */
background: linear-gradient(135deg, #a9ba18 0%, #c4d920 100%);
box-shadow: 0 4px 16px rgba(169, 186, 24, 0.3);

/* Texto título */
background: linear-gradient(135deg, #1e1b4b, #4f46e5);
-webkit-background-clip: text; -webkit-text-fill-color: transparent;
```

---

## Stack técnico completo

```json
{
  "framework": "Next.js 15 (App Router)",
  "language": "TypeScript",
  "styling": ["Tailwind CSS 3.3", "CSS custom (globals.css con variables)"],
  "ui_library": "Mantine UI v7",
  "icons": ["@tabler/icons-react", "@heroicons/react", "@remixicon/react"],
  "maps": ["@googlemaps/js-api-loader", "@googlemaps/markerclusterer", "@vis.gl/react-google-maps"],
  "charts": ["d3", "recharts", "@mantine/charts", "react-plotly.js", "@tremor/react"],
  "realtime": ["socket.io-client"],
  "state": ["zustand"],
  "http": ["axios"],
  "animations": "CSS transitions cubic-bezier spring",
  "auth": "Google OAuth + JWT cookie",
  "headlessui": "@headlessui/tailwindcss (legacy) → Mantine Menu/Drawer (nuevo)"
}
```

---

## Componentes clave y su rol

### `MapWorkspaceTopbar` (topbar fijo)
- `position: fixed; top:0; left:0; right:0; height: 60px; z-index: 50`
- Glass: `rgba(15,15,30,.92)` + `backdrop-filter: blur(16px)`
- Contenido: Brand (logo + "SUANET" + "Movilidad Bogotá") | Nav links | Spacer | User menu
- Nav link activo: `--active-grad` + `--active-border`
- User: avatar circular (gradiente logo) + nombre + dropdown Mantine

### `MapWorkspaceSidebar` (aside hover-expand)
- `position: fixed; top:0; left:0; bottom:0; width: 56px → 220px; z-index: 50`
- Se expande en `onMouseEnter`, colapsa en `onMouseLeave` (a menos que `pinned=true`)
- Secciones: Header (logo S), Primary links, Admin section, Spacer, Pin toggle, User card
- Ítems con tooltip `position="right"` cuando está colapsado

### `MapViewer` (orquestador)
- Registra `LAYER_REGISTRY` al montar
- Hooks: `useLayerFetcher`, `useLayerRenderer`, `useToolRenderer`, `useToolInteraction`, `useMapStats`
- Renderiza: `<GoogleMap>` + `<LayerListPanel>` + `<ToolsBar>` + `<FeatureInfoPanel>` + `<LayerBar>`
- `position: relative; height: calc(100vh - 60px); margin-top: 60px`

### `LayerBar` (bottom-center, píldora)
- `position: absolute; left:16px; right:16px; bottom:20px; z-index:10`
- Estructura: handle row (colapsar + ver lista) → barra píldora con scroll horizontal
- Grupos: `trafico | alertas | activos | condiciones | servicios`
- Botones circulares 44px, glow con `definition.activeColor`
- Mutuamente exclusivo con `LayerListPanel`

### `ToolsBar` (top-right, hub + columna)
- Hub: `position: absolute; top:16px; right:16px; z-index:15`
- Columna de tools: desciende desde el hub con stagger animation (`transition-delay: i*40ms`)
- Cada tool puede abrir `ToolPanel` (lateral) o `ToolFullscreen` (modal)
- Se desplaza a la izquierda cuando `FeatureInfoPanel` está abierto (`right: 16 + 320 + 12`)

### `FeatureInfoPanel` (click en feature)
- `position: absolute; top:16px; right:16px; width:320px; z-index:12`
- Slide-in desde la derecha
- Renderiza campos según `definition.detailFields` del layer

### Zustand store (`useMapStore`)
- `layers`: Record<id, LayerState> — enabled, loading, data
- `tools`: Record<id, ToolState> — active, loading, job, params
- `selectedFeature`: FeatureData | null
- `globalLoading`: boolean

---

## Patrón de registro de capas

```typescript
// layers/index.ts
export const LAYER_REGISTRY: LayerDefinition[] = [
  {
    id: "incidentes",
    name: "Incidentes",
    group: "alertas",
    order: 0,
    renderType: "markers",          // "markers" | "polylines" | "polygons" | "native"
    buttonIcon: IconAlertTriangle,
    activeColor: "#ef4444",
    fetchFn: async () => fetch(`${backendUrl}/api/incidentes`).then(r => r.json()),
    markerIcon: "/icons/alert.svg",
    detailFields: [
      { key: "tipo", label: "Tipo" },
      { key: "estado", label: "Estado" },
      { key: "demora", label: "Demora", format: "number", suffix: "min" },
    ]
  },
  // ...
];
```

---

## Patrón de registro de herramientas

```typescript
// tools/index.ts
export const TOOL_REGISTRY: ToolDefinition[] = [
  {
    id: "prediccion",
    name: "Predicción de congestión",
    buttonIcon: IconChartBar,
    accentColor: "#6366f1",
    presentation: "panel",   // "panel" | "fullscreen-modal"
    component: PredictionTool,
  },
];
```

---

## Fuentes de templates similares (map-first / GIS)

| Fuente | URL | Tipo |
|---|---|---|
| Deck.gl ejemplos | `deck.gl/examples` | WebGL map layers |
| Kepler.gl | `kepler.gl` | GIS data explorer React |
| Maplibre GL JS | `maplibre.org` | Open-source GL maps |
| Felt | `felt.com` | Collaborative maps |
| Observable Maps | `observablehq.com/@d3/gallery` | D3 + maps |
| vis.gl | `vis.gl` | Uber open-source map stack |
| react-map-gl examples | `visgl.github.io/react-map-gl/examples` | Mapbox React |
| Google Maps React examples | `developers.google.com/maps/documentation/javascript/react` | GMaps React |
| Tailwind + dark UI | `ui.shadcn.com/blocks` | Componentes dark |
| Mantine examples | `ui.mantine.dev` | Componentes con dark theme |
