# AGENTS.md — ARCHIVO 2026

## Estado del repositorio
- Solo existe `docs/`; no hay código, `package.json`, git ni scaffold todavía. El primer trabajo real es crear el proyecto Vite en la raíz.
- `docs/Prompt_Maestro_OpenCode_Anuario_2026.md` es la especificación vinculante de diseño, interacción y arquitectura (léela completa antes de implementar).
- `docs/Anuario_2026_Documento_Maestro.docx` es la única fuente de contenido biográfico y cronológico. Todo dato debe derivarse de ahí; no inventes contenido para llenar huecos.

## Reglas de contenido (no negociables)
- UI y textos en español. Nombre exacto: "ARCHIVO 2026 — Un año en construcción".
- Nunca inventes estadísticas ni afirmaciones biográficas sin evidencia. Prohibido mostrar totales de chats, mensajes, palabras, día más activo o frecuencias exactas: falta la exportación completa de conversaciones.
- Separa y rotula siempre: datos documentados / selecciones editoriales / interpretaciones / datos no disponibles. Las observaciones de personalidad son interpretaciones, no diagnósticos.
- No presentes ideas, prácticas, prototipos o proyectos descartados como terminados, desplegados o validados.
- No simules comparación mensual cuantitativa enero-marzo; indica la falta de datos.
- Si faltan assets o datos, usa un placeholder explícito y documenta qué falta.

## Stack y arquitectura
- Obligatorio: Vite, HTML semántico, CSS moderno, JS modular sin framework de UI (salvo justificación técnica), GSAP + ScrollTrigger, Lenis, y Spline solo para escenas puntuales lazy-loaded con fallback estático.
- Opcionales solo si aportan valor: Lottie, Font Awesome, Three.js (este último solo para shaders/geometría procedural/partículas/3D avanzado). Cualquier dependencia extra debe justificarse; no dupliques responsabilidades.
- Estructura objetivo del prompt (sección 10): `src/main.js`, `src/styles/{tokens,base,typography,layout,motion,responsive}.css`, `src/components/`, `src/scenes/` (una por sala), `src/data/recap-content.js`, `src/utils/`, `public/{images,audio,models}`.
- Mantén todo el contenido textual/datos en `src/data/` separado de la presentación y las animaciones.
- Orden narrativo fijo: Prólogo → Salas 01–06 → Epílogo, con navegación superior persistente e índice que salte libremente entre salas. Combina scroll guiado (GSAP/ScrollTrigger) con exploración libre; nunca bloquees el scroll.

## Sistema visual
- Usa CSS custom properties con la paleta exacta: `--color-charcoal:#191916`, `--color-paper:#E8DDC8`, `--color-copper:#B8794F`, `--color-wood:#80614B`, `--color-stone:#A69A7E`, `--color-olive:#66705B`.
- Fuentes: Bodoni Moda (display/titulares/cifras), Space Grotesk (navegación/cuerpo/datos), Instrument Serif (citas/pensamientos). Escala fluida con `clamp()`.
- Evita: plantillas genéricas, cuadrículas repetitivas de tarjetas, estética SaaS/dashboard, degradados morados, scroll hijacking agresivo y efectos sin función narrativa. Cada sala debe tener composición diferenciada.

## Integración y calidad
- Lenis debe integrarse con el ticker de GSAP sin doble control del scroll; llama `ScrollTrigger.refresh()` al cargar recursos que cambien dimensiones y verifica anclas/restauración de posición.
- No reproduzcas audio automáticamente: el usuario debe activarlo explícitamente desde un control visible.
- Cursor personalizado solo en desktop y solo si inicializa correctamente (nunca ocultes el nativo si falla); desactívalo en táctil y con `prefers-reduced-motion`.
- Respeta `prefers-reduced-motion`, accesibilidad por teclado, foco visible, contraste y áreas táctiles. Móvil debe ser composición propia, sin overflow horizontal.
- Rendimiento: lazy-load de imágenes/fuentes/Spline, animar preferentemente transform/opacity, reducir partículas en móvil, pausar/desmontar escenas fuera de viewport, evitar varios canvas/WebGL pesados simultáneos.

## Flujo de trabajo y verificación
- Sigue el proceso del prompt (sección 11): inspeccionar repo y docx → plan por etapas → sistema visual/navegación/estructura → una sala completa como patrón de calidad → resto de salas → 3D lazy selectivo → Lenis/GSAP → responsive, accesibilidad y fallbacks → build y pruebas desktop/móvil.
- No entregues una maqueta superficial: la experiencia debe ser navegable y coherente. Al terminar, informa archivos modificados, decisiones técnicas, pruebas realizadas y limitaciones pendientes.
- Criterio de cierre: la build de Vite termina sin errores y no hay errores relevantes en consola.
