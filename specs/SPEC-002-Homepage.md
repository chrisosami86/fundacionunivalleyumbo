# SPEC-002 · Homepage

**Proyecto:** Rediseño web --- Fundación Mixta Politécnico Universidad
del Valle Yumbo\
**Identificador:** SPEC-002\
**Versión:** 1.0\
**Estado:** Borrador para revisión\
**Tipo:** Especificación funcional y de contenido de la página de
inicio\
**Documento relacionado:** SPEC-001 · Project Overview\
**Skill relacionada:** `fundacion-univalle-design`

------------------------------------------------------------------------

## 1. Propósito de la página

La página de inicio debe presentar de forma clara, atractiva y memorable
qué es la Fundación Univalle Yumbo, cuál es su propósito y qué papel
desempeña en el desarrollo del territorio.

Su mensaje central es que la Fundación **articula a la Universidad del
Valle, las instituciones y la comunidad para impulsar oportunidades y
contribuir al desarrollo de Yumbo**.

La página debe despertar el interés del visitante por conocer la
Fundación, explorar sus líneas de acción y proyectos, reconocer su
trayectoria y encontrar una forma de contacto.

No debe limitarse a ser un resumen de enlaces hacia las demás páginas.
Debe contar una historia institucional coherente y guiar al visitante
desde el propósito de la Fundación hasta sus iniciativas y resultados.

## 2. Objetivos de la página

1.  Comunicar desde el primer vistazo qué hace la Fundación y por qué
    existe.
2.  Explicar visualmente su papel articulador entre Universidad del
    Valle, instituciones y comunidad.
3.  Presentar sus principales líneas de acción.
4.  Dar protagonismo a tres proyectos relevantes y permitir descubrir
    otras iniciativas.
5.  Mostrar quiénes conforman el Consejo Directivo, utilizando la
    información y los logos institucionales validados.
6.  Comunicar el impacto de la Fundación mediante cifras verificables y
    contextualizadas.
7.  Resumir su trayectoria mediante hitos históricos representativos.
8.  Invitar al visitante a conocer los proyectos y a contactar a la
    Fundación.
9.  Facilitar el acceso a las páginas existentes: Sobre nosotros,
    Proyectos y Estados financieros.

## 3. Público de la página

La página debe atender a los públicos definidos en SPEC-001:

-   Comunidad de Yumbo.
-   Universidad del Valle.
-   Instituciones públicas y privadas.
-   Público general.

La organización del contenido debe permitir que cualquier visitante
comprenda el propósito institucional sin necesitar conocimientos previos
sobre la Fundación.

## 4. Estructura general

La página de inicio estará compuesta por las siguientes secciones, en
este orden:

1.  Navbar.
2.  Hero.
3.  Líneas de acción.
4.  Proyectos destacados.
5.  Consejo Directivo.
6.  Impacto institucional.
7.  Historia resumida.
8.  CTA de cierre.
9.  Footer.

La estructura busca conducir al visitante desde la comprensión del
propósito institucional hasta el conocimiento de sus acciones,
resultados y formas de contacto.

------------------------------------------------------------------------

## 5. Especificación de secciones

### 5.1 Navbar

**Propósito:** facilitar la navegación principal y mantener accesibles
las rutas más importantes del sitio.

**Elementos:**

-   Logotipo de la Fundación.
-   Inicio.
-   Sobre nosotros.
-   Proyectos.
-   Estados financieros.

**Comportamiento esperado:**

-   Permanecer visible durante el desplazamiento vertical de la página.
-   Permitir regresar a la parte superior al seleccionar Inicio o el
    logotipo.
-   Mostrar estados visuales para enlaces activos, hover y foco.
-   Adaptar la navegación a dispositivos móviles mediante un menú
    compacto.
-   No cubrir el contenido al navegar hacia secciones internas mediante
    anclas.

**Notas:**

-   No agregar rutas que no existan o que no hayan sido aprobadas.
-   El detalle de transiciones, estados y comportamiento móvil se
    especificará en SPEC-003.

### 5.2 Hero

**Propósito:** explicar de inmediato qué hace la Fundación y comunicar
su valor institucional.

**Composición aprobada:**

-   Texto y mensaje principal en el lado izquierdo.
-   Composición visual en el lado derecho.
-   Diseño amplio, moderno y protagonista.
-   Jerarquía tipográfica marcada.
-   Llamadas a la acción visibles.

**Dirección del mensaje:**

El contenido debe comunicar que la Fundación conecta a la Universidad
del Valle, las instituciones y la comunidad para impulsar oportunidades
y contribuir al desarrollo de Yumbo.

**Texto conceptual propuesto:**

Título: **«Conectamos esfuerzos. Construimos oportunidades.»**

Texto de apoyo: explicar brevemente que la Fundación articula
capacidades institucionales y comunitarias para impulsar iniciativas
educativas, sociales y territoriales.

Este texto es una propuesta de redacción y deberá validarse antes de
considerarse contenido institucional definitivo.

**Acciones propuestas:**

-   Conocer nuestros proyectos.
-   Conocer la Fundación.

Los enlaces deberán dirigir a destinos existentes y coherentes con el
contenido.

**Requisitos visuales:**

-   La composición debe ser impactante, sin sacrificar legibilidad.
-   El recurso visual derecho puede combinar fotografía institucional
    disponible, composición gráfica y geometría.
-   No es obligatorio utilizar fotografías si no aportan información o
    si no existen recursos adecuados.
-   No presentar imágenes generadas o de stock como registros reales de
    actividades de la Fundación.

### 5.3 Líneas de acción

**Propósito:** mostrar de forma sencilla los principales ámbitos en los
que trabaja la Fundación.

**Composición aprobada:**

-   Presentar tres líneas de acción principales.
-   Cada línea se mostrará mediante una card con icono o recurso
    gráfico, título y descripción breve.
-   Las cards tendrán un tratamiento visual destacado y coherente con la
    identidad institucional.
-   Pueden incorporar microinteracciones y animaciones moderadas.

**Contenido de cada card:**

1.  Nombre de la línea de acción.
2.  Descripción breve y comprensible.
3.  Icono o recurso visual relacionado.
4.  Acción para conocer más, cuando corresponda.

**Navegación y profundidad del contenido:**

No todas las líneas de acción necesitan una página independiente.

-   Si la información es breve, el enlace puede llevar a un apartado
    correspondiente dentro de «Sobre nosotros».
-   Si una línea requiere explicar varias actividades, programas o
    iniciativas, se podrá utilizar una vista de detalle reutilizable.
-   La decisión se tomará después de revisar el contenido real
    disponible.

**Pendiente de validación:**

-   Nombres definitivos de las tres líneas de acción.
-   Descripciones institucionales aprobadas.
-   Información adicional que determine si alguna línea necesita una
    vista de detalle.

No inventar nombres de líneas ni atribuir actividades sin respaldo
documental.

### 5.4 Proyectos destacados

**Propósito:** demostrar mediante ejemplos concretos cómo se materializa
la labor de la Fundación.

**Composición aprobada:**

-   Tres proyectos con mayor protagonismo visual.
-   Una presentación secundaria y más compacta para otros proyectos.
-   Cada proyecto debe tener una identificación clara y una descripción
    breve.
-   Incluir un enlace o acción para consultar más información.
-   Incorporar un enlace general hacia la página existente de Proyectos.

**Contenido de cada proyecto destacado:**

-   Nombre.
-   Descripción breve.
-   Objetivo o aporte principal.
-   Imagen o recurso gráfico, si está disponible y autorizado.
-   Enlace a información ampliada.

**Otros proyectos:**

Los proyectos adicionales podrán mostrarse en una lista, mosaico
compacto u otra composición secundaria que no compita visualmente con
los tres principales.

**Pendiente de validación:**

-   Selección definitiva de los tres proyectos destacados.
-   Orden de presentación.
-   Descripciones y resultados autorizados.
-   Disponibilidad y permisos de uso de fotografías.
-   Relación de otros proyectos que se mostrarán de forma secundaria.

La selección no debe basarse en suposiciones sobre importancia
institucional. Debe acordarse con información validada.

### 5.5 Consejo Directivo

**Propósito:** presentar visualmente las entidades que conforman el
Consejo Directivo, reforzando el carácter institucional de la Fundación.

**Composición aprobada:**

-   Título: **«Nuestro Consejo Directivo»**.
-   Cinta horizontal de logos.
-   Desplazamiento continuo y repetición visual de los logos.
-   Diseño limpio, con suficiente espacio entre marcas.

**Comportamiento esperado:**

-   Movimiento horizontal uniforme y sin saltos perceptibles.
-   Adaptación del tamaño de los logos a distintos dispositivos.
-   Presentación estática o movimiento reducido cuando el visitante así
    lo prefiera.
-   Los logos deben conservar sus proporciones y apariencia original.

**Restricciones de contenido:**

-   Utilizar archivos originales o versiones institucionales
    autorizadas.
-   No redibujar ni generar versiones aproximadas de los logos.
-   No denominar esta sección «Aliados» o «Patrocinadores» sin confirmar
    que esa descripción corresponde a la relación institucional.
-   La denominación «Consejo Directivo» se conserva porque así se
    identifica actualmente esta sección.

**Pendiente de validación:**

-   Confirmar que los integrantes y logos actuales siguen vigentes.
-   Confirmar la autorización y disponibilidad de los archivos
    originales.

### 5.6 Impacto institucional

**Propósito:** mostrar resultados concretos de la trayectoria y las
iniciativas de la Fundación mediante cifras verificables.

**Composición aprobada:**

-   Cifras grandes y visualmente protagonistas.
-   Etiquetas y descripciones breves.
-   Contexto suficiente para interpretar cada dato.
-   Animación de conteo al entrar la sección en el área visible.

**Contenido de cada indicador:**

-   Valor numérico.
-   Unidad, cuando corresponda.
-   Descripción del resultado.
-   Programa, proyecto o actividad relacionada.
-   Año o periodo al que corresponde.
-   Fuente o respaldo documental disponible.

**Reglas de presentación:**

-   No mostrar cifras sin contexto.
-   No combinar resultados de años o programas diferentes como si fueran
    un total acumulado.
-   No presentar datos históricos como resultados actuales.
-   El valor final debe seguir siendo visible aunque la animación no se
    ejecute.
-   No modificar cifras para producir un efecto visual más llamativo.

**Dato candidato identificado en el material institucional:**

Se menciona que la ampliación de cobertura del SENA en 2017 benefició a
1.135 jóvenes yumbeños. Este dato puede evaluarse para la sección, pero
debe verificarse contra el documento fuente y validarse antes de
publicarse.

**Pendiente de validación:**

-   Selección final de indicadores.
-   Fuente de cada cifra.
-   Periodo y contexto.
-   Autorización institucional para su publicación.

### 5.7 Historia resumida

**Propósito:** mostrar la trayectoria de la Fundación mediante una
selección de hitos representativos, sin convertir la página de inicio en
una cronología extensa.

**Composición aprobada:**

-   Presentación tipo línea de tiempo.
-   Selección de hitos importantes.
-   Años destacados y descripciones breves.
-   Animaciones al desplazarse por la sección.
-   Enlace para conocer la historia completa en «Sobre nosotros».

**Hitos candidatos identificados:**

  -----------------------------------------------------------------------
  Año                                 Hito
  ----------------------------------- -----------------------------------
  1994                                Constitución de la Fundación y
                                      gestión para impulsar la apertura
                                      de la sede Yumbo de la Universidad
                                      del Valle.

  1996                                Adquisición del terreno de 20
                                      hectáreas.

  2012                                Convenio para el programa Yumbeños
                                      Progresando.

  2015                                Gestión relacionada con la
                                      construcción y entrega de
                                      infraestructura universitaria.

  2017                                Ampliación de cobertura del SENA.

  2019                                Entrega del Plan Maestro de
                                      Educación 2020--2034 al municipio.
  -----------------------------------------------------------------------

Esta lista es una selección inicial basada en la información
institucional disponible. Los textos finales y la inclusión de cada hito
deben validarse antes de publicarse.

**Navegación:**

El enlace final debe dirigir a la página existente «Sobre nosotros», en
el apartado donde se encuentre la historia completa.

### 5.8 CTA de cierre

**Propósito:** cerrar la experiencia reforzando el mensaje institucional
e invitando al visitante a dar un siguiente paso.

**Enfoque aprobado:** combinar una invitación institucional con una
invitación participativa.

**Mensaje conceptual:**

**«El futuro de Yumbo se construye conectando esfuerzos.»**

Texto de apoyo propuesto: una frase breve sobre el valor de la
educación, la colaboración y las iniciativas que generan oportunidades
para el territorio.

**Acciones:**

-   Acción principal: **«Conoce nuestros proyectos»**.
-   Acción secundaria: **«Contáctanos»**.

**Dirección visual:**

-   Bloque visual de alto impacto.
-   Uso protagonista del rojo carmín como fondo o acento.
-   Tipografía grande y legible.
-   Geometría animada de forma sutil.
-   Contraste suficiente para mantener la lectura.
-   Los botones deben diferenciar claramente la acción principal y
    secundaria.

Los textos son propuestas conceptuales y deben revisarse antes de
considerarse definitivos.

### 5.9 Footer

**Propósito:** proporcionar información institucional y accesos útiles
al finalizar la página.

Se conservará la estructura del footer actual y se pulirá su
presentación visual.

**Distribución prevista:**

1.  Logotipo e identidad institucional.
2.  Información de contacto.
3.  Enlaces rápidos.
4.  Información legal.
5.  Franja inferior de derechos reservados.

**Mejoras visuales esperadas:**

-   Mejor distribución del espacio y alineación.
-   Iconografía consistente.
-   Presentación clara de redes sociales.
-   Separación visual entre el contenido principal y la franja de
    copyright.
-   Adaptación a columnas apiladas en dispositivos móviles.

**Información que debe revisarse:**

-   Dirección.
-   Teléfono y extensión.
-   Correo electrónico.
-   Redes sociales.
-   Enlaces de navegación.
-   Términos, política de privacidad y demás textos legales.
-   Año y razón social mostrados en el copyright.

No inventar ni actualizar datos institucionales sin confirmación.

------------------------------------------------------------------------

## 6. Reglas generales de contenido

1.  Utilizar lenguaje claro, institucional y cercano.
2.  Explicar las actividades en términos comprensibles para personas que
    no conocen la Fundación.
3.  Evitar textos extensos en la página de inicio; utilizar enlaces a
    información ampliada cuando sea necesario.
4.  No repetir el mismo mensaje en varias secciones sin aportar
    información nueva.
5.  No inventar datos, cifras, nombres de proyectos, fechas, alianzas ni
    resultados.
6.  Identificar como pendientes los contenidos que requieran validación
    institucional.
7.  Diferenciar claramente entre hechos documentados y propuestas de
    redacción.
8.  Mantener coherencia entre el mensaje central y el contenido de cada
    sección.

## 7. Reglas generales de experiencia

-   La navegación debe ser intuitiva y consistente.
-   El visitante debe poder reconocer qué elementos son interactivos.
-   Los enlaces deben conducir a destinos existentes y correctos.
-   Las animaciones no deben impedir la lectura ni bloquear el
    desplazamiento.
-   La página debe seguir siendo comprensible cuando el movimiento esté
    reducido o desactivado.
-   Las secciones deben conservar una jerarquía clara en pantallas
    pequeñas.
-   Las imágenes y recursos gráficos deben aportar contexto o reforzar
    el mensaje.

Los detalles técnicos de las interacciones y animaciones se
desarrollarán en SPEC-003.

## 8. Criterios de aceptación

La página de inicio cumplirá esta especificación cuando:

-   [ ] Incluya las nueve secciones en el orden establecido.
-   [ ] El hero comunique el propósito articulador de la Fundación.
-   [ ] La composición del hero presente texto a la izquierda y recurso
    visual a la derecha en los formatos donde sea adecuado.
-   [ ] Se presenten tres líneas de acción principales con contenido
    validado.
-   [ ] Las cards de líneas de acción dirijan al destino correspondiente
    según la profundidad del contenido.
-   [ ] Se destaquen tres proyectos y exista una presentación secundaria
    para otros proyectos.
-   [ ] La sección del Consejo Directivo utilice la denominación y los
    logos institucionales validados.
-   [ ] La sección de impacto muestre únicamente cifras verificadas y
    contextualizadas.
-   [ ] La historia presente una selección breve de hitos y enlace a la
    historia completa.
-   [ ] El CTA ofrezca acceso a proyectos y contacto.
-   [ ] El footer conserve la información institucional validada y tenga
    una presentación visual mejorada.
-   [ ] La navegación principal funcione en escritorio y móvil.
-   [ ] La página sea responsive y accesible.
-   [ ] Las animaciones respeten la Skill `fundacion-univalle-design` y
    las decisiones que se documenten en SPEC-003.
-   [ ] No se publique contenido institucional pendiente de validación
    como si fuera un hecho confirmado.

## 9. Pendientes para completar antes de la implementación

  -----------------------------------------------------------------------
  Pendiente                           Responsable de validación
  ----------------------------------- -----------------------------------
  Nombres y descripciones definitivas Fundación
  de las tres líneas de acción        

  Selección de los tres proyectos     Fundación / responsable del
  destacados                          contenido

  Listado de proyectos secundarios    Fundación

  Cifras de impacto, fuentes y        Fundación
  periodos                            

  Vigencia de integrantes y logos del Fundación
  Consejo Directivo                   

  Fotografías y permisos de uso       Fundación

  Textos definitivos del hero y CTA   Revisión conjunta

  Datos de contacto y textos legales  Fundación
  del footer                          
  -----------------------------------------------------------------------

Los pendientes de contenido no impiden definir la estructura ni comenzar
el diseño visual, pero sí deben resolverse antes de publicar la
información correspondiente.

## 10. Relación con otros documentos

-   **SPEC-001 · Project Overview:** define el contexto, los objetivos y
    el alcance general.
-   **SPEC-003 · Interactions & Animations:** especifica el
    comportamiento detallado de las interacciones y animaciones.
-   **SPEC-004 · Technical Architecture:** define la arquitectura
    técnica y organización de la implementación.
-   **SPEC-005 · Content & Assets:** organiza los textos, cifras, logos,
    fotografías y recursos gráficos.
-   **Skill `fundacion-univalle-design`:** establece las reglas visuales
    y los criterios comunes de construcción.

------------------------------------------------------------------------

**Fin de SPEC-002 · Homepage**
