# ordonez-post2-u3 — Unidad 3: CSS3 Básico

## Nombre del Estudiante
**Gustavo Adolfo Ordoñez Aguilar**  
Ingeniería de Sistemas — Programación Web 2026

---

## Descripción del Proyecto

Dashboard web responsivo desarrollado como laboratorio de la **Unidad 3: CSS3 Básico — Post-Contenido 2** de la asignatura Programación Web (UDES).

El proyecto implementa el layout completo usando **CSS Grid** para la estructura de página y **Flexbox** para los componentes internos, sin el uso de ningún framework CSS externo.

Técnicas aplicadas:
- CSS Grid con `grid-template-areas` para el layout principal (sidebar + topbar + main)
- Flexbox en columna para el sidebar y la topbar
- CSS Grid responsivo con `repeat(auto-fill, minmax())` para las stat-cards
- CSS Grid `2fr 1fr` para el panel de contenido
- CSS Custom Properties centralizadas en `:root`
- Nomenclatura BEM para los componentes

---

## Estructura del Proyecto

```
ordonez-post2-u3/
├── index.html          # Estructura HTML5 semántica del dashboard
├── css/
│   └── dashboard.css   # Estilos CSS3 con Grid y Flexbox
└── README.md           # Este archivo
```

---

## Cómo Abrir el Proyecto Localmente

### Opción 1 — Live Server (recomendado)
1. Abre la carpeta `ordonez-post2-u3/` en **VS Code**
2. Haz clic derecho sobre `index.html`
3. Selecciona **"Open with Live Server"**
4. Se abrirá en `http://127.0.0.1:5500`

### Opción 2 — Abrir directamente
1. Haz doble clic en `index.html`
2. Se abrirá en tu navegador predeterminado

> **Recomendado:** Google Chrome con DevTools (F12) para inspeccionar los overlays de Grid y Flexbox.

---

## Capturas de Pantalla

### Vista escritorio (1280px)
![Dashboard escritorio](img/captura-1280.png)

### Vista tablet/móvil (768px)
![Dashboard móvil](img/captura-768.png)

> 📸 Para tomar las capturas:
> 1. Abre con Live Server en Chrome
> 2. Para 1280px: `F12` → ícono de dispositivo → escribe 1280 en el ancho
> 3. Toma captura con `Windows + Shift + S` y guarda como `captura-1280.png` en carpeta `img/`
> 4. Cambia el ancho a 768 y repite → `captura-768.png`

---

## Layout implementado

```
┌─────────────┬──────────────────────────────┐
│             │         TOPBAR               │
│   SIDEBAR   ├──────────────────────────────┤
│             │  stat │ stat │ stat │ stat   │
│  • Resumen  ├──────────────────────────────┤
│  • Stats    │                    │         │
│  • Proyectos│   Proyectos        │Actividad│
│  • Config   │   Recientes (2fr)  │ (1fr)   │
└─────────────┴────────────────────┴─────────┘
```

---

## Historial de Commits

1. `feat: estructura HTML del dashboard con 3 áreas (sidebar, topbar, main)`
2. `style: grid principal con grid-template-areas y variables CSS`
3. `style: sidebar flex column y topbar flex space-between`
4. `style: stats grid responsivo auto-fill minmax 200px`
5. `style: content-row 2fr/1fr tabla proyectos badges y actividad`

---

*Programación Web — Ingeniería de Sistemas — UDES 2026*
