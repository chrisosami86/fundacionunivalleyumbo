# SPEC-010 — Rediseño de la página Proyectos

**Proyecto:** Rediseño web Fundación Mixta Politécnico Universidad del Valle Yumbo  
**Versión:** 1.0  
**Estado:** Borrador para revisión  
**Tipo:** Especificación funcional, visual, de contenido y técnica

---

## 1. Propósito

Diseñar una experiencia que permita conocer los proyectos de la Fundación de forma clara y ordenada, sin concentrar toda la información en una única página extensa.

La solución tendrá dos niveles:

1. Una página de catálogo (`/projects`) que presente los proyectos de manera resumida.
2. Una página de detalle independiente para cada proyecto, con información ampliada, fotografías, galería y demás contenido disponible.

Esta arquitectura debe facilitar la exploración y permitir incorporar nuevos proyectos en el futuro.

## 2. Objetivos

- Presentar el portafolio de proyectos de la Fundación.
- Dar mayor protagonismo a **Los de la 4 para la U**, por su relevancia y continuidad.
- Evitar una página de catálogo excesivamente larga.
- Permitir que cada proyecto tenga espacio suficiente para explicar su propósito, actividades, evolución y resultados.
- Aprovechar fotografías y documentos institucionales auténticos.
- Mantener una estructura reutilizable para incorporar proyectos futuros.
- Preservar la veracidad de la información institucional.

## 3. Alcance

### Incluido

- Rediseño de la página de catálogo `/projects`.
- Creación de páginas de detalle para los proyectos confirmados.
- Componentes reutilizables para tarjetas, encabezados, galerías y bloques de contenido, según convenga a la arquitectura existente.
- Navegación entre catálogo y páginas de detalle.
- Presentación de fotografías, información, aliados, evolución y resultados cuando existan datos verificados.
- Adaptación responsive y accesibilidad básica.
- Integración con Navbar y Footer compartidos.

### Fuera de alcance

- Crear backend, API o base de datos.
- Incorporar sistemas de administración de contenido.
- Inventar proyectos, cifras, resultados, fechas, aliados o participantes.
- Publicar datos pendientes de validación como si fueran definitivos.
- Modificar el Navbar o Footer compartidos.
- Rediseñar otras páginas del sitio.
- Instalar dependencias nuevas sin necesidad justificada y aprobación.

## 4. Proyectos identificados

El siguiente inventario es una base de trabajo, no una afirmación de que estos sean todos los proyectos de la Fundación. Antes de cerrar el catálogo se debe confirmar si existen otras iniciativas que deban aparecer.

### 4.1 Los de la 4 para la U

**Tratamiento:** proyecto principal y protagonista del catálogo.

Información disponible:

- Iniciativa creada por la Fundación junto con el Área de Extensión y Proyección Social de la Universidad del Valle, sede Yumbo.
- Orientada al fortalecimiento de competencias integrales en niños y jóvenes de instituciones educativas de la comuna 4 de Yumbo.
- Su enfoque incluye formación académica, habilidades para la vida, orientación vocacional y acercamiento a la educación superior.
- Integra actividades relacionadas con ciencia, tecnología, ingeniería, arte y matemáticas (enfoque STEM+), entre otras líneas formativas.
- Se lanzó como piloto en 2023 y ha continuado desarrollándose en años posteriores.

**Requisitos de presentación:**

- Debe tener mayor jerarquía visual que los demás proyectos.
- La página de detalle debe permitir explicar su propósito, población participante, metodología, actividades, aliados y evolución por años.
- Puede incluir una línea de tiempo o sección de evolución cuando existan hitos documentados.
- Los resultados y cifras solo se publicarán después de verificar periodo, definición, denominador y fuente.
- No asumir que los datos de 2023 y 2024 describen la situación actual.

### 4.2 Chiquigenios

**Tratamiento:** iniciativa vinculada a Los de la 4 para la U. No crear una página independiente en esta primera versión, salvo que el usuario lo decida posteriormente.

Información disponible:

- En material anterior aparece como **Chiquilegos / Club de Robótica**.
- El usuario indica que actualmente se denomina **Chiquigenios**.
- Se ha descrito como una iniciativa formativa para niños y niñas pequeños, relacionada con robótica y aprendizaje mediante el juego.
- En el material consultado aparece una alianza con Fundación Único.

**Pendiente de validación:**

- Nombre vigente y forma oficial de escribirlo.
- Relación histórica entre Chiquilegos, Club de Robótica y Chiquigenios.
- Vigencia de la alianza y actividades actuales.
- Descripción y fotografías que puedan publicarse.

En la página de Los de la 4 para la U podrá presentarse como una iniciativa o componente relacionado, siempre que el vínculo y el nombre vigente sean confirmados.

### 4.3 Camino a la U

**Tratamiento:** proyecto secundario con página de detalle propia.

Información disponible:

- Programa de preparación para las pruebas Saber 11 (PreICFES), orientación vocacional y acompañamiento hacia la educación superior.
- La Universidad del Valle participa en su desarrollo.
- El usuario indica que la Fundación también participa.

**Pendiente de validación:**

- Alcance exacto de la participación de la Fundación.
- Ediciones, duración, población beneficiaria y cobertura.
- Actividades y resultados que puedan atribuirse al programa.
- Fotografías y documentos disponibles.

No atribuir a la Fundación actividades o resultados que correspondan exclusivamente a la Universidad u otros aliados.

### 4.4 Jóvenes Innovadores

**Tratamiento:** proyecto secundario con página de detalle propia.

Información disponible:

- Se ha identificado una iniciativa relacionada con la Alcaldía de Yumbo, la Universidad del Valle, sede Yumbo, y la Fundación.
- Material interno de 2024 menciona formación de competencias empresariales y habilidades blandas para un grupo de emprendedores.
- También existe información pública sobre una convocatoria denominada Jóvenes Innovadores 2024, relacionada con fortalecimiento de emprendimientos juveniles.

**Pendiente de validación:**

- Confirmar si la iniciativa descrita en el material interno corresponde a la misma convocatoria pública o a una etapa/componente diferente.
- Precisar el papel de cada institución.
- Confirmar población beneficiaria, actividades, fechas y resultados.
- Determinar qué fotografías y recursos pueden utilizarse.

No mezclar información de programas o etapas diferentes hasta confirmar su relación.

## 5. Arquitectura de información y rutas

### 5.1 Catálogo de proyectos

Ruta: `/projects`

Objetivo: permitir que el visitante identifique rápidamente las iniciativas y acceda a la información ampliada.

Estructura propuesta:

1. **Hero de proyectos:** presentación breve de la labor de la Fundación a través de sus proyectos, con título y descripción concisos.
2. **Proyecto destacado: Los de la 4 para la U:** tratamiento visual principal, imagen representativa, descripción resumida y enlace a su página de detalle.
3. **Otros proyectos:** tarjetas para Camino a la U y Jóvenes Innovadores. Cada tarjeta incluye nombre, imagen, descripción breve y enlace de detalle. La composición debe adaptarse si se incorporan más proyectos.
4. **Cierre / CTA:** invitación institucional coherente con el resto del sitio. Utilizar destinos existentes y verificados.

Chiquigenios se mostrará dentro del contexto de Los de la 4 para la U si se confirma su relación y denominación vigente. No debe presentarse como proyecto independiente por defecto.

### 5.2 Páginas de detalle

Rutas propuestas:

- `/projects/los-de-la-4-para-la-u`
- `/projects/camino-a-la-u`
- `/projects/jovenes-innovadores`

Cada página debe utilizar una estructura visual común, pero permitir secciones específicas según la naturaleza y la información disponible de cada proyecto.

Estructura base propuesta:

1. Hero del proyecto: nombre, descripción breve y fotografía representativa.
2. Contexto y propósito: qué es el proyecto y qué necesidad aborda.
3. Objetivos: únicamente los documentados o confirmados.
4. Desarrollo y actividades: metodología, líneas de trabajo y actividades.
5. Participantes y alcance: población a la que se dirige, sin cifras no verificadas.
6. Aliados y participación institucional: precisar el papel de cada entidad.
7. Evolución o hitos: incluir cronología cuando existan fechas y acontecimientos confirmados.
8. Resultados e impacto: solo datos verificables y contextualizados.
9. Galería fotográfica: imágenes auténticas, con textos alternativos descriptivos.
10. Navegación hacia otros proyectos o regreso al catálogo.

No es obligatorio mostrar todas las secciones en todos los proyectos. Si no existe información suficiente para una sección, se omite; no se rellena con texto genérico.

## 6. Dirección visual

Mantener la dirección visual aprobada para el sitio:

- Concepto: institucional impactante.
- Lenguaje: editorial, dinámico y geométrico.
- Movimiento: moderado.
- Rojo carmín: `#CA1517`.
- Blanco: `#FFFEFE`.
- Gris carbón: `#333333`.
- Tipografía: Switzer.
- Animaciones: CSS nativo + Motion, siguiendo la Skill `fundacion-univalle-design`.

### Catálogo

- Los de la 4 para la U debe distinguirse claramente como proyecto principal.
- Los proyectos secundarios deben tener una presentación consistente entre sí.
- Evitar que todas las tarjetas tengan el mismo peso visual.
- Mantener descripciones breves para facilitar la exploración.
- Evitar que la página se convierta en una sucesión de bloques extensos.

### Páginas de detalle

- Dar protagonismo a fotografías institucionales auténticas.
- Utilizar una composición editorial que combine texto, fotografía y recursos gráficos.
- Alternar fondos claros y oscuros solo cuando ayude a organizar el contenido.
- Las galerías deben integrarse visualmente con el resto de la página.
- Mantener una jerarquía tipográfica clara y lectura cómoda.

No utilizar imágenes generadas o de stock como si fueran registros reales de las actividades de la Fundación.

## 7. Contenido, fotografías y fuentes

Fuentes de trabajo identificadas:

- Presentación institucional `página web.pptx`.
- Información oficial publicada por la Universidad del Valle sobre Los de la 4 para la U y Camino a la U.
- Información pública de la Alcaldía de Yumbo sobre Jóvenes Innovadores 2024.
- Fotografías y documentos institucionales disponibles en el repositorio del proyecto o suministrados por el usuario.

Reglas obligatorias:

- Diferenciar información interna, información pública y datos confirmados por el usuario.
- No presentar información preliminar como resultado definitivo.
- No combinar datos de años distintos sin indicar el periodo.
- No atribuir a la Fundación el trabajo de un aliado sin evidencia.
- Verificar permisos de uso de fotografías antes de publicar.
- No inventar testimonios, nombres, cargos, cifras ni historias de participantes.
- Si falta información, marcarla como pendiente y continuar con las secciones respaldadas.

## 8. Requisitos de interacción, responsive y accesibilidad

- Las tarjetas deben tener un área de interacción clara y enlaces accesibles.
- El usuario debe poder regresar fácilmente al catálogo desde una página de detalle.
- Las galerías deben ser utilizables con teclado cuando tengan controles interactivos.
- No depender exclusivamente del color para comunicar información.
- Incluir textos alternativos útiles en las imágenes.
- Mantener contraste suficiente e indicadores de foco visibles.
- En escritorio, aprovechar composiciones editoriales y galerías amplias.
- En tablet, reorganizar columnas y espaciados.
- En móvil, priorizar una columna, textos legibles y controles cómodos.
- Evitar desbordamientos, imágenes deformadas y textos cortados.
- Respetar `prefers-reduced-motion`.

## 9. Integración técnica y restricciones

- Mantener Astro y Tailwind según la arquitectura existente.
- Utilizar `pnpm`.
- No instalar dependencias nuevas sin necesidad justificada.
- No incorporar backend, API ni base de datos.
- Reutilizar Navbar y Footer compartidos sin modificarlos.
- Respetar las convenciones de rutas y componentes del repositorio.
- Seguir la Skill `fundacion-univalle-design`.
- Evitar estilos globales que afecten otras páginas.
- No mover ni eliminar recursos sin comprobar sus referencias.
- Mantener los datos de cada proyecto organizados de forma que sea sencillo agregar o actualizar proyectos.
- No implementar una página de detalle para Chiquigenios en esta fase.

## 10. Plan de ejecución para el agente

### Fase 1 — Auditoría

Antes de modificar código:

1. Revisar la página actual `/projects` y las rutas existentes.
2. Inspeccionar la estructura de páginas, layouts y componentes.
3. Revisar los recursos disponibles en `public/images/` y otras carpetas pertinentes.
4. Identificar fotografías específicas de cada proyecto.
5. Revisar la presentación `página web.pptx` y los materiales del repositorio disponibles.
6. Identificar qué contenido está respaldado y qué datos siguen pendientes.
7. Comprobar cómo se implementan actualmente las rutas dinámicas o páginas de detalle en Astro, si existen.
8. Presentar un informe de auditoría y un plan de implementación.

No modificar código durante esta fase.

### Fase 2 — Preparación

- Confirmar el inventario inicial de proyectos que aparecerá en el catálogo.
- Definir la estructura de rutas y componentes según las convenciones existentes.
- Separar contenido confirmado de contenido pendiente.
- Identificar las imágenes que se utilizarán en cada página.
- Proponer cómo organizar los datos para facilitar el mantenimiento.
- Consultar al usuario antes de publicar datos no confirmados o cambiar el alcance.

### Fase 3 — Implementación

1. Construir el catálogo `/projects`.
2. Implementar el tratamiento destacado de Los de la 4 para la U.
3. Implementar las tarjetas de los proyectos secundarios confirmados.
4. Crear las páginas de detalle de los proyectos incluidos en el alcance.
5. Incorporar contenido y fotografías disponibles y verificadas.
6. Implementar galerías y secciones específicas cuando el material lo permita.
7. Integrar navegación, Navbar y Footer compartidos.
8. Implementar responsive, accesibilidad y animaciones moderadas.

### Fase 4 — Validación

Comprobar:

- El catálogo presenta correctamente los proyectos incluidos.
- Los de la 4 para la U tiene mayor jerarquía visual.
- Cada tarjeta conduce a la página de detalle correcta.
- Las páginas de detalle funcionan al acceder directamente por su URL.
- Las galerías cargan las imágenes correctas.
- No hay enlaces rotos ni recursos inexistentes.
- La información no contiene cifras, fechas o atribuciones inventadas.
- Navbar y Footer compartidos funcionan correctamente.
- El diseño funciona en escritorio, tablet y móvil.
- Se respeta `prefers-reduced-motion`.
- No se han modificado otras páginas.
- `pnpm build` finaliza correctamente.

## 11. Criterios de aceptación

- [ ] `/projects` funciona como catálogo y no concentra el detalle completo de todos los proyectos.
- [ ] Los de la 4 para la U tiene mayor protagonismo visual.
- [ ] Los proyectos secundarios se presentan mediante tarjetas resumidas.
- [ ] Cada proyecto del alcance tiene una ruta de detalle propia.
- [ ] Las tarjetas enlazan a las rutas correctas.
- [ ] Las páginas de detalle utilizan una estructura visual común y contenido adaptado a cada proyecto.
- [ ] Chiquigenios aparece vinculado a Los de la 4 para la U únicamente cuando se confirme su relación y nombre vigente.
- [ ] No se crea una página independiente para Chiquigenios en esta fase.
- [ ] Las galerías utilizan fotografías disponibles y autorizadas.
- [ ] No se publican datos pendientes como hechos confirmados.
- [ ] La página permite incorporar proyectos adicionales sin rehacer toda su estructura.
- [ ] Navbar y Footer compartidos funcionan sin modificaciones.
- [ ] El diseño es responsive y contempla accesibilidad básica.
- [ ] No se han modificado páginas ajenas al alcance.
- [ ] `pnpm build` finaliza correctamente.

## 12. Entregables

El agente debe presentar:

1. Informe de auditoría.
2. Inventario de proyectos incluidos y contenido pendiente.
3. Estructura de rutas y componentes implementados.
4. Lista de archivos creados y modificados.
5. Relación de imágenes utilizadas y su procedencia.
6. Verificación de enlaces entre catálogo y páginas de detalle.
7. Páginas y tamaños de pantalla comprobados.
8. Resultado de `pnpm build`.
9. Riesgos y pendientes detectados.

## 13. Instrucción final

La página Proyectos debe funcionar como una puerta de entrada al trabajo de la Fundación: el catálogo ofrece una visión rápida y las páginas individuales permiten conocer cada iniciativa en profundidad.

Prioridades:

1. Mantener la información institucional veraz y contextualizada.
2. Dar protagonismo a Los de la 4 para la U.
3. Separar el catálogo de las páginas de detalle.
4. Utilizar fotografías auténticas y contenido respaldado.
5. Construir una estructura reutilizable y fácil de mantener.
6. Mantener coherencia visual y técnica con las páginas ya aprobadas.

No asumir que el inventario de proyectos está completo. No inventar información. Si un dato no está confirmado, identificarlo como pendiente. Implementar exclusivamente la página Proyectos y sus páginas de detalle definidas en este SPEC. No modificar Navbar, Footer ni otras páginas compartidas. Presentar la auditoría y el plan antes de comenzar a modificar código, y esperar la revisión del usuario al finalizar.
