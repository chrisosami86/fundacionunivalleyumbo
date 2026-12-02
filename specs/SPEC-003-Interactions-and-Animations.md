# SPEC-003 · Interactions & Animations

**Proyecto:** Rediseño web --- Fundación Mixta Politécnico Universidad
del Valle Yumbo\
**Identificador:** SPEC-003\
**Versión:** 1.0\
**Estado:** Borrador para revisión\
**Tipo:** Especificación de interacciones y animaciones\
**Documentos relacionados:** SPEC-001 · Project Overview / SPEC-002 ·
Homepage\
**Skill relacionada:** `fundacion-univalle-design`

------------------------------------------------------------------------

## 1. Propósito

Este documento define el comportamiento interactivo y las animaciones de
la página de inicio de la Fundación Univalle Yumbo.

La intención es construir una experiencia moderna, dinámica e impactante
que acompañe la comunicación institucional sin distraer al visitante ni
dificultar la navegación.

Las animaciones deben reforzar la jerarquía visual, ayudar a descubrir
el contenido y dar sensación de fluidez. No deben utilizarse únicamente
como decoración.

## 2. Dirección de movimiento

**Dirección aprobada:** movimiento moderado.

Las interacciones deben transmitir una experiencia fluida,
contemporánea, profesional y coherente con una entidad institucional. Se
debe evitar el movimiento excesivo, los efectos bruscos y las
animaciones que compitan con el contenido.

### 2.1 Principios

1.  **Propósito:** cada animación debe tener una función visual o de
    interacción.
2.  **Moderación:** evitar movimientos constantes o repetitivos que
    distraigan.
3.  **Continuidad:** utilizar transiciones coherentes entre componentes.
4.  **Rendimiento:** priorizar animaciones fluidas y evitar efectos
    costosos.
5.  **Accesibilidad:** respetar la preferencia del sistema para reducir
    movimiento.
6.  **Contenido primero:** ninguna animación debe retrasar la lectura o
    impedir acceder a la información.
7.  **Degradación segura:** si una animación no se ejecuta, el contenido
    debe seguir siendo visible y funcional.

## 3. Comportamiento global

### 3.1 Animaciones al entrar en pantalla

Las secciones y elementos seleccionados podrán animarse cuando entren
por primera vez en el área visible del navegador.

-   Utilizar una aparición progresiva con opacidad y desplazamiento
    corto.
-   Aplicar retrasos escalonados únicamente a grupos de elementos
    relacionados.
-   Evitar retrasos largos que obliguen a esperar para leer el
    contenido.
-   Ejecutar la animación una sola vez por elemento o grupo, salvo que
    exista una razón de experiencia para repetirla.
-   No ocultar permanentemente el contenido si el mecanismo de detección
    falla.

### 3.2 Transiciones

Los elementos interactivos deben responder con transiciones breves y
consistentes. Se podrán utilizar cambios de color, opacidad, escala
leve, posición, sombra, borde o fondo.

Evitar cambios exagerados de tamaño, rotaciones innecesarias o
desplazamientos que alteren la estabilidad del diseño.

### 3.3 Desplazamiento de página

-   Mantener el desplazamiento natural del navegador.
-   Los enlaces internos podrán utilizar desplazamiento suave.
-   El desplazamiento suave debe adaptarse a la preferencia de
    movimiento reducido.
-   Los destinos de anclas deben considerar la altura del navbar fijo
    para que los títulos no queden ocultos.

------------------------------------------------------------------------

## 4. Interacciones por sección

### 4.1 Navbar

**Comportamiento:**

-   Permanecer visible mientras el usuario se desplaza por la página.
-   Mantener una posición fija o adhesiva en la parte superior.
-   Mostrar una transición visual discreta al pasar del estado inicial
    al estado de desplazamiento, si el diseño lo requiere.
-   Mantener el logotipo y los enlaces accesibles.
-   Resaltar el enlace correspondiente a la sección o página activa
    cuando aplique.
-   Los enlaces deben tener estados visuales de hover, foco y activo.

**Menú móvil:**

-   En pantallas pequeñas, reemplazar la navegación horizontal por un
    control de menú.
-   Abrir y cerrar el menú mediante una transición breve.
-   Permitir cerrarlo al seleccionar una opción y mediante la tecla
    Escape.
-   Evitar que el menú deje la página en un estado bloqueado.
-   Comunicar correctamente el estado abierto/cerrado a tecnologías de
    asistencia.

### 4.2 Hero

**Entrada inicial:**

-   El título debe aparecer con una transición clara y protagonista.
-   El texto de apoyo y las llamadas a la acción pueden aparecer
    después, con un escalonamiento breve.
-   La composición visual del lado derecho puede tener una entrada
    independiente.
-   Se podrán utilizar formas geométricas, máscaras, capas o
    desplazamientos sutiles para reforzar la identidad visual.

**Interacción:**

-   Los botones deben responder al hover, foco y pulsación.
-   Los recursos visuales pueden tener movimiento ambiental muy sutil,
    siempre que no compitan con el mensaje.
-   Evitar animaciones infinitas llamativas en el área principal.

El mensaje principal debe estar disponible inmediatamente y no depender
de que termine una animación para poder leerse.

### 4.3 Cards de líneas de acción

**Entrada:**

-   Las tres cards pueden aparecer de forma escalonada al entrar en
    pantalla.
-   La transición debe ser breve y uniforme.

**Hover y foco:**

-   La card puede elevarse ligeramente.
-   El icono puede tener una microanimación relacionada con su concepto.
-   El borde, fondo o sombra pueden cambiar sutilmente.
-   El enlace o indicador de navegación puede reforzar visualmente que
    existe una acción.

Si la card completa es un enlace, toda su superficie debe ser
interactiva. Si existe un botón interno, se deben evitar controles
interactivos anidados.

### 4.4 Proyectos destacados

**Entrada:**

-   Los proyectos pueden revelarse al entrar en pantalla.
-   Se permite un escalonamiento breve entre los tres proyectos
    principales.

**Hover y foco:**

-   La imagen puede aplicar un zoom muy leve dentro de su contenedor.
-   El título, enlace o indicador puede cambiar de estado.
-   La card puede elevarse ligeramente o modificar su sombra.
-   Evitar que el zoom recorte información importante o afecte las
    dimensiones del componente.

Los proyectos secundarios deben tener interacciones más discretas que
los tres proyectos destacados.

### 4.5 Consejo Directivo --- cinta de logos

**Comportamiento principal:**

-   Mostrar los logos en una cinta horizontal de desplazamiento
    continuo.
-   Repetir la secuencia para producir un ciclo visual sin saltos
    perceptibles.
-   Mantener velocidad uniforme.
-   Conservar las proporciones originales de cada logo.
-   Evitar deformaciones, recortes o cambios de color que alteren la
    marca.

**Interacción y accesibilidad:**

-   El movimiento no debe ser indispensable para consultar los logos.
-   Con la preferencia de movimiento reducido activa, detener la cinta o
    mostrar una disposición estática alternativa.
-   Si se permite pausar el movimiento mediante interacción, el control
    debe ser visible y accesible.
-   Los logos deben contar con texto alternativo adecuado cuando aporten
    información. Los elementos duplicados utilizados solo para crear el
    ciclo deben ocultarse a tecnologías de asistencia.

**Pendiente:** confirmar el conjunto vigente de logos y su denominación
institucional antes de implementar la cinta.

### 4.6 Impacto institucional --- contadores

**Entrada:**

-   Cuando la sección entre en pantalla, los valores numéricos pueden
    animarse desde un valor inicial hasta su valor real.
-   La animación debe ser breve y no retrasar la comprensión del
    indicador.
-   Los contadores deben ejecutarse una sola vez por carga de página o
    según una política consistente.

**Reglas:**

-   El valor final debe coincidir exactamente con la cifra validada.
-   No animar cifras sin contexto o fuente.
-   Mantener visibles las etiquetas, unidades, años y descripciones
    durante la animación.
-   Si JavaScript o la animación no están disponibles, mostrar
    directamente el valor final.
-   No utilizar el efecto para simular crecimiento o resultados que los
    datos no demuestran.

**Dato candidato identificado:** el material institucional menciona que
la ampliación de cobertura del SENA en 2017 benefició a 1.135 jóvenes
yumbeños. Puede evaluarse para esta sección, pero debe verificarse
contra el documento fuente y validarse antes de publicarse.

### 4.7 Historia resumida --- línea de tiempo

**Comportamiento esperado:**

-   La sección debe revelar sus hitos progresivamente durante el
    desplazamiento.
-   Los hitos pueden aparecer de forma secuencial conforme el visitante
    avanza.
-   La línea o elemento gráfico que conecta los hitos puede animarse
    para reforzar la continuidad temporal.
-   Cada hito debe conservar visible su año, título y descripción.

**Interacción:**

-   No se requiere que el visitante haga clic en cada año para consultar
    el contenido.
-   El contenido debe descubrirse mediante el desplazamiento natural de
    la página.
-   El enlace para conocer la historia completa debe dirigir a «Sobre
    nosotros».

Evitar efectos de scroll que bloqueen el desplazamiento natural, fijen
la página durante demasiado tiempo o dificulten regresar a secciones
anteriores.

### 4.8 CTA de cierre

-   El bloque puede aparecer con una transición de entrada breve.
-   Los elementos geométricos decorativos pueden tener movimiento sutil.
-   El mensaje principal debe conservar el protagonismo.
-   Los botones deben contar con estados de hover, foco y pulsación.
-   La acción principal debe destacar visualmente y la secundaria debe
    seguir siendo claramente identificable.
-   Los enlaces deben dirigir a Proyectos y Contacto, según lo definido
    en SPEC-002.

### 4.9 Footer

-   Los enlaces deben tener estados visuales de hover y foco.
-   Los enlaces externos y redes sociales deben comunicar claramente su
    destino.
-   No se requieren animaciones de entrada complejas.
-   La información debe permanecer disponible y legible sin movimiento.

------------------------------------------------------------------------

## 5. Accesibilidad y movimiento reducido

La experiencia debe respetar la configuración del sistema operativo o
navegador para reducir movimiento.

Cuando se detecte una preferencia de movimiento reducido:

-   Desactivar movimientos ambientales y animaciones decorativas no
    esenciales.
-   Sustituir desplazamientos amplios por cambios discretos de opacidad
    cuando sea apropiado.
-   Detener la cinta automática de logos o mostrar una alternativa
    estática.
-   Evitar desplazamiento suave forzado.
-   Mostrar directamente los valores finales de los contadores.
-   Mantener disponibles todos los contenidos y acciones.

Además:

-   Los controles deben poder utilizarse con teclado.
-   El foco debe ser visible.
-   No depender exclusivamente del color para comunicar estados.
-   Evitar parpadeos y cambios rápidos repetitivos.
-   Los controles que inicien o detengan movimiento deben tener nombres
    accesibles y estados comunicados correctamente.

## 6. Rendimiento y estabilidad

1.  Priorizar propiedades de animación como `transform` y `opacity`,
    cuando sea posible.
2.  Evitar animar continuamente propiedades que provoquen recálculos de
    layout o repintados costosos.
3.  No incorporar varias librerías de animación que resuelvan el mismo
    problema.
4.  Evitar listeners de scroll costosos o cálculos innecesarios en cada
    evento.
5.  Utilizar mecanismos eficientes de detección de elementos visibles.
6.  Limitar las animaciones simultáneas, especialmente en dispositivos
    móviles.
7.  Evitar saltos de contenido durante la carga y la ejecución de
    animaciones.
8.  Las animaciones no deben retrasar la disponibilidad del contenido
    principal.
9.  Si un efecto afecta negativamente el rendimiento, debe simplificarse
    o eliminarse.

## 7. Decisiones técnicas pendientes

El proyecto utiliza Astro y Tailwind CSS. Actualmente cuenta con una
solución de animaciones CSS que el responsable del proyecto considera
limitada para la nueva dirección visual.

La librería o estrategia definitiva todavía no está seleccionada.

Antes de implementarla se deberá evaluar:

-   Qué efectos pueden resolverse con CSS nativo.
-   Qué interacciones requieren JavaScript.
-   Qué librería ofrece las capacidades necesarias sin añadir
    complejidad innecesaria.
-   Compatibilidad con Astro y su estrategia de hidratación.
-   Rendimiento en dispositivos móviles.
-   Accesibilidad y soporte para movimiento reducido.
-   Mantenimiento, documentación y tamaño de la dependencia.

**Restricción:** no incorporar una librería únicamente por popularidad o
por la cantidad de efectos que ofrece. La elección debe responder a los
comportamientos especificados en este documento.

La decisión y justificación técnica se registrarán en SPEC-004 ·
Technical Architecture.

## 8. Criterios de aceptación

-   [ ] El navbar permanece visible durante el desplazamiento.
-   [ ] La navegación móvil abre y cierra correctamente y es accesible
    por teclado.
-   [ ] El hero presenta una entrada visual clara sin retrasar la
    lectura del mensaje.
-   [ ] Las cards de líneas de acción tienen estados de entrada, hover y
    foco coherentes.
-   [ ] Los proyectos destacados cuentan con interacciones sutiles y
    enlaces funcionales.
-   [ ] La cinta de logos se desplaza de forma continua y no presenta
    saltos visibles.
-   [ ] La cinta ofrece una alternativa adecuada para movimiento
    reducido.
-   [ ] Los contadores muestran el valor final correcto incluso si la
    animación no se ejecuta.
-   [ ] La historia revela sus hitos durante el scroll sin bloquear la
    navegación.
-   [ ] El CTA de cierre tiene interacciones claras y accesibles.
-   [ ] Los enlaces del footer presentan estados visuales
    identificables.
-   [ ] Las animaciones respetan la preferencia de movimiento reducido.
-   [ ] El contenido sigue siendo visible y funcional si JavaScript o
    las animaciones fallan.
-   [ ] Las animaciones no generan desplazamientos inesperados ni
    degradan el rendimiento.
-   [ ] La experiencia es usable en escritorio, tableta y móvil.

## 9. Relación con otros documentos

-   **SPEC-001 · Project Overview:** define el propósito y alcance
    general del proyecto.
-   **SPEC-002 · Homepage:** define las secciones, contenido y acciones
    de la página de inicio.
-   **SPEC-004 · Technical Architecture:** documentará la estrategia y
    las herramientas técnicas seleccionadas para implementar estos
    comportamientos.
-   **SPEC-005 · Content & Assets:** definirá los recursos gráficos,
    logos, fotografías y contenidos que utilizarán las secciones.
-   **Skill `fundacion-univalle-design`:** establece las reglas visuales
    comunes para toda la web.

------------------------------------------------------------------------

**Fin de SPEC-003 · Interactions & Animations**
