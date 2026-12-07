# SPEC-007 --- Unificación del Navbar

**Proyecto:** Rediseño web Fundación Mixta Politécnico Universidad del
Valle Yumbo\
**Versión:** 1.0\
**Estado:** Borrador para revisión\
**Tipo:** Especificación funcional y visual

------------------------------------------------------------------------

## 1. Propósito

Unificar la navegación principal del sitio mediante un único componente
Navbar compartido por todas las páginas.

La homepage ya cuenta con un Navbar nuevo y aprobado visualmente. Las
páginas internas todavía utilizan el Navbar anterior. El objetivo es
extender el diseño y comportamiento aprobados de la homepage al resto
del sitio, evitando duplicaciones y sin dañar las páginas que comparten
la navegación.

## 2. Objetivo

-   Utilizar un único componente Navbar en todo el sitio.
-   Mantener la apariencia aprobada en la homepage.
-   Garantizar que los enlaces y rutas actuales sigan funcionando.
-   Identificar visualmente la página activa.
-   Mantener el comportamiento responsive y el menú móvil.
-   Integrar el componente en los layouts existentes sin introducir
    cambios no solicitados en las páginas.

## 3. Alcance

### Incluido

-   Auditar el Navbar actual de la homepage y el Navbar antiguo de las
    páginas internas.
-   Identificar todos los layouts, páginas y componentes que utilizan
    cada versión.
-   Determinar la forma más segura de compartir un único Navbar.
-   Reutilizar el Navbar aprobado de la homepage como referencia visual
    y funcional.
-   Integrarlo en todas las páginas del sitio.
-   Verificar navegación, estado activo y comportamiento responsive.

### Fuera de alcance

-   Rediseñar el contenido o la estructura de las páginas internas.
-   Rediseñar el Footer.
-   Cambiar nombres, destinos o jerarquía de las rutas existentes.
-   Modificar el Hero o las secciones de las páginas.
-   Añadir nuevas páginas o enlaces.
-   Realizar una actualización general de Astro, Tailwind u otras
    dependencias.

## 4. Navegación aprobada

El Navbar debe conservar los siguientes elementos:

  Elemento              Destino
  --------------------- ------------------------
  Logo institucional    Página de inicio (`/`)
  Inicio                `/`
  Sobre Nosotros        `/about`
  Proyectos             `/projects`
  Estados Financieros   `/financial`

**Importante:** estas son las rutas acordadas para la navegación. Antes
de implementarlas, el agente debe comprobar cómo están definidas en el
enrutamiento real del proyecto y conservar los destinos funcionales
existentes si hay alguna diferencia.

## 5. Diseño visual

El diseño de referencia es el Navbar implementado y aprobado en la
homepage.

Debe conservar:

-   Logo institucional ubicado a la izquierda.
-   Enlaces de navegación alineados a la derecha en escritorio.
-   Fondo claro, coherente con la versión aprobada.
-   Tipografía, tamaños, espaciado, colores y proporciones del diseño
    existente.
-   Apariencia limpia y discreta, sin competir con el contenido de cada
    página.

No crear una nueva propuesta visual ni reinterpretar el Navbar. La tarea
consiste en reutilizar el diseño que ya fue aprobado.

## 6. Comportamiento

### 6.1 Navegación de escritorio

-   Los enlaces deben dirigir a las rutas correspondientes.
-   El logo debe permitir regresar a la página de inicio.
-   La página actual debe identificarse visualmente mediante un estado
    activo.
-   El estado activo debe ser consistente con la ruta actual.

### 6.2 Navegación móvil

-   Mantener el comportamiento responsive que ya tiene el Navbar
    aprobado.
-   Utilizar el menú compacto existente en la homepage.
-   Permitir abrir y cerrar el menú correctamente.
-   Al seleccionar un enlace, navegar a su destino y cerrar el menú
    cuando corresponda.
-   Evitar desbordamientos y superposición con el contenido.

### 6.3 Accesibilidad

-   Los enlaces y controles deben poder utilizarse con teclado.
-   El botón del menú móvil debe tener un nombre accesible y comunicar
    su estado.
-   Mantener indicadores visibles de foco.
-   No depender exclusivamente del color para comunicar el enlace
    activo.

## 7. Arquitectura e integración

El sitio utiliza Astro y navegación basada en rutas. El agente debe
revisar la arquitectura real antes de decidir dónde ubicar o cómo
integrar el componente.

La solución debe:

-   Mantener un único componente Navbar compartido.
-   Evitar mantener dos implementaciones independientes.
-   Respetar los layouts existentes.
-   Evitar alterar el orden, estructura o contenido de las páginas.
-   Mantener la separación entre componentes globales y componentes
    exclusivos de la homepage cuando corresponda.
-   No duplicar lógica de navegación en cada página.

Si la homepage utiliza actualmente un layout o componente exclusivo, el
agente debe evaluar cómo reutilizar el Navbar sin trasladar
accidentalmente otros elementos exclusivos de la homepage.

## 8. Restricciones críticas

1.  No modificar el Footer ni otros componentes compartidos.
2.  No rediseñar las páginas internas.
3.  No cambiar las rutas existentes.
4.  No eliminar componentes o archivos hasta comprobar que ya no tienen
    referencias.
5.  No introducir estilos globales que alteren otros elementos.
6.  No modificar el contenido de los Hero ni de las secciones.
7.  No instalar dependencias nuevas.
8.  Utilizar `pnpm` como gestor de paquetes.
9.  Si una modificación puede afectar la estructura o apariencia de
    otras páginas, detenerse y explicar el riesgo antes de continuar.

## 9. Plan de ejecución

### Fase 1 --- Auditoría

Antes de modificar código:

-   Localizar el Navbar nuevo de la homepage.
-   Localizar el Navbar antiguo.
-   Identificar todos los layouts y páginas que los utilizan.
-   Revisar cómo se determina la ruta activa.
-   Revisar el menú móvil y sus interacciones.
-   Identificar estilos globales y específicos relacionados con la
    navegación.
-   Registrar el estado inicial de las páginas.

En esta fase no realizar cambios.

### Fase 2 --- Plan de integración

Presentar un breve informe con:

-   Componentes y layouts afectados.
-   Estrategia propuesta para compartir el Navbar.
-   Archivos que se modificarían.
-   Riesgos identificados.
-   Forma de verificar que las páginas no sufran cambios ajenos al
    Navbar.

Esperar aprobación si la integración requiere cambios estructurales o
implica riesgos para otras páginas.

### Fase 3 --- Implementación

-   Reutilizar el diseño aprobado de la homepage.
-   Integrar un único Navbar compartido.
-   Retirar la implementación antigua únicamente después de verificar
    que ya no se utiliza.
-   Conservar las rutas y el comportamiento de navegación.
-   Asegurar el estado activo en cada página.
-   Mantener el menú móvil funcional.

### Fase 4 --- Validación

Comprobar:

-   Homepage.
-   Sobre Nosotros.
-   Proyectos.
-   Estados Financieros.

En cada página verificar:

-   Logo y enlaces.
-   Destinos correctos.
-   Estado activo.
-   Apariencia visual.
-   Comportamiento responsive.
-   Menú móvil.
-   Ausencia de errores en consola.

Ejecutar `pnpm build` y corregir los errores relacionados con la
implementación.

## 10. Criterios de aceptación

El trabajo se considera terminado cuando:

-   [ ] Todas las páginas utilizan el mismo componente Navbar.
-   [ ] El diseño coincide con el Navbar aprobado de la homepage.
-   [ ] Los cuatro enlaces y el logo funcionan correctamente.
-   [ ] La página actual se identifica visualmente.
-   [ ] El menú móvil funciona correctamente.
-   [ ] Ninguna página ha sufrido cambios no solicitados en su contenido
    o estructura.
-   [ ] El Footer continúa funcionando sin modificaciones.
-   [ ] No quedan implementaciones antiguas en uso ni duplicaciones
    innecesarias.
-   [ ] `pnpm build` finaliza correctamente.

## 11. Entregables

El agente debe entregar:

1.  Informe breve de auditoría.
2.  Estrategia de integración aplicada.
3.  Lista de archivos modificados y eliminados, con justificación.
4.  Páginas verificadas.
5.  Resultado de `pnpm build`.
6.  Riesgos o pendientes detectados.

------------------------------------------------------------------------

## 12. Instrucción final

El Navbar nuevo de la homepage es la referencia aprobada. El objetivo es
convertirlo en la navegación compartida del sitio, no crear un diseño
diferente.

**Prioridad principal:** unificar sin romper. No modificar otras
secciones ni aprovechar esta tarea para realizar refactorizaciones
ajenas al Navbar.
