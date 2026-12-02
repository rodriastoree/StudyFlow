# Sistema visual observado

Referencia: 2026-12-01, commit `8479077f80aedc1ae8bf3e051373baf22363fb37`. Inventario de código, no especificación aprobada ni rediseño.

La interfaz tiene tema oscuro, superficies azul profundo, acentos azul/violeta, colores por tipo/estado, bordes y tarjetas redondeadas. Ejemplos comprobables: fondo `#0c1018` en [`src/index.css`](../src/index.css), superficie `#0d1625` y botón `#5574df` en [`src/App.tsx`](../src/App.tsx). Hay muchos HEX directos en componentes: los tokens CSS no gobiernan toda la apariencia.

`src/index.css` declara tokens `--background`, `--foreground`, `--primary`, `--border`, `--radius` y otros para shadcn e importa Geist Variable; la pila base de `font-family` comienza por `Inter` y fuentes del sistema. No se verificó visualmente la fuente efectiva de cada elemento. [`src/components/ui`](../src/components/ui) reúne controles reutilizables. Se usan Tailwind y [`src/App.css`](../src/App.css).

Las grillas utilizan variantes `sm`, `md`, `lg`, `xl` y `App.css` contiene regla para hasta 760 px. [`MotionPrimitives.tsx`](../src/components/motion/MotionPrimitives.tsx) usa Motion y `useReducedMotion`; CSS reduce animaciones/transiciones cuando el usuario lo solicita. Estados visibles incluyen pendiente, completado, por resumir, resumido, impreso y archivado.

No se recuperó una especificación visual histórica completa. Figma con Codex, prototipos, referencias, interfaces personalizadas, responsive, accesibilidad, animaciones y microinteracciones son **propuestas futuras [D22](DECISIONS.md#d22)**, no tareas implementadas ni rediseño autorizado.
