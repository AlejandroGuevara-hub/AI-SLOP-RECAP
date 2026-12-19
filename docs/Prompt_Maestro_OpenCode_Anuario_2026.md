# PROMPT MAESTRO PARA OPENCODE --- ARCHIVO 2026

## 0. Rol y objetivo

Actúa como director creativo digital, diseñador de interacción,
desarrollador frontend senior y especialista en motion design web.

Construye una experiencia web narrativa titulada **ARCHIVO 2026 --- Un
año en construcción**. No es un portafolio, una landing page
convencional ni un dashboard administrativo. Es un **museo digital
autobiográfico** que combina exploración interactiva con storytelling
inmersivo.

Tienes dos fuentes: 1. `Anuario_2026_Documento_Maestro.docx`: fuente
editorial principal. Todo el contenido biográfico, cronología,
proyectos, interpretaciones y limitaciones debe derivarse de este
documento. 2. Este prompt: especificación de diseño, interacción,
arquitectura y calidad.

No inventes contenido para llenar huecos. No conviertas interpretaciones
en hechos ni estimaciones en estadísticas. Si un dato no existe, omítelo
o muestra explícitamente que no está disponible.

## 1. Concepto creativo

**Nombre:** ARCHIVO 2026\
**Subtítulo:** Un año en construcción.

La metáfora es un archivo personal transformado en exposición digital.
El museo proporciona la estructura espacial y exploratoria; el
storytelling conecta las salas y crea una progresión emocional. No
fuerces la metáfora museística en cada elemento: debe sentirse
coherente, no literal ni temática en exceso.

La experiencia debe sentirse: - Nostálgica, cálida y personal. -
Experimental, editorial y cinematográfica. - Introspectiva, con momentos
de sorpresa. - Visualmente ambiciosa, sin sacrificar legibilidad ni
rendimiento.

Evita: - Plantillas genéricas. - Cuadrículas de tarjetas repetitivas. -
Estética SaaS/dashboard. - Degradados morados. - Efectos sin función
narrativa. - Scroll hijacking agresivo. - Reproducción automática de
sonido. - 3D permanente que perjudique el rendimiento. - Contenido
inventado o afirmaciones biográficas sin evidencia.

## 2. Stack obligatorio y librerías

Usa: - Vite. - HTML semántico. - CSS moderno. - JavaScript modular, sin
framework de UI salvo que exista una razón técnica demostrable. - GSAP +
ScrollTrigger para animaciones y timelines. - Lenis para smooth
scrolling. - Spline para escenas 3D selectivas.

Opcionales y selectivos: - Lottie para microanimaciones vectoriales que
aporten valor. - Font Awesome para iconos funcionales puntuales. -
Three.js solo si una necesidad concreta (shaders, geometría procedural,
partículas o control 3D avanzado) no puede resolverse razonablemente con
Spline/CSS. No añadirlo por moda.

No dupliques responsabilidades entre librerías. Documenta por qué se
incorpora cualquier dependencia adicional.

## 3. Sistema visual

### Paleta

Define CSS custom properties con estos valores:

``` css
:root {
  --color-charcoal: #191916;
  --color-paper: #E8DDC8;
  --color-copper: #B8794F;
  --color-wood: #80614B;
  --color-stone: #A69A7E;
  --color-olive: #66705B;
}
```

Uso sugerido: - Carbón cálido: fondos principales. - Papel envejecido:
texto principal y superficies editoriales claras. - Cobre: acentos,
detalles, estados activos y énfasis. - Madera: superficies y elementos
secundarios. - Piedra: metadatos y visualización de datos. - Oliva:
evolución, crecimiento y estados de progreso.

No uses todos los colores en todas las salas. Construye variaciones de
sala conservando una identidad global. Asegura contraste accesible.

### Tipografía

Importa o configura: - **Bodoni Moda:** display editorial, grandes
titulares y cifras. - **Space Grotesk:** navegación, cuerpo, etiquetas y
datos. - **Instrument Serif:** citas, pensamientos y transiciones
expresivas.

Usa una escala tipográfica fluida con `clamp()`. Los titulares pueden
ser extremos y ocupar gran parte del viewport. El texto largo debe
mantener una anchura de lectura razonable. No uses la fuente display
para párrafos extensos.

### Lenguaje gráfico

-   Composiciones tipográficas asimétricas.
-   Grandes números y palabras como elementos arquitectónicos.
-   Recortes, capas, superposiciones y profundidad.
-   Texturas sutiles de papel, grano o materialidad.
-   Fotografías y documentos tratados como piezas de archivo.
-   Elementos procedurales discretos.
-   Contraste entre superficies oscuras inmersivas y páginas claras tipo
    documento.
-   Evita que cada sección tenga la misma plantilla.

## 4. Arquitectura narrativa

Construye estas salas, en este orden:

### Prólogo --- La entrada al archivo

Introducción tipográfica híbrida: comienza como una composición
tipográfica y se transforma en un espacio de museo. Revela "ARCHIVO
2026" y "Un año en construcción". La transición debe sentirse como
entrar en un archivo, no como una intro corporativa.

### Sala 01 --- El año en cifras

Presenta estadísticas y rankings disponibles con visualizaciones
editoriales. No inventes métricas. Separa claramente: - Datos
documentados. - Selecciones editoriales. - Interpretaciones. - Datos no
disponibles.

No muestres cifras de total de chats, mensajes, palabras, día más activo
o frecuencias exactas: no se dispone de la exportación completa de
conversaciones.

### Sala 02 --- La persona detrás de las conversaciones

Explora identidad intelectual, forma de aprender, estilo de interacción,
vocabulario, contradicciones y puntos ciegos. Las observaciones de
personalidad deben estar rotuladas como interpretaciones, no
diagnósticos ni verdades objetivas.

### Sala 03 --- El laboratorio

Presenta proyectos y evolución técnica: - ITHARA, videojuego 2D pixel
art. - TerriAlerta, propuesta/proyecto de hackatón de IA. - sistemastg,
modelo relacional de 26 tablas. - Flutter y aplicaciones didácticas. -
Aplicación de recomendaciones de ocio para Bucaramanga, Floridablanca y
Piedecuesta. - Laboratorios de Linux y redes. - Detector de
interacciones hostiles/acoso como idea/proyecto experimental. - MeanLab,
calculadora de promedio. - Otras exploraciones de desarrollo web, bases
de datos y herramientas.

No describas como terminado, desplegado o validado algo que solo aparece
como idea, práctica o prototipo. Los proyectos descartados (detector de
somnolencia, clasificador de calidad del sueño, detector de bugs) pueden
aparecer como ideas exploradas/descartadas, no como desarrollos
terminados.

### Sala 04 --- La vida fuera de la pantalla

Incluye únicamente intereses y experiencias documentadas: anime,
videojuegos, música, ejercicio, idiomas, objetivos personales y contexto
de estudio/trabajo. No inventes intimidad ni detalles sentimentales.

### Sala 05 --- Lo que no encajó

Muestra cambios de dirección, ideas abandonadas, proyectos pendientes y
contradicciones. Evita el tono de autoayuda. La intención es análisis
crítico, no convertir cada dificultad en una lección inspiradora.

### Sala 06 --- Enero / Diciembre

Comparación cualitativa con evidencia disponible. No simules una
comparación mensual cuantitativa. Indica que el contexto no tiene
información mensual suficiente para enero-marzo y que no hay una
exportación completa para medir la actividad anual.

### Epílogo --- La puerta hacia 2027

Cierre abierto: una puerta, umbral o espacio que sugiera continuidad
hacia 2027. No cerrar la historia con una moraleja absoluta. Recupera un
motivo visual del prólogo para dar unidad.

El iceberg de conversaciones puede aparecer como instalación interactiva
en la Sala 02. Las categorías divertidas/premios pueden ser una
exposición secundaria dentro de la experiencia, no una sala completa.

## 5. Interacción y movimiento

### Scroll híbrido

Combina: 1. Narrativa guiada mediante secuencias GSAP/ScrollTrigger. 2.
Exploración libre de objetos, piezas y detalles secundarios.

No bloquees permanentemente el scroll ni fuerces al usuario a recorrer
una secuencia lineal. El índice superior debe permitir saltar entre
salas.

### Lenis + GSAP

Integra Lenis con el ticker de GSAP de manera correcta. Evita doble
control del scroll y conflictos entre listeners. Configura
`ScrollTrigger.refresh()` cuando se carguen recursos que cambien
dimensiones. Comprueba que anclas, navegación y restauración de posición
funcionen.

### Animaciones

Usa: - Tipografía cinética en momentos narrativos importantes. -
Máscaras, reveals, clipping y transformaciones. - Parallax moderado. -
Transiciones entre salas con continuidad visual. - Microinteracciones
para objetos y controles. - Elementos que reaccionan al progreso del
scroll.

No animes todos los elementos. Alterna momentos de alta intensidad con
pausas visuales y lectura estable. La sorpresa debe ser intencional.

### Cursor

En desktop, crea un cursor personalizado con estela/partículas discretas
y estados contextuales (enlace, objeto interactivo, explorar).
Desactívalo en dispositivos táctiles y cuando `prefers-reduced-motion`
lo indique. No ocultes el cursor nativo si el custom cursor no está
inicializado correctamente.

### 3D selectivo

El 3D es importante, pero no protagonista permanente: - Una escena
destacada en el prólogo o entrada. - Una o dos apariciones adicionales
en momentos narrativos clave. - El resto del sitio debe funcionar con
tipografía, composición 2D, fotografía, CSS y motion design.

Usa Spline para escenas concretas. No cargues todas las escenas al
inicio. Lazy-load al aproximarse al viewport o al entrar a la sala.
Evita varias escenas 3D pesadas simultáneas. Proporciona fallback visual
estático si el embed no carga.

## 6. Sonido

Paisaje sonoro **ambiental**: - Drones suaves. - Texturas sonoras. -
Atmósferas discretas. - Transiciones sutiles y ocasionales.

Nunca reproduzcas audio automáticamente. Incluye un control visible para
activar/desactivar sonido y ajustar volumen. El usuario debe iniciar la
experiencia sonora de forma explícita. Respeta preferencias del
navegador y evita que el audio sea necesario para comprender el
contenido.

## 7. Navegación

Diseña una navegación superior minimalista y persistente: - Identidad
breve "ARCHIVO 2026". - Acceso al índice de salas. - Indicador de sala
actual/progreso. - Control de sonido. - Menú compacto si hace falta.

Debe ser discreta, legible y no competir con las composiciones. El
índice permite saltar libremente entre capítulos. En móvil, reorganiza
los controles sin perder funcionalidad.

## 8. Responsive y accesibilidad

La versión móvil debe ser una composición propia, no una reducción del
escritorio.

Requisitos: - Layouts verticales y tipografía adaptativa. - Gestos
táctiles equivalentes a hover. - No depender de cursor. - Escenas 3D
reducidas o sustituidas por fallback cuando sea necesario. - Controles
con áreas táctiles adecuadas. - HTML semántico y navegación por
teclado. - Estados de foco visibles. - Contraste suficiente. -
`prefers-reduced-motion`: reducir o eliminar animaciones no
esenciales. - Evitar scroll horizontal accidental. - Contenido legible
con zoom. - Audio opcional y controlable.

## 9. Rendimiento

Máxima experimentación visual no significa máxima carga.

Implementa: - Lazy loading de imágenes, fuentes y escenas. - Imágenes
optimizadas (WebP/AVIF cuando corresponda). - `srcset`/tamaños
adecuados. - Evitar animar propiedades que disparen layout
continuamente. - Preferir transform/opacity para animaciones
frecuentes. - Reducir partículas y efectos en móvil. - Pausar o
desmontar escenas fuera de pantalla. - Evitar múltiples canvas/WebGL
simultáneos. - Fallback estático para Spline. - Carga progresiva y
estados de carga sobrios. - Verificar errores de consola y memory
leaks. - Evitar dependencias innecesarias.

## 10. Arquitectura del proyecto

Organiza el proyecto de forma modular. Una estructura orientativa:

``` text
src/
  main.js
  styles/
    tokens.css
    base.css
    typography.css
    layout.css
    motion.css
    responsive.css
  components/
    navigation.js
    sound-control.js
    custom-cursor.js
    progress-indicator.js
  scenes/
    intro.js
    statistics.js
    identity.js
    laboratory.js
    personal.js
    contradictions.js
    comparison.js
    epilogue.js
  data/
    recap-content.js
  utils/
    motion-preferences.js
    lazy-scenes.js
    accessibility.js
public/
  images/
  audio/
  models/
```

Adapta la estructura si el proyecto ya existe. No sobrescribas archivos
útiles sin inspeccionarlos. Primero revisa el repositorio y sus
dependencias, identifica qué existe y luego implementa.

Mantén el contenido separado de la presentación. Los textos y datos
deben vivir en módulos de contenido para que puedan revisarse sin editar
animaciones.

## 11. Proceso de trabajo obligatorio

1.  Inspecciona el repositorio y el documento maestro.
2.  Resume brevemente la arquitectura actual y los archivos relevantes.
3.  Define un plan de implementación por etapas.
4.  Construye primero el sistema visual, navegación y estructura
    narrativa.
5.  Implementa una sala completa como patrón de calidad antes de
    replicar técnicas en las demás.
6.  Implementa las escenas 3D de forma selectiva y lazy-loaded.
7.  Integra Lenis, GSAP y ScrollTrigger correctamente.
8.  Añade responsive, accesibilidad y fallbacks.
9.  Ejecuta build y revisa errores.
10. Prueba desktop y móvil; corrige overflow, saltos de layout,
    animaciones defectuosas y problemas de interacción.
11. Entrega un resumen de archivos modificados, decisiones técnicas,
    pruebas realizadas y limitaciones pendientes.

No te detengas después de crear una maqueta superficial. Implementa una
experiencia navegable y coherente. Si una parte necesita assets externos
o una decisión que no puede inferirse, deja un placeholder deliberado y
documenta exactamente qué falta, sin inventarlo.

## 12. Criterios de aceptación

El proyecto se considera aceptable cuando: - La experiencia tiene
identidad visual propia y no parece una plantilla. - Las salas tienen
composiciones diferenciadas, no tarjetas repetidas. - La narrativa puede
recorrerse de forma guiada o libre. - La navegación permite saltar entre
capítulos. - El 3D aparece selectivamente y no bloquea la experiencia. -
El sonido no se reproduce automáticamente. - El sitio es funcional en
escritorio y móvil. - El contenido coincide con el documento maestro. -
Las interpretaciones se distinguen de los hechos. - No aparecen
estadísticas inventadas. - Hay fallbacks para escenas y animaciones. -
Respeta `prefers-reduced-motion`. - La compilación de Vite termina sin
errores y no hay errores relevantes en consola.

## 13. Dirección creativa final

La experiencia debe sentirse como entrar a un archivo que todavía está
vivo. El visitante no está viendo una lista de logros: está recorriendo
los rastros de un año, sus obsesiones, aprendizajes, proyectos, cambios
de dirección y preguntas abiertas.

No conviertas todo en épica. Deja espacio para el silencio, las
contradicciones y los fragmentos incompletos. El cierre no es una
conclusión definitiva: es una puerta hacia 2027.
