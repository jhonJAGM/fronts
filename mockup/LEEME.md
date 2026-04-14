# Kit de clonación — SUANET Map Workspace

Carpeta: `C:\Users\jhona\Desarrollos\FRONTS\mockup\`

## Archivos

| Archivo | Para qué |
|---|---|
| `index.html` | Mockup estático funcional. Abrirlo en browser (o `python -m http.server 8080`) |
| `skill-map-workspace.md` | Referencia técnica completa: tokens, componentes, stack, patrones |
| `superprompt-clonar-proyecto.md` | 5 prompts listos para Claude: clonar, agregar capa, agregar herramienta, generar mockup, deploy Railway |
| `LEEME.md` | Este archivo |

---

## Uso rápido para clonar en un nuevo proyecto

1. Abre `superprompt-clonar-proyecto.md`
2. Copia el **Superprompt 1** completo
3. Rellena los `[CAMPOS]` con los datos de tu proyecto
4. Pégalo como primer mensaje a Claude en una sesión nueva

Si solo necesitas el mockup visual (sin build):
→ Usa el **Superprompt 4** — genera HTML en un solo archivo.

---

## Anatomía del front (resumen de 1 minuto)

```
┌─────────────────────────────────────────────────────────┐
│  TOPBAR  60px  │ Logo │ Nav links │ ──── │ User menu │  │  ← fijo, glass oscuro
└─────────────────────────────────────────────────────────┘
│S│                                              [ 🔧 ]   │  ← hub herramientas
│I│                                            [ Tool1 ]  │
│D│               GOOGLE MAPS                 [ Tool2 ]  │
│E│            (ocupa todo el viewport)        [ Tool3 ]  │
│B│                                                        │
│A│                                       ┌─────────────┐ │
│R│                                       │Feature Info │ │  ← panel derecho
│←│                                       │Panel (click)│ │
│5│                                       └─────────────┘ │
│6│                                                        │
│→│  ┌──────────────────────────────────────────────────┐ │
│2│  │   [ ▼ ][ ☰ ]                                     │ │  ← handle capa
│2│  │ ╔══════════════════════════════════════════════╗  │ │
│0│  │ ║ [⚡][🚦] Tráfico │ [⚠][🔶] Alertas │ [📷]  ║  │ │  ← LayerBar (píldora)
│p│  │ ╚══════════════════════════════════════════════╝  │ │
│x│  └──────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

**Sidebar** (izquierda, 56px colapsado → 220px al hover, fijable con pin):
- Header: logo S + nombre
- Links primarios: Inicio, Atulaa, Modelo Cámaras
- Sección Admin: Usuarios, Roles, Video-detectores
- Parte inferior: pin toggle + user card + logout

**Topbar** (fijo, 60px):
- Izquierda: logo + "SUANET" (gradiente blanco→lavanda) + "Movilidad Bogotá"
- Centro: links de navegación con active state indigo/purple
- Derecha: user avatar + dropdown

**LayerBar** (bottom-center, píldora):
- Botones circulares 44px agrupados por tipo
- ON: glow del color de la capa, border blanco
- OFF: gris transparente
- Scroll horizontal cuando hay muchas capas
- Colapsa/expande con animación spring

**ToolsBar** (top-right):
- Hub button 🔧 → expande columna vertical de herramientas
- Cada tool: circular 40px, active = glow del color acento, badge conteo activos
- Al abrir FeatureInfoPanel se desplaza 348px a la izquierda

---

## Paleta de colores (no cambiar la base, solo el acento)

```
Fondo glass:    rgba(15, 15, 30, 0.92)     ← NO cambiar
Bar background: linear-gradient(#1e293b, #334155)  ← NO cambiar
Acento SUANET:  #6366f1 indigo ↔ #a855f7 purple   ← cambiar por proyecto
Logo gradient:  linear-gradient(135deg, #6366f1, #a855f7)
CTA login:      linear-gradient(135deg, #a9ba18, #c4d920)  ← verde SDM
Login bg:       linear-gradient(135deg, #eff6ff, #e0e7ff)  ← azul/índigo claro
```

Para cambiar el acento en un proyecto nuevo, reemplaza globalmente:
- `#6366f1` → tu color primario
- `#a855f7` → tu color secundario (más saturado/oscuro)
- `rgba(99,102,241` → rgba de tu color primario
- `rgba(168,85,247` → rgba de tu color secundario
