---
description: Guía de identidad visual, diseño de interfaces, experiencia
  de usuario, animaciones y criterios de implementación para la web de
  la Fundación Mixta Politécnico Universidad del Valle Yumbo. Aplicar al
  diseñar o construir componentes y páginas del sitio.
name: fundacion-univalle-design
---

# Skill: fundacion-univalle-design

## 1. Propósito

Esta skill establece las reglas visuales y de experiencia de usuario
para la web de la **Fundación Mixta Politécnico Universidad del Valle
Yumbo**.

Su objetivo es mantener una identidad institucional coherente, moderna,
impactante y memorable. La web debe comunicar con claridad qué hace la
Fundación y despertar el interés de sus visitantes por conocer su labor.

La Fundación debe presentarse como una entidad que **articula a la
Universidad del Valle, las instituciones y la comunidad para impulsar
oportunidades y contribuir al desarrollo de Yumbo**.

Esta skill define **cómo diseñar y construir**. Los contenidos,
requisitos funcionales y alcance de cada página se especificarán en
documentos SPEC independientes.

## 2. Principios de diseño

### 2.1 Dirección visual

-   **Concepto:** institucional impactante.
-   **Estética:** moderna, dinámica, geométrica y profesional.
-   **Personalidad:** sólida, cercana, activa y comprometida con el
    territorio.
-   **Movimiento:** moderado. Las animaciones deben aportar intención y
    continuidad, no distraer.
-   **Jerarquía:** mensajes principales contundentes, textos secundarios
    breves y llamadas a la acción visibles.
-   **Composición:** alternar espacios amplios, bloques de color,
    imágenes, tipografía de gran escala y elementos geométricos.
-   **Claridad:** cada sección debe tener un propósito comunicativo
    identificable.

La web debe sentirse institucional, pero no rígida ni anticuada. Debe
evitar tanto la apariencia de una plantilla gubernamental tradicional
como la de una página comercial genérica.

### 2.2 Principio de comunicación

No diseñar secciones únicamente para llenar espacio. Cada sección debe
ayudar a responder alguna de estas preguntas:

1.  ¿Quién es la Fundación?
2.  ¿Qué hace y cuál es su propósito?
3.  ¿Cómo conecta a la Universidad del Valle, las instituciones y la
    comunidad?
4.  ¿Qué iniciativas impulsa o apoya?
5.  ¿Qué resultados e impacto puede demostrar?
6.  ¿Cómo puede el visitante conocer más o ponerse en contacto?

Usar lenguaje directo, comprensible e institucional. Evitar frases
grandilocuentes que no expliquen una actividad concreta.

## 3. Identidad visual

### 3.1 Paleta institucional

Utilizar como base la paleta definida en el documento de identidad
visual:

  -----------------------------------------------------------------------
  Color                   Código                  Uso recomendado
  ----------------------- ----------------------- -----------------------
  Rojo carmín             `#CA1517`               Color de acento,
                                                  llamadas a la acción,
                                                  detalles destacados y
                                                  bloques de énfasis.

  Blanco nieve            `#FFFEFE`               Fondo principal,
                                                  superficies limpias y
                                                  contraste.

  Gris carbón             `#333333`               Texto principal, fondos
                                                  oscuros y secciones de
                                                  contraste.
  -----------------------------------------------------------------------

Reglas:

-   El blanco debe proporcionar aire y legibilidad.
-   El gris carbón puede utilizarse para secciones de contraste y
    textos.
-   El rojo debe tener presencia reconocible, pero no cubrir
    indiscriminadamente toda la interfaz.
-   No introducir nuevos colores de marca sin justificación o
    aprobación.
-   Los colores auxiliares para estados, gráficos o visualizaciones
    deben ser discretos y mantener suficiente contraste.

### 3.2 Tipografía

-   **Familia institucional:** Switzer.
-   Utilizar los archivos de fuente proporcionados por el proyecto,
    incluyendo los pesos disponibles.
-   Definir una escala tipográfica consistente para títulos, subtítulos,
    cuerpo, etiquetas y textos auxiliares.
-   Usar títulos grandes y expresivos en secciones protagonistas.
-   Mantener los párrafos cortos y cómodos de leer.
-   Evitar usar demasiados pesos o tamaños diferentes en una misma
    sección.

No sustituir Switzer por otra familia sin una razón técnica y
aprobación.

### 3.3 Logotipo y recursos de marca

-   Utilizar los archivos originales del logotipo y respetar sus
    proporciones.
-   No reconstruir, deformar, recolorear ni aplicar efectos que alteren
    el logo.
-   Mantener un área de protección suficiente alrededor de la marca.
-   No utilizar logos de entidades externas como decoración.
-   La cinta de logos debe conservar la denominación **«Nuestro Consejo
    Directivo»** mientras esa sea la relación institucional confirmada.
    No presentarlos como patrocinadores o aliados si esa relación no
    está verificada.

## 4. Composición y lenguaje gráfico

### 4.1 Geometría

Utilizar formas geométricas como recurso de identidad y movimiento:

-   Líneas, marcos, círculos, arcos, diagonales y bloques.
-   Recortes y máscaras para fotografías.
-   Fondos con patrones geométricos sutiles.
-   Elementos de conexión que puedan sugerir articulación entre actores.

La geometría debe apoyar el contenido y no competir con él. Evitar
fondos recargados, patrones de alto contraste detrás de textos o adornos
sin función.

### 4.2 Espaciado y estructura

-   Mantener una retícula consistente y alineaciones claras.
-   Utilizar contenedores con ancho máximo para facilitar la lectura.
-   Dar suficiente espacio entre secciones.
-   Evitar que todos los bloques tengan exactamente la misma
    composición.
-   Alternar composiciones de texto e imagen, fondos claros y oscuros, y
    elementos de distinta escala para generar ritmo visual.
-   Mantener consistencia en radios, bordes, sombras y separación entre
    componentes.

Los valores concretos de espaciado, breakpoints y dimensiones se
definirán en el sistema de diseño o en las Specs técnicas. No inventar
valores contradictorios entre componentes.

### 4.3 Imágenes

-   Priorizar fotografías reales de la Fundación, sus proyectos,
    actividades, comunidad y sede universitaria cuando estén disponibles
    y autorizadas.
-   No presentar imágenes generadas o de stock como si documentaran
    actividades reales de la Fundación.
-   Si faltan fotografías, utilizar recursos ilustrativos o imágenes de
    apoyo claramente tratados como material conceptual, hasta que se
    consigan imágenes institucionales.
-   No inventar eventos, personas, instalaciones, resultados ni
    contextos en imágenes.
-   Mantener una dirección fotográfica coherente: natural, humana,
    luminosa y documental.
-   Usar recortes intencionales y proporciones consistentes dentro de
    cada grupo de componentes.
-   Optimizar las imágenes para evitar afectar la carga de la página.

## 5. Componentes de interfaz

### 5.1 Navbar

Comportamiento definido para la página de inicio:

-   Permanecer visible mientras el usuario hace scroll.
-   Mantener una apariencia limpia y legible.
-   Conservar el logotipo y la navegación principal.
-   Adaptarse a pantallas pequeñas mediante un menú móvil.
-   Definir estados claros de enlace activo, hover y foco.
-   Si cambia de apariencia al desplazarse, hacerlo con una transición
    breve y discreta.
-   Evitar que el navbar tape los títulos o el contenido al navegar a
    anclas.

La navegación debe reflejar las páginas existentes: Inicio, Sobre
nosotros, Proyectos y Estados financieros. No agregar rutas que no estén
definidas en el alcance aprobado.

### 5.2 Botones y enlaces

-   Diferenciar visualmente la acción principal de las acciones
    secundarias.
-   Utilizar el rojo carmín para acciones principales cuando exista
    contraste suficiente.
-   Mantener etiquetas breves y orientadas a la acción.
-   Definir estados hover, focus, active y disabled.
-   Las áreas interactivas deben ser cómodas de pulsar, especialmente en
    móvil.
-   No usar botones para acciones que realmente sean navegación;
    utilizar enlaces semánticos.

### 5.3 Cards

-   Utilizar cards para agrupar información relacionada, no como
    solución automática para todo contenido.
-   Mantener jerarquía clara entre título, descripción y acción.
-   Usar iconos coherentes y de estilo consistente.
-   Las cards interactivas deben comunicar que se pueden abrir.
-   Evitar animaciones exageradas, escalados grandes o sombras
    excesivas.
-   Si una card representa una línea de acción, su destino depende de la
    extensión del contenido: ancla dentro de «Sobre nosotros» si la
    información es breve, o vista de detalle reutilizable si requiere
    desarrollo amplio.

### 5.4 Iconografía

-   Mantener una sola familia visual de iconos.
-   Preferir iconos simples, reconocibles y consistentes.
-   No mezclar estilos outline, filled y 3D sin una decisión visual
    explícita.
-   Los iconos deben reforzar el significado del texto, no sustituir
    información esencial.

### 5.5 Footer

Tomar como base el footer existente y pulirlo, sin reconstruirlo
innecesariamente.

Distribución prevista:

1.  Logotipo e identidad institucional.
2.  Información de contacto.
3.  Enlaces rápidos.
4.  Información legal.
5.  Franja inferior de derechos reservados.

Mejoras esperadas:

-   Mejor distribución y alineación.
-   Iconografía consistente.
-   Presentación clara de redes sociales.
-   Separación visual entre el contenido del footer y el copyright.
-   Adaptación a columnas apiladas en móvil.

Verificar los datos de contacto, enlaces, redes y textos legales antes
de publicarlos. No inventar información faltante.

## 6. Animaciones e interacciones

### 6.1 Filosofía de movimiento

El movimiento debe ser **moderado, fluido y significativo**.

-   Animar para guiar la atención, explicar relaciones o dar
    continuidad.
-   Preferir transiciones suaves y entradas progresivas.
-   Evitar que cada elemento se mueva constantemente.
-   No bloquear ni secuestrar el scroll.
-   No retrasar la lectura o la interacción para completar una
    animación.
-   Mantener una alternativa funcional cuando JavaScript o una animación
    no esté disponible.

### 6.2 Animaciones de entrada

Se pueden utilizar:

-   Aparición gradual con opacidad.
-   Desplazamientos cortos.
-   Revelado mediante máscaras o recortes.
-   Secuencias escalonadas para grupos de elementos.
-   Transformaciones geométricas sutiles.

No animar todos los elementos de una sección con el mismo efecto y al
mismo tiempo. Establecer un elemento protagonista y acompañarlo con
entradas secundarias.

### 6.3 Animaciones al hacer scroll

-   Activar las animaciones cuando la sección o el elemento entre en el
    área visible.
-   Evitar repetir innecesariamente la animación cada vez que el usuario
    sube y baja.
-   No fijar el scroll ni obligar al usuario a avanzar a una velocidad
    determinada.
-   En dispositivos de menor capacidad, reducir efectos costosos.
-   Respetar `prefers-reduced-motion`.

### 6.4 Contadores de impacto

Para las cifras institucionales:

-   Animar el conteo desde un valor inicial hasta el valor real al
    entrar en pantalla.
-   Mostrar siempre el valor final en el contenido HTML, incluso si la
    animación no se ejecuta.
-   No alterar, redondear ni exagerar cifras para mejorar el efecto.
-   Acompañar cada cifra de su contexto, programa y año cuando
    corresponda.
-   No presentar resultados históricos como acumulados actuales.

### 6.5 Cinta de logos del Consejo Directivo

-   Desplazamiento horizontal continuo y uniforme.
-   Repetición visual sin saltos perceptibles.
-   Movimiento lento, no invasivo.
-   Pausar al pasar el cursor cuando sea apropiado.
-   Evitar flechas o controles si la cinta es puramente informativa.
-   En móvil, adaptar el ritmo y el tamaño de los logos.
-   Respetar la preferencia de movimiento reducido; ofrecer una
    presentación estática cuando corresponda.
-   Utilizar logos originales y autorizados. No sustituirlos por
    versiones aproximadas generadas.

### 6.6 Microinteracciones

Se permiten transiciones sutiles en:

-   Botones.
-   Enlaces.
-   Cards interactivas.
-   Iconos de navegación.
-   Elementos de la cinta de logos.

Las microinteracciones deben reforzar la respuesta de la interfaz y no
convertirse en decoración excesiva.

## 7. Responsive y accesibilidad

### 7.1 Responsive

Diseñar desde una estructura adaptable, no reducir simplemente la
versión de escritorio.

-   En escritorio, aprovechar composiciones amplias de texto, imagen y
    geometría.
-   En tablet, reorganizar columnas sin perder jerarquía.
-   En móvil, priorizar lectura, navegación simple y acciones fáciles de
    alcanzar.
-   Evitar desbordamientos horizontales.
-   Adaptar tamaños tipográficos, márgenes, imágenes y animaciones según
    el espacio disponible.
-   Las cintas y elementos horizontales deben seguir siendo utilizables
    en pantallas pequeñas.

### 7.2 Accesibilidad

-   Mantener contraste suficiente entre texto y fondo.
-   Utilizar HTML semántico y jerarquía correcta de encabezados.
-   Proporcionar textos alternativos útiles para imágenes informativas.
-   No depender exclusivamente del color o del movimiento para
    transmitir información.
-   Garantizar navegación por teclado y estados de foco visibles.
-   Usar etiquetas accesibles en controles y enlaces.
-   Respetar `prefers-reduced-motion`.
-   Evitar texto demasiado pequeño y bloques extensos de párrafos.

## 8. Rendimiento y criterios técnicos

La implementación actual utiliza:

-   **Astro** como framework principal.
-   **Tailwind CSS** para estilos.
-   Una librería de animaciones CSS ya utilizada en el proyecto, cuya
    identidad y conveniencia deben revisarse antes de decidir si se
    conserva o reemplaza.

Reglas:

-   No cambiar el stack tecnológico sin una razón técnica y aprobación.
-   Antes de incorporar una librería de animación nueva, evaluar si los
    efectos pueden resolverse con CSS o con las herramientas ya
    instaladas.
-   Evitar añadir dependencias por efectos que puedan implementarse de
    forma sencilla y mantenible.
-   Priorizar HTML renderizado por el servidor y añadir JavaScript solo
    donde la interacción lo requiera.
-   Mantener componentes reutilizables y responsabilidades claras.
-   Evitar cargar scripts o imágenes innecesariamente.
-   Optimizar imágenes, fuentes y recursos.
-   Evitar animar propiedades que provoquen recálculos de layout de
    forma continua cuando existan alternativas más eficientes.
-   Probar la experiencia en escritorio y móvil.

La elección final de la librería de animación y la arquitectura de
componentes se documentará en las Specs técnicas. Esta skill no impone
una dependencia específica.

## 9. Criterios de contenido y veracidad

La web debe comunicar con claridad el papel articulador de la Fundación,
pero no debe atribuirle actividades, relaciones o resultados sin
respaldo documental.

-   No inventar cifras, fechas, convenios, beneficiarios, alianzas,
    proyectos o datos de contacto.
-   Conservar el año y el contexto de los resultados históricos.
-   Diferenciar hechos confirmados, contenido pendiente de validación y
    propuestas de redacción.
-   No presentar a las entidades del Consejo Directivo como
    patrocinadores o aliados si esa relación no está confirmada.
-   No presentar fotografías ilustrativas como evidencia documental.
-   Si falta información, dejar constancia del dato pendiente en lugar
    de completarlo por inferencia.

## 10. Aplicación a la página de inicio

La estructura aprobada para la página principal es:

1.  **Navbar fijo:** permanece visible durante el scroll.
2.  **Hero:** mensaje institucional a la izquierda y composición visual
    a la derecha.
3.  **Líneas de acción:** tres cards principales. Si el contenido es
    breve, conducen a apartados de «Sobre nosotros»; si es extenso,
    conducen a una vista de detalle reutilizable.
4.  **Proyectos destacados:** tres proyectos protagonistas y una
    presentación secundaria para las demás iniciativas.
5.  **Consejo Directivo:** cinta horizontal de logos en movimiento
    continuo.
6.  **Impacto institucional:** cifras verificables con animación de
    conteo y contexto.
7.  **Historia resumida:** selección de hitos importantes y enlace para
    conocer la historia completa en «Sobre nosotros».
8.  **CTA de cierre:** combina un mensaje institucional con dos
    acciones: conocer los proyectos y contactar a la Fundación.
9.  **Footer:** versión pulida del footer existente.

### 10.1 Hero

-   Composición de dos áreas: texto a la izquierda y recurso visual a la
    derecha.
-   Mensaje claro sobre qué hace la Fundación.
-   Debe comunicar su papel como articuladora entre Universidad del
    Valle, instituciones y comunidad.
-   Incluir acciones claras para profundizar en la labor institucional.
-   Evitar un hero genérico que solo contenga un eslogan sin explicar el
    propósito.

### 10.2 Líneas de acción

-   Mostrar tres líneas principales.
-   Cada card debe tener título, explicación breve, icono o recurso
    visual y una acción.
-   No asumir que todas necesitan una página independiente.
-   Reutilizar una plantilla de detalle cuando una línea requiera más
    contenido.

### 10.3 Proyectos

-   Destacar tres proyectos principales, elegidos según la información
    institucional validada.
-   Presentar los demás en un formato secundario y compacto.
-   Las tarjetas deben explicar brevemente el propósito de cada
    iniciativa y permitir conocer más.
-   No inventar un orden de importancia institucional.

### 10.4 Consejo Directivo

-   Mantener el título «Nuestro Consejo Directivo».
-   Utilizar los logos que aparecen en el material institucional
    disponible, sujetos a validación de vigencia y autorización.
-   No cambiar la naturaleza de la relación institucional.

### 10.5 Impacto

-   Utilizar cifras verificables, grandes y legibles.
-   Mostrar siempre contexto y año.
-   Animar el conteo al entrar en pantalla, sin ocultar el valor final.
-   No mezclar cifras históricas de distintos programas como si fueran
    un total acumulado.

### 10.6 Historia resumida

-   Mostrar únicamente hitos representativos.
-   Utilizar una presentación visual de línea de tiempo, con animaciones
    discretas al hacer scroll.
-   Incluir un enlace a la historia completa.
-   La cronología completa pertenece a «Sobre nosotros», no a la
    portada.

### 10.7 CTA de cierre

Combinar el enfoque institucional con una invitación participativa.

-   Mensaje que refuerce la idea de que el futuro de Yumbo se construye
    conectando esfuerzos.
-   Acción principal: **Conoce nuestros proyectos**.
-   Acción secundaria: **Contáctanos**.
-   Utilizar un bloque visual de alto impacto, preferiblemente con el
    rojo carmín como fondo o acento dominante.
-   Incorporar geometría animada de forma sutil.
-   Mantener el texto como protagonista.

### 10.8 Footer

-   Conservar la estructura actual de identidad, contacto, enlaces
    rápidos y legal.
-   Pulir alineaciones, iconografía, espaciado y responsive.
-   Verificar la información antes de publicarla.

## 11. Lo que esta skill no define

Esta skill no sustituye las Specs del proyecto. No debe utilizarse como
única fuente para decidir:

-   El texto definitivo de cada sección.
-   La selección final de los proyectos destacados.
-   Las cifras institucionales que se publicarán.
-   Las rutas, datos y funcionalidades detalladas de cada página.
-   La estructura exacta de carpetas y componentes.
-   La librería definitiva de animaciones.
-   Los criterios de aceptación funcionales de cada requisito.

Estos elementos deben quedar definidos en los documentos SPEC
correspondientes.

## 12. Lista de validación para el agente

Antes de dar por terminado un componente o sección, comprobar:

-   [ ] ¿Respeta la paleta y la tipografía institucional?
-   [ ] ¿Mantiene la dirección visual institucional impactante, moderna
    y geométrica?
-   [ ] ¿Comunica una idea clara y no es solo decoración?
-   [ ] ¿Tiene jerarquía visual y espaciado coherentes?
-   [ ] ¿Las animaciones son moderadas y tienen una función?
-   [ ] ¿Respeta la preferencia de movimiento reducido?
-   [ ] ¿Funciona correctamente con teclado y lectores de pantalla?
-   [ ] ¿Se adapta a escritorio, tablet y móvil?
-   [ ] ¿Evita dependencias y JavaScript innecesarios?
-   [ ] ¿El contenido, las cifras, los logos y las imágenes están
    respaldados y correctamente identificados?
-   [ ] ¿Mantiene coherencia con los demás componentes del sitio?

**Regla final:** ante una decisión visual no especificada, elegir la
alternativa más clara, accesible, ligera y coherente con la identidad
institucional. No inventar contenido ni alterar decisiones ya aprobadas;
si una decisión afecta el alcance o la identidad, dejarla como pendiente
de validación.
