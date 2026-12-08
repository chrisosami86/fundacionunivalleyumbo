# SPEC-009 --- Rediseño de la página Sobre nosotros

**Proyecto:** Rediseño web Fundación Mixta Politécnico Universidad del
Valle Yumbo\
**Versión:** 1.0\
**Estado:** Borrador para revisión\
**Tipo:** Especificación funcional, visual y de contenido

------------------------------------------------------------------------

## 1. Propósito

Rediseñar la página Sobre nosotros para presentar claramente la
identidad, el propósito, la trayectoria y la organización institucional
de la Fundación. La página debe complementar la homepage: esta presenta
a la Fundación y sus iniciativas; Sobre nosotros permite conocerla con
mayor profundidad.

## 2. Objetivos

-   Organizar el contenido institucional existente con una jerarquía más
    clara.
-   Modernizar la presentación sin cambiar el significado de la
    información oficial.
-   Dar protagonismo a la historia institucional mediante una línea de
    tiempo completa.
-   Presentar misión, visión, objetivos y valores de manera
    diferenciada.
-   Conservar y modernizar el Equipo de trabajo, sujeto a validación de
    sus datos.
-   Utilizar fotografías institucionales auténticas y recursos gráficos
    coherentes con la identidad del sitio.

## 3. Dirección visual

-   Concepto: institucional impactante.
-   Lenguaje visual: editorial, dinámico y geométrico.
-   Movimiento: moderado.
-   Paleta: rojo carmín `#CA1517`, blanco nieve `#FFFEFE`, gris carbón
    `#333333`.
-   Tipografía: Switzer.
-   Animaciones: CSS nativo + Motion, siguiendo la Skill
    `fundacion-univalle-design`.

Esta página no debe parecer una copia de la homepage. Se propone una
presentación más editorial e informativa: fotografías institucionales
protagonistas, bloques claramente diferenciados, fondos claros y oscuros
alternados cuando ayuden a la lectura, geometría decorativa discreta y
una línea de tiempo más completa.

## 4. Estructura propuesta

1.  Hero institucional.
2.  Quiénes somos.
3.  Identidad institucional: misión, visión y valores.
4.  Historia de la Fundación.
5.  Objetivos institucionales.
6.  Equipo de trabajo.
7.  CTA institucional.
8.  Footer compartido.

## 5. Requisitos de contenido y diseño

### 5.1 Hero institucional

Título propuesto:
`Somos un puente entre la educación y las oportunidades.`

Descripción breve basada en la descripción institucional aprobada. Debe
comunicar la articulación entre Universidad del Valle, instituciones y
comunidad para impulsar oportunidades y contribuir al desarrollo de
Yumbo.

Utilizar una composición editorial de texto y fotografía institucional.
No presentar imágenes generadas o de stock como registros reales de la
Fundación. El texto del Hero es una propuesta de comunicación y debe
comprobarse que no altere el sentido de la descripción oficial.

### 5.2 Quiénes somos

Conservar y reorganizar la descripción institucional existente. Debe
explicar:

-   Qué tipo de entidad es la Fundación.
-   Su propósito y ámbito de actuación en Yumbo y alrededores.
-   Su relación de articulación con la Universidad del Valle y otras
    entidades públicas y privadas.
-   Su papel como puente entre academia, empresa, instituciones y
    sociedad.

Utilizar texto en párrafos breves, con jerarquía tipográfica clara y una
fotografía auténtica. No convertir la sección en afirmaciones
publicitarias que no estén respaldadas por la información institucional.

### 5.3 Identidad institucional

Conservar y presentar en bloques diferenciados:

-   Misión.
-   Visión.
-   Valores.

No fusionar estos contenidos en una sola sección. Cada uno debe
conservar su identidad y texto institucional. La misión y visión pueden
ocupar bloques destacados; los valores pueden presentarse en tarjetas o
elementos gráficos compactos. No inventar ni renombrar valores.

### 5.4 Historia de la Fundación

Conservar y ampliar la línea de tiempo resumida de la homepage. Esta
página debe presentar la historia con mayor detalle. Cada hito tendrá
año, título y descripción representativa.

  -----------------------------------------------------------------------
  Año                     Información disponible  Tratamiento
  ----------------------- ----------------------- -----------------------
  1994                    Constitución de la      Hito independiente.
                          Fundación con           
                          participación de        
                          representantes de la    
                          Gobernación,            
                          Universidad, Municipio, 
                          sector privado y        
                          sociedad civil para     
                          impulsar la apertura de 
                          la sede de Univalle en  
                          Yumbo.                  

  1996                    Adquisición de un       Hito independiente.
                          terreno de 20 hectáreas 
                          con apoyo de la         
                          Gobernación y la        
                          Alcaldía.               

  1997                    Gestión para la         Hito independiente.
                          reconstrucción de la    Redactar un título y
                          sede. La Asamblea       descripción
                          aportó \$70 millones y  representativos sin
                          el Municipio \$50       añadir datos.
                          millones.               

  2010                    Donación de 71.369,47   Hito independiente,
                          m² a la Universidad del separado de 1997.
                          Valle.                  

  2012                    Convenio del programa   Conservar según el
                          Yumbeños Progresando    material institucional
                          para 1.500 familias en  revisado por el
                          situación de pobreza    usuario.
                          extrema.                

  2014                    Convenio de apoyo a la  Conservar según el
                          gestión y               material institucional
                          estructuración de la    revisado por el
                          Oficina de Desarrollo   usuario.
                          Económico.              

  2015                    Gestión con el          Utilizar el texto
                          Municipio de Yumbo y la corregido por el
                          Universidad del Valle   usuario.
                          para la construcción y  
                          entrega del edificio de 
                          aulas y el Centro       
                          Deportivo               
                          Universitario, con      
                          inversión del Municipio 
                          de \$2.500 millones.    

  2017                    Ampliación de cobertura Hito independiente.
                          del SENA mediante       
                          programas técnicos      
                          laborales, con 1.135    
                          jóvenes yumbeños        
                          beneficiados.           

  2019                    La Mesa Intersectorial  Hito independiente.
                          de Educación, de la que 
                          hace parte la           
                          Fundación, entrega el   
                          Plan Maestro de         
                          Educación 2020--2034.   
  -----------------------------------------------------------------------

**Aclaraciones históricas obligatorias:**

-   El usuario revisó el PowerPoint institucional y confirmó que la
    información de 2012 y 2014 corresponde al material disponible. No
    marcar estos hitos como intercambiados ni corregirlos por
    inferencia.
-   Los acontecimientos de 1997 y 2010 estaban agrupados en la página
    actual. Deben separarse en dos hitos independientes.
-   Texto confirmado para 2015 por el usuario:
    `Gestión con el Municipio de Yumbo y la Universidad del Valle para la Construcción y entrega edificio de aulas y el Centro Deportivo Universitario (inversión Municipio $2,500 millones)`.
-   Se permite mejorar mayúsculas, puntuación y fluidez editorial del
    texto de 2015 sin alterar contenido, actores ni valor de inversión.
-   No agregar hitos posteriores a 2019 sin información institucional
    validada. No inventar un hito de actualidad.

### 5.5 Objetivos institucionales

Conservar los objetivos existentes y presentarlos en una sección
independiente de los valores.

-   No fusionar objetivos y valores.
-   No cambiar el significado de los objetivos.
-   No inventar objetivos nuevos.
-   Se permite dividir textos extensos y presentarlos en tarjetas o
    bloques visuales, conservando su sentido.
-   Revisar los textos actuales de la página como fuente principal,
    salvo que el usuario suministre una versión actualizada.

### 5.6 Equipo de trabajo

Conservar y modernizar la sección, pero verificar la información antes
de publicarla.

Elementos posibles: fotografía, nombre, cargo y descripción profesional,
únicamente si está confirmada.

-   No inferir nombres ni cargos a partir de fotografías.
-   No inventar perfiles, títulos, experiencia ni funciones.
-   No mostrar años de experiencia si no están actualizados y validados.
-   Si los datos no pueden confirmarse, mantener el contenido existente
    pendiente de validación o señalar los campos que requieren
    confirmación.
-   No eliminar la sección: el usuario decidió conservarla.

### 5.7 CTA institucional

Incorporar un cierre visual coherente con el CTA de la homepage, sin
copiarlo literalmente. Invitar a conocer los proyectos o contactar con
la Fundación. Reutilizar destinos existentes y verificados; no inventar
URLs ni datos de contacto.

### 5.8 Footer

Utilizar el Footer compartido existente. No crear una versión exclusiva
ni modificar el componente compartido durante esta tarea.

## 6. Contenido pendiente de validación

Identificar claramente cualquier dato que requiera confirmación, por
ejemplo:

-   Vigencia de misión, visión, valores y objetivos.
-   Nombres, cargos y fotografías del equipo de trabajo.
-   Permisos de uso de fotografías institucionales.
-   Cifras o afirmaciones adicionales sin respaldo.
-   Texto definitivo del Hero, comprobando que conserve el sentido de la
    descripción oficial.

La información histórica de 2012 y 2014 fue revisada por el usuario en
el PowerPoint institucional y debe conservarse como está documentada.

## 7. Animaciones e interacciones

-   Movimiento moderado.
-   Entradas suaves de texto e imágenes.
-   Revelado de bloques al entrar en el viewport.
-   Línea de tiempo que se anima progresivamente al hacer scroll.
-   Indicadores visuales claros para los hitos.
-   Evitar animaciones que dificulten la lectura.
-   Respetar `prefers-reduced-motion`.
-   Utilizar CSS nativo + Motion según la Skill.
-   No incorporar GSAP ni dependencias nuevas.

## 8. Responsive y accesibilidad

-   Escritorio: composiciones editoriales, línea de tiempo amplia y
    bloques diferenciados.
-   Tablet: adaptar columnas y espaciados sin perder jerarquía.
-   Móvil: contenido en una columna, línea de tiempo vertical y tarjetas
    legibles.
-   Evitar desbordamientos y textos cortados.
-   Garantizar contraste suficiente, navegación por teclado, indicadores
    de foco y textos alternativos útiles.
-   No depender exclusivamente del color para comunicar información.

## 9. Integración técnica

-   Mantener Astro y Tailwind según la arquitectura existente.
-   Utilizar `pnpm`.
-   Reutilizar Navbar y Footer compartidos sin modificarlos.
-   Respetar las rutas existentes.
-   No modificar otras páginas.
-   No mover ni eliminar recursos sin comprobar sus referencias.
-   Evitar estilos globales que afecten otros componentes.
-   Seguir la Skill `fundacion-univalle-design`.

## 10. Plan de ejecución para el agente

### Fase 1 --- Auditoría

Antes de modificar código:

1.  Revisar la página actual `/about`.
2.  Identificar secciones, componentes, datos y recursos.
3.  Comparar el contenido actual con los hitos y textos de este SPEC.
4.  Identificar imágenes disponibles y sus rutas.
5.  Detectar información del equipo que requiera validación.
6.  Revisar layouts y componentes compartidos.
7.  Presentar un informe de auditoría y un plan de implementación.

No modificar código durante esta fase.

### Fase 2 --- Preparación

-   Confirmar qué contenido puede implementarse con la información
    disponible.
-   Separar datos confirmados de los pendientes de validación.
-   Proponer estructura de componentes.
-   Identificar riesgos de cambios en rutas, layouts o componentes
    compartidos.

Consultar al usuario antes de modificar contenido institucional no
confirmado o realizar cambios estructurales de alcance.

### Fase 3 --- Implementación

-   Construir las secciones según la estructura aprobada.
-   Mantener textos y datos respaldados por el material institucional.
-   Separar los hitos históricos de 1997 y 2010.
-   Conservar los datos de 2012 y 2014 según la confirmación del
    usuario.
-   Utilizar el texto corregido de 2015.
-   Conservar y modernizar el Equipo de trabajo sin inventar datos.
-   Implementar responsive y animaciones.

### Fase 4 --- Validación

Comprobar contenido, jerarquía, cronología, recursos, Navbar y Footer
compartidos, responsive, accesibilidad básica, animaciones y
`prefers-reduced-motion`. Verificar que no se hayan modificado otras
páginas.

Ejecutar `pnpm build` y corregir errores relacionados con esta tarea.

## 11. Criterios de aceptación

-   [ ] La página tiene una estructura clara y coherente.
-   [ ] Hero y Quiénes somos explican el propósito institucional.
-   [ ] Misión, visión y valores aparecen diferenciados.
-   [ ] Los objetivos tienen una sección independiente.
-   [ ] La historia incluye los hitos disponibles en orden cronológico.
-   [ ] Los hitos de 1997 y 2010 están separados.
-   [ ] Los hitos de 2012 y 2014 conservan la información revisada por
    el usuario.
-   [ ] El hito de 2015 utiliza el texto corregido por el usuario.
-   [ ] El Equipo de trabajo se conserva y moderniza sin inventar datos.
-   [ ] El CTA utiliza enlaces existentes y verificados.
-   [ ] Navbar y Footer compartidos siguen funcionando.
-   [ ] La página es responsive y respeta accesibilidad básica.
-   [ ] No se han modificado otras páginas.
-   [ ] `pnpm build` finaliza correctamente.

## 12. Entregables

El agente debe entregar:

1.  Informe de auditoría.
2.  Resumen de estructura y componentes implementados.
3.  Lista de archivos modificados.
4.  Contenidos pendientes de validación.
5.  Páginas y tamaños de pantalla comprobados.
6.  Resultado de `pnpm build`.
7.  Riesgos o pendientes detectados.

## 13. Instrucción final

La página Sobre nosotros debe profundizar en la identidad y trayectoria
de la Fundación, sin convertirse en una copia de la homepage.

Prioridades:

1.  Preservar la veracidad del contenido institucional.
2.  Organizar y presentar mejor la información existente.
3.  Separar correctamente los hitos históricos.
4.  Conservar y modernizar las secciones aprobadas.
5.  Mantener coherencia visual y técnica con el resto del sitio.

No inventar información. Si un dato no está confirmado, identificarlo
como pendiente. Implementar exclusivamente la página Sobre nosotros y
esperar la revisión del usuario antes de continuar con la página
Proyectos.
