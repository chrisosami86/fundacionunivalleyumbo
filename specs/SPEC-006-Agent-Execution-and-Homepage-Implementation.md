# SPEC-006 · Agent Execution & Homepage Implementation

**Proyecto:** Rediseño web de Fundación Mixta Politécnico Universidad del Valle Yumbo  
**Versión:** 1.0  
**Estado:** Instrucción de ejecución  
**Alcance:** Auditoría del repositorio e implementación de la página de inicio

---

## 1. Propósito

Este documento indica al agente cómo inspeccionar el proyecto existente, comprobar que la arquitectura y las dependencias son compatibles con los SPEC y la Skill, y comenzar la implementación del rediseño de la página de inicio.

El agente debe trabajar sobre el repositorio existente. No debe reconstruir el proyecto desde cero ni reemplazar tecnologías o contenido sin una razón técnica justificada.

## 2. Documentos que debe leer

Antes de modificar archivos, leer completos y aplicar en conjunto:

1. `SPEC-001-Project-Overview.md`
2. `SPEC-002-Homepage.md`
3. `SPEC-003-Interactions-and-Animations.md`
4. `SPEC-004-Technical-Architecture.md`
5. `SPEC-005-Content-and-Assets.md`
6. Skill `fundacion-univalle-design`

La Skill define cómo diseñar y construir; los SPEC definen qué debe construirse, su alcance, comportamiento y restricciones.

### 2.1 Resolución de decisiones

Si encuentra diferencias entre documentos, no debe inventar una solución silenciosamente. Debe identificarlas y aplicar estas decisiones ya acordadas:

- La estrategia definitiva de animaciones es **CSS nativo + Motion**.
- Se debe retirar `@midudev/tailwind-animations` cuando se haya comprobado que no quedan referencias que dependan de él.
- **No incorporar GSAP** en esta etapa.
- El gestor de paquetes oficial es **pnpm**. Usar `pnpm` para instalar, actualizar y ejecutar scripts.
- El sitio es estático: no añadir backend, API, base de datos, autenticación ni CMS.
- La primera página que se rediseñará es la **página de inicio**. Las páginas «Sobre nosotros», «Proyectos» y «Estados financieros» quedan fuera del rediseño actual.
- La estructura oficial de carpetas es la definida en SPEC-004, pero cualquier reorganización debe preservar las rutas públicas y el funcionamiento de las páginas existentes.

En particular, SPEC-001 y SPEC-003 pueden conservar menciones anteriores a la selección de librería de animación. Para esta implementación prevalece la decisión más reciente documentada en SPEC-004 y confirmada por el usuario: CSS + Motion.

## 3. Fase 1 — Auditoría obligatoria del repositorio

Antes de cambiar código, inspeccionar el proyecto y registrar un diagnóstico breve.

### 3.1 Estructura y rutas

- Revisar el árbol completo del proyecto, especialmente `src/`, `public/`, `components/`, `layouts/`, `pages/` y `styles/`, si existen.
- Identificar cuál archivo genera actualmente la ruta `/`.
- Identificar cómo se generan las rutas de «Sobre nosotros», «Proyectos» y «Estados financieros».
- Identificar layouts, componentes compartidos y componentes específicos de cada página.
- Detectar componentes duplicados, código repetido, estilos globales y dependencias entre componentes.
- Revisar imports, alias y convenciones de nombres.
- No asumir que la estructura actual coincide con la estructura propuesta en SPEC-004.

**Cuidado con el enrutamiento de Astro:** mover archivos dentro de `src/pages/` puede cambiar las URLs. La página de inicio debe continuar respondiendo en `/`. No crear una ruta `/home` accidentalmente ni mover páginas internas fuera de su ruta actual.

Si la estructura oficial necesita una adaptación para encajar con el enrutamiento de Astro, proponer la variante más segura y documentar la razón antes de realizar movimientos importantes. No sacrificar rutas para conseguir que el árbol de carpetas se vea idéntico al diagrama.

### 3.2 Dependencias y entorno

Inspeccionar:

- `package.json`.
- `pnpm-lock.yaml`.
- Versión de Node.js y configuración del entorno, incluyendo `.nvmrc`, `engines` o archivos equivalentes si existen.
- Configuración de Astro.
- Configuración de Tailwind CSS y Vite.
- Scripts disponibles.
- Dependencias directas y relevantes dependencias transitivas.

Comprobar qué versión está realmente instalada; no deducirla únicamente del rango declarado en `package.json`.

Antes de actualizar:
1. Ejecutar y registrar el estado actual de instalación y compilación.
2. Identificar actualizaciones compatibles y cambios mayores que requieran migración.
3. Revisar las referencias a `@midudev/tailwind-animations` en código y configuración.
4. Evaluar la compatibilidad de Motion con la versión y configuración actual de Astro.
5. Presentar cualquier actualización mayor o cambio que pueda afectar otras páginas antes de aplicarlo.

No actualizar todo indiscriminadamente. No cambiar Astro, Tailwind o Node a una versión mayor solo porque exista una versión más nueva. Mantener el archivo `pnpm-lock.yaml` y no generar `package-lock.json` ni `yarn.lock`.

### 3.3 Recursos y contenidos

Inspeccionar `public/` y sus archivos sin moverlos inicialmente.

La organización conocida incluye:

```text
public/
├── documents/
└── images/
    ├── after_school/
    ├── jovenes_emprendedores/
    └── la_4_para_la_u/
```

Las carpetas de proyectos se crearon copiando imágenes; los originales no fueron eliminados ni sus rutas cambiadas. Por eso:

- Pueden existir imágenes duplicadas entre la raíz de `images/` y las nuevas carpetas.
- Revisar las rutas que utiliza actualmente el sitio.
- Inspeccionar visualmente los recursos antes de asignarles un uso.
- No asumir que una copia nueva ya reemplaza al original.
- No renombrar, mover ni eliminar recursos durante la primera implementación salvo necesidad justificada y revisión de referencias.
- No inventar descripciones, fechas, resultados, nombres de proyectos, integrantes o relaciones institucionales.
- No presentar fotografías de stock o generadas como registros reales de la Fundación.

Comprobar la existencia y las variantes de logos y fuentes Switzer. Si faltan archivos o no se puede verificar su vigencia, registrar el pendiente y utilizar una alternativa visual segura sin inventar ni reconstruir la marca.

### 3.4 Estado inicial

Antes de modificar:
- Ejecutar la compilación de producción con el comando disponible de pnpm.
- Registrar errores o advertencias preexistentes.
- Comprobar visualmente la página actual en escritorio y móvil, si el entorno permite ejecutarla.
- Identificar errores que ya existían para no atribuirlos al rediseño.

No ocultar ni corregir silenciosamente errores ajenos al alcance sin documentarlos.

## 4. Fase 2 — Informe de auditoría y plan de trabajo

Al terminar la inspección, elaborar un resumen corto que incluya:

1. Estructura actual y archivo que genera `/`.
2. Estado de la compilación inicial.
3. Versiones instaladas de Node, Astro, Tailwind y dependencias relevantes.
4. Uso actual de `@midudev/tailwind-animations`.
5. Viabilidad de incorporar Motion sin añadir frameworks de interfaz.
6. Componentes que pueden reutilizarse y duplicidades detectadas.
7. Recursos disponibles para la página de inicio.
8. Pendientes que impiden publicar contenido real.
9. Cambios de estructura y dependencias que propone realizar.

El agente puede continuar con la implementación si los cambios son locales, reversibles y no comprometen rutas, contenido ni páginas fuera de alcance. Si encuentra un bloqueo que pueda provocar pérdida de información, cambio de URLs, migración mayor o modificación de otras páginas, debe detener únicamente esa decisión y solicitar confirmación, explicando el motivo.

## 5. Fase 3 — Preparación técnica

Una vez completada la auditoría:

- Adoptar la estructura de SPEC-004 de forma incremental.
- Crear únicamente las carpetas necesarias para implementar la página de inicio y los elementos compartidos.
- Mantener `src/pages/index.astro` o el punto de entrada equivalente que actualmente resuelva `/`, salvo que exista una razón técnica documentada para cambiarlo.
- Centralizar componentes que realmente se compartan, como Navbar, Footer, botones y elementos UI.
- Mantener los componentes exclusivos de la página de inicio separados de los componentes compartidos. Resolver su ubicación de forma compatible con el enrutamiento de Astro.
- Evitar extraer cada fragmento de marcado a un componente sin una responsabilidad clara.
- Mantener las páginas internas existentes funcionando y sin rediseñarlas.
- Mantener los recursos públicos y sus rutas válidas.

### 5.1 Animaciones

Implementar la estrategia aprobada:

- CSS nativo para transiciones, hover, focus y movimientos sencillos.
- Motion para animaciones que requieran lógica, secuencias o aparición al entrar en pantalla.
- Importar Motion solo en los componentes o módulos que lo utilicen.
- No incorporar React o Vue únicamente para utilizar Motion.
- Retirar `@midudev/tailwind-animations` únicamente después de migrar sus usos y verificar que no quedan referencias.
- No instalar GSAP.

Todas las animaciones deben respetar `prefers-reduced-motion`. El contenido debe permanecer visible y funcional aunque JavaScript o una animación no se ejecuten.

## 6. Fase 4 — Implementación de la página de inicio

Rediseñar únicamente la página de inicio, siguiendo el orden y requisitos de SPEC-002:

1. Navbar.
2. Hero.
3. Líneas de acción.
4. Proyectos destacados.
5. Consejo Directivo.
6. Impacto institucional.
7. Historia resumida.
8. CTA de cierre.
9. Footer.

Aplicar las interacciones de SPEC-003 y las reglas visuales de la Skill.

### 6.1 Contenido pendiente de validación

SPEC-002 identifica información que debe validarse con la Fundación: nombres y descripciones de líneas de acción, selección de proyectos destacados, proyectos secundarios, cifras y fuentes, vigencia de integrantes y logos del Consejo Directivo, fotografías y permisos, textos definitivos del hero y CTA, datos de contacto y textos legales del footer.

Estos pendientes **no impiden implementar la estructura visual**, pero sí impiden presentar esos datos como hechos confirmados.

Cuando falte contenido:
- Utilizar únicamente información documentada y suficientemente respaldada.
- Mantener textos conceptuales que los SPEC identifican como propuestas, sin presentarlos como contenido institucional aprobado.
- Dejar identificados los campos pendientes en el código o en un archivo de datos claramente organizado.
- No publicar cifras, nombres, logos o resultados inventados.
- No rellenar secciones con contenido ficticio para que parezcan completas.

Si no existe suficiente información validada para construir una sección sin inventar, implementar una estructura visual neutra o dejarla preparada y documentar el pendiente.

### 6.2 Diseño y responsive

- Respetar la dirección «Institucional impactante», dinámica y geométrica.
- Aplicar la paleta `#CA1517`, `#FFFEFE`, `#333333` y la tipografía Switzer si los archivos están disponibles.
- Mantener movimiento moderado y jerarquía visual clara.
- Diseñar y verificar escritorio, tableta y móvil.
- Mantener contraste, foco visible, navegación por teclado y semántica HTML.
- No ocultar el contenido esencial detrás de animaciones.
- Optimizar imágenes y evitar cambios de tamaño que produzcan saltos de diseño.

## 7. Límites de alcance y protección del proyecto

El agente NO debe:

- Rediseñar «Sobre nosotros», «Proyectos» ni «Estados financieros».
- Cambiar sus contenidos, estilos o componentes visuales salvo un ajuste compartido estrictamente necesario para que la web siga funcionando.
- Eliminar páginas, rutas, archivos, imágenes o documentos existentes.
- Cambiar URLs o nombres de archivos sin autorización.
- Añadir backend, API, base de datos, CMS o autenticación.
- Instalar dependencias por preferencia personal o popularidad.
- Cambiar la identidad visual o reconstruir logos.
- Inventar información institucional.
- Reemplazar recursos existentes por imágenes generadas o de stock presentadas como fotografías reales.
- Sobrescribir configuraciones o archivos de entorno sin inspeccionarlos.
- Incluir secretos, tokens o credenciales en el código o en los informes.

Si necesita modificar un componente compartido utilizado por otras páginas, debe comprobar su impacto y conservar el comportamiento anterior en las páginas fuera de alcance.

## 8. Fase 5 — Verificación

Después de implementar, ejecutar las comprobaciones disponibles:

### 8.1 Técnicas

- `pnpm build`.
- Comprobar errores de compilación y consola.
- Comprobar que `/` carga correctamente.
- Comprobar que las rutas existentes de las otras tres páginas siguen funcionando.
- Revisar enlaces internos, imágenes, fuentes y documentos PDF.
- Comprobar que no quedan referencias a `@midudev/tailwind-animations` si se retiró.
- Confirmar que Motion no se carga globalmente sin necesidad.
- Revisar que no se hayan generado archivos de bloqueo de otro gestor.

### 8.2 Visuales y funcionales

- Revisar la página completa en escritorio, tableta y móvil.
- Probar navbar, menú móvil, enlaces, botones y anclas.
- Verificar las nueve secciones y su orden.
- Verificar que no haya desbordamiento horizontal ni contenido tapado por el navbar.
- Verificar la cinta de logos y los contadores únicamente si hay datos y recursos validados.
- Probar movimiento reducido.
- Confirmar que el contenido sigue visible si JavaScript no ejecuta una animación.
- Revisar que las páginas fuera de alcance no hayan sufrido cambios visuales accidentales.

No afirmar que una comprobación pasó si no se ejecutó.

## 9. Entregables del agente

Al terminar, entregar:

1. **Resumen de auditoría:** estado inicial, riesgos y decisiones técnicas.
2. **Resumen de cambios:** carpetas, componentes, archivos y dependencias modificadas.
3. **Página de inicio implementada:** siguiendo SPEC-002, SPEC-003 y la Skill.
4. **Resultado de validaciones:** comandos ejecutados y resultado real.
5. **Pendientes de contenido:** información que falta validar con la Fundación.
6. **Riesgos o decisiones aplazadas:** cualquier asunto que requiera aprobación.

No basta con entregar una captura o una explicación: el resultado principal debe estar implementado en el repositorio.

## 10. Condición de finalización

La tarea se considera terminada cuando:

- El agente inspeccionó el proyecto antes de modificarlo.
- La página de inicio está rediseñada y responde a las nueve secciones definidas.
- La estructura y los componentes siguen SPEC-004 sin romper el enrutamiento de Astro.
- La estrategia CSS + Motion está aplicada de forma selectiva.
- Se respeta la identidad y la Skill.
- No se inventó contenido institucional.
- Las otras páginas siguen funcionando y permanecen fuera del rediseño.
- La compilación de producción termina correctamente o sus fallos quedan claramente identificados como bloqueos preexistentes o pendientes.
- Se entrega el informe final con cambios y pruebas.

---

**Instrucción final al agente:** primero comprende el proyecto real; después adapta la arquitectura con cuidado y construye la página de inicio. Los SPEC y la Skill son la guía, pero el repositorio existente es la fuente de verdad sobre su estructura y funcionamiento actual. No sacrifiques estabilidad, veracidad ni rendimiento para completar visualmente una sección.
