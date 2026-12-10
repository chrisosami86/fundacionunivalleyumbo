# PROJECT-STATUS --- Estado del proyecto

**Proyecto:** Rediseño web Fundación Mixta Politécnico Universidad del
Valle Yumbo\
**Versión:** 1.0\
**Última actualización:** 10 de diciembre de 2026\
**Estado general:** En desarrollo\
**Documento vivo:** actualizar después de cada tarea aprobada o cambio
importante.

------------------------------------------------------------------------

## 1. Propósito

Este documento registra el estado actual del rediseño del sitio web de
la Fundación Mixta Politécnico Universidad del Valle Yumbo.

Su función es servir como bitácora del proyecto: dejar claro qué se ha
terminado, qué decisiones están aprobadas, qué falta por hacer y cuál es
el siguiente paso.

Los documentos SPEC describen los requisitos y decisiones de cada
trabajo. Este archivo resume el estado global y debe mantenerse
actualizado a medida que avance el proyecto.

## 2. Contexto técnico del proyecto

  Elemento             Estado / decisión
  -------------------- ---------------------------------------------
  Framework            Astro
  Estilos              Tailwind CSS y CSS nativo
  Animaciones          CSS nativo + Motion
  Gestor de paquetes   pnpm
  Despliegue           Vercel
  Tipo de sitio        Estático, sin backend, API ni base de datos
  Skill de diseño      `fundacion-univalle-design`
  Documentación        Carpeta `specs/`

### Reglas técnicas generales

-   Utilizar `pnpm`; no mezclar npm ni Yarn.
-   No incorporar backend, base de datos o API salvo que se apruebe un
    cambio de alcance.
-   Evitar dependencias innecesarias.
-   Respetar las rutas existentes de Astro.
-   No eliminar ni mover recursos sin comprobar sus referencias.
-   Evitar estilos globales que puedan afectar páginas o componentes
    compartidos.
-   Mantener coherencia con la Skill `fundacion-univalle-design`.

## 3. Dirección visual aprobada

-   **Concepto:** institucional impactante.
-   **Lenguaje visual:** dinámico y geométrico.
-   **Movimiento:** moderado.
-   **Paleta institucional:**
    -   Rojo carmín: `#CA1517`
    -   Blanco nieve: `#FFFEFE`
    -   Gris carbón: `#333333`
-   **Tipografía:** Switzer.
-   **Animaciones:** entradas suaves, desplazamientos moderados,
    revelado al scroll y respeto por `prefers-reduced-motion`.

La Fundación debe presentarse como una entidad que articula a la
Universidad del Valle, instituciones y comunidad para impulsar
oportunidades y contribuir al desarrollo de Yumbo.

Concepto de comunicación aprobado: **"Conectamos esfuerzos. Construimos
oportunidades."**

## 4. Estado de las páginas y componentes

  -----------------------------------------------------------------------
  Área                    Estado                  Observaciones
  ----------------------- ----------------------- -----------------------
  Homepage                Terminada y aprobada    Ocho secciones
                          visualmente             implementadas.

  Navbar compartido       Implementado            El nuevo Navbar de la
                                                  homepage se unificó
                                                  para las páginas del
                                                  sitio.

  Footer compartido       Implementado            Rediseñado y
                                                  reutilizado en las
                                                  páginas. Se eliminó el
                                                  enlace "Licencia".

  Estados financieros     Rediseñada y aprobada   Hero con imagen,
                          visualmente             documentos en
                                                  cuadrícula y lista de
                                                  archivos centralizada.

  Sobre nosotros          En desarrollo           Hero, esencia, identidad,
                                                  historia, objetivos y
                                                  equipo aprobados
                                                  visualmente. Pendiente
                                                  sección de cierre y
                                                  revisión integral.

  Proyectos               Pendiente de            No forma parte de las
                          revisión/rediseño       tareas terminadas hasta
                                                  ahora.

  Revisión integral del   Pendiente               Responsive, enlaces,
  sitio                                           accesibilidad,
                                                  animaciones,
                                                  rendimiento y
                                                  compilación.

  Validación de           Pendiente por partes    Confirmar datos,
  contenidos                                      cifras, textos,
  institucionales                                 imágenes y permisos de
                                                  publicación.
  -----------------------------------------------------------------------

### 4.1 Homepage

**Estado:** terminada y aprobada visualmente.

Secciones implementadas:

1.  Navbar.
2.  Hero.
3.  Líneas de acción.
4.  Proyectos destacados.
5.  Consejo Directivo.
6.  Impacto institucional.
7.  Historia resumida.
8.  CTA de cierre.
9.  Footer compartido.

La homepage tiene una dirección visual aprobada. No reabrir decisiones
de diseño ya aceptadas salvo que se detecte un error o el usuario
solicite un cambio.

**Pendiente:** incluir la homepage en la revisión integral final y
validar los contenidos institucionales que todavía no tengan
confirmación.

### 4.2 Navbar compartido

**Estado:** implementado según SPEC-007.

-   Se tomó como referencia el Navbar aprobado en la homepage.
-   Se unificó la navegación de las páginas.
-   Deben conservarse las rutas funcionales existentes.
-   El estado activo y el menú responsive forman parte de los
    requisitos.

**Pendiente de confirmación documental:** registrar el resultado final
de `pnpm build` y las pruebas completas de todas las rutas si todavía no
están documentadas.

### 4.3 Footer compartido

**Estado:** implementado y aprobado.

Contenido definido:

-   Identidad institucional y frase breve.
-   Dirección, teléfono, correo y Facebook.
-   Enlaces de navegación.
-   Términos y condiciones.
-   Política de privacidad.
-   Copyright institucional.

Se eliminó "Licencia" porque no se contaba con información suficiente
para confirmar su contenido o vigencia.

El Footer es compartido: cualquier modificación futura debe comprobarse
en todas las páginas que lo utilizan.

### 4.4 Estados financieros

**Estado:** rediseño implementado y aprobado visualmente.

Características aprobadas:

-   Hero gris carbón con fotografía a la derecha, capa oscura y
    degradado hacia el fondo.
-   En móvil, la fotografía puede ocultarse y permanecer el fondo gris.
-   Sección de documentos con fondo gris claro y detalles geométricos
    sutiles.
-   Tarjetas blancas organizadas en cuadrícula:
    -   Escritorio: tres columnas cuando el ancho lo permita.
    -   Tablet: dos columnas.
    -   Móvil: una columna.
-   Animaciones suaves para el Hero y las tarjetas.

#### Requisitos administrativos obligatorios

La contadora solicitó que:

1.  Los documentos se presenten del más reciente al más antiguo.
2.  Cada documento muestre su rango de años como nombre visible.

Rangos confirmados:

    Orden Nombre visible
  ------- ----------------
        1 `2025 - 2024`
        2 `2024 - 2023`
        3 `2023 - 2022`
        4 `2022 - 2021`
        5 `2021 - 2020`

Los archivos PDF se guardan en `public/documents/`. Los nombres
informados son:

-   `ESTADOS FINANCIEROS 2025 FMPUV`
-   `ESTADOS FINANCIEROS 2024 FMPUV`
-   `ESTADOS FINANCIEROS 2023 FMPUV`
-   `ESTADOS FINANCIEROS 2022 FMPUV`
-   `ESTADOS FINANCIEROS 2021 FMPUV`

La implementación utiliza una lista centralizada y un componente
reutilizable. Para incorporar un nuevo documento, el mantenimiento
esperado es copiar el PDF a `public/documents/` y agregar un elemento a
la lista con su periodo y archivo. No duplicar el componente ni alterar
la estructura de la página.

**Pendiente de confirmación documental:** registrar la verificación
final de las cinco descargas, las pruebas responsive y el resultado de
`pnpm build` si aún no se han anotado.

### 4.5 Sobre nosotros

**Estado:** en desarrollo. Las secciones implementadas hasta ahora están
aprobadas visualmente; falta construir la sección de cierre y realizar la
revisión integral de la página.

Secciones terminadas y aprobadas visualmente:

1. **Hero:** texto institucional a la izquierda y fotografía de la sede
a la derecha. Fondo gris claro diferenciado del Navbar y capa roja
desplazada hacia la derecha y abajo.
2. **Nuestra esencia:** presentación breve de quiénes somos y qué hace
la Fundación, organizada en dos bloques.
3. **Nuestra identidad:** misión y visión en tarjetas independientes,
seguidas de la sección de valores.
4. **Historia:** línea de tiempo con hitos desde 1994 hasta 2026,
separados cronológicamente. Incluye fotografías, imágenes ampliables en
popup y una estructura preparada para agregar nuevos hitos.
5. **Objetivos:** cinco objetivos institucionales en tarjetas numeradas.
6. **Equipo de trabajo:** presentación grupal y selector interactivo de
los 14 integrantes. En escritorio utiliza miniaturas verticales,
información del integrante y fotografía principal; en móvil utiliza una
vista compacta de una persona a la vez. Las fotografías principales y
miniaturas se encuentran en `public/images/empleados/` y
`public/images/empleados/foto_mini/`.

El selector de equipo utiliza nombres de presentación (primer nombre y
primer apellido), cargos y descripciones breves. Confirmar que la
Fundación cuenta con las autorizaciones necesarias para publicar
fotografías y datos del personal antes de la publicación definitiva.

**Pendiente:**

- Diseñar e implementar la sección de cierre de Sobre nosotros.
- Revisar la página completa en escritorio, tablet y móvil.
- Validar enlaces, animaciones, accesibilidad y consistencia visual.
- Confirmar el resultado de `pnpm build` después de los cambios de esta
  página.

No modificar las secciones ya aprobadas salvo que se detecte un error o
el usuario solicite un cambio.

## 5. Documentación del proyecto

Los siguientes documentos forman parte de la documentación del trabajo:

  -----------------------------------------------------------------------------------------------------------
  Documento                                                   Tema                    Estado
  ----------------------------------------------------------- ----------------------- -----------------------
  `SPEC-001-Project-Overview.md`                              Visión y alcance del    Creado
                                                              proyecto                

  `SPEC-002-Homepage.md`                                      Diseño y estructura de  Creado
                                                              la homepage             

  `SPEC-003-Interactions-and-Animations.md`                   Interacciones y         Creado
                                                              animaciones             

  `SPEC-004-Technical-Architecture.md`                        Arquitectura técnica    Creado

  `SPEC-005-Content-and-Assets.md`                            Contenidos y recursos   Creado

  `SPEC-006-Agent-Execution-and-Homepage-Implementation.md`   Auditoría e             Creado
                                                              implementación de       
                                                              homepage                

  `SPEC-007-Navbar-Unification.md`                            Unificación del Navbar  Creado

  `SPEC-008-Financial-Statements.md`                          Rediseño de Estados     Creado
                                                              financieros             

  `SPEC-009-About-Us.md`                                      Estructura y diseño de   Creado
                                                              Sobre nosotros          

  `PROJECT-STATUS.md`                                         Seguimiento global del  Este documento
                                                              proyecto                
  -----------------------------------------------------------------------------------------------------------

Los nombres y ubicaciones definitivas deben coincidir con los archivos
existentes en el repositorio. No crear duplicados si los documentos ya
están guardados con otro nombre equivalente.

## 6. Pendientes del proyecto

### Prioridad alta

-   [ ] Confirmar que `pnpm build` finaliza correctamente después de los
    cambios recientes.
-   [ ] Verificar todas las rutas con el Navbar compartido.
-   [ ] Verificar las cinco descargas de Estados financieros.
-   [ ] Revisar el comportamiento responsive de todas las páginas.

### Próximas tareas de diseño y contenido

-   [ ] Diseñar e implementar la sección de cierre de Sobre nosotros.
-   [ ] Revisar y aprobar la página Sobre nosotros completa.
-   [ ] Preparar el rediseño de Proyectos cuando el usuario termine de
    validar la información institucional y de los proyectos.
-   [ ] Validar textos, cifras, imágenes, logos, datos de contacto y
    permisos de publicación que estén pendientes.

### Revisión integral final

-   [ ] Revisar homepage, Sobre nosotros, Proyectos y Estados
    financieros.
-   [ ] Revisar Navbar y Footer en todas las páginas.
-   [ ] Revisar enlaces internos y externos.
-   [ ] Revisar responsive en escritorio, tablet y móvil.
-   [ ] Revisar animaciones y `prefers-reduced-motion`.
-   [ ] Revisar accesibilidad básica: navegación por teclado, foco,
    contraste y etiquetas.
-   [ ] Revisar carga y referencias de imágenes, fuentes y documentos.
-   [ ] Ejecutar `pnpm build`.
-   [ ] Registrar problemas conocidos y su resolución.

## 7. Decisiones que no deben perderse

1.  **No inventar información institucional.** Si un texto, cifra,
    cargo, alianza o resultado no está validado, debe quedar pendiente
    de confirmación.
2.  **Diferenciar entidades.** La Fundación Mixta Politécnico
    Universidad del Valle Yumbo no es la Fundación Universidad del
    Valle.
3.  **No alterar documentos financieros.** Los rangos visibles y el
    orden descendente son requisitos de la contadora.
4.  **Proteger componentes compartidos.** Los cambios en Navbar o Footer
    deben comprobarse en todas las páginas.
5.  **Respetar la arquitectura Astro.** No mover páginas ni archivos si
    eso puede alterar rutas.
6.  **Usar pnpm.** Mantener `pnpm-lock.yaml` y no mezclar gestores.
7.  **No reabrir diseños aprobados sin motivo.** Priorizar correcciones
    concretas y evitar agregar elementos decorativos innecesarios.
8.  **Separar diseño de validación de contenido.** Una página puede
    estar implementada y aprobada visualmente aunque algunos datos
    institucionales sigan pendientes de validación.

## 8. Próximo paso recomendado

Continuar con la sección de cierre de la página **Sobre nosotros**.
Construirla de forma aislada, sin modificar las secciones ya aprobadas.
Después, revisar la página completa y actualizar este documento.

La página **Proyectos** queda para una etapa posterior, porque el usuario
debe validar primero la información de los proyectos y sus contenidos.

## 9. Registro de actualizaciones

  -----------------------------------------------------------------------
  Fecha                               Actualización
  ----------------------------------- -----------------------------------
  2026-12-07                          Se registra el estado de homepage,
                                      Navbar, Footer y Estados
                                      financieros; se consolidan los
                                      SPEC-001 a SPEC-008 y los
                                      pendientes globales.

  2026-12-10                          Se actualiza el avance de Sobre
                                      nosotros: Hero, esencia, identidad,
                                      historia, objetivos y equipo
                                      aprobados visualmente. Queda
                                      pendiente la sección de cierre y
                                      la revisión integral de la página.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 10. Instrucción para agentes

Antes de comenzar una nueva tarea:

1.  Leer este `PROJECT-STATUS.md`.
2.  Leer el SPEC correspondiente a la tarea.
3.  Leer la Skill `fundacion-univalle-design`.
4.  Revisar el estado real del repositorio; este documento es una
    bitácora y puede necesitar actualización.
5.  No asumir que una tarea está técnicamente validada si no existe
    evidencia de pruebas o compilación.
6.  Al terminar una tarea aprobada, proponer la actualización de este
    documento con los cambios, validaciones y pendientes
    correspondientes.

**Este archivo debe mantenerse breve, preciso y actualizado. No
sustituye a los SPEC ni a la auditoría del código.**
