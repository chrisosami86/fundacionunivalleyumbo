# SPEC-008 --- Rediseño de Estados Financieros

**Proyecto:** Rediseño web Fundación Mixta Politécnico Universidad del
Valle Yumbo\
**Versión:** 1.0\
**Estado:** Borrador para revisión\
**Tipo:** Especificación funcional, visual y técnica

------------------------------------------------------------------------

## 1. Propósito

Modernizar la página de Estados Financieros, conservando su función
principal: presentar los estados financieros institucionales y permitir
que cada documento se consulte o descargue individualmente.

La página tiene una estructura sencilla, compuesta por un Hero y una
sección de documentos descargables. El rediseño debe mejorar su
presentación sin alterar los documentos, sus periodos ni sus enlaces.

## 2. Objetivos

-   Modernizar visualmente el Hero y la sección de documentos.
-   Mantener una presentación clara y fácil de utilizar.
-   Mostrar los documentos del periodo más reciente al más antiguo.
-   Identificar cada documento mediante el rango de años solicitado por
    la contadora.
-   Facilitar la incorporación de nuevos documentos sin duplicar
    componentes ni modificar la lógica de presentación.
-   Reutilizar el Navbar y el Footer compartidos del sitio.

## 3. Alcance

### Incluido

-   Rediseño del Hero de Estados Financieros.
-   Rediseño de la sección de documentos descargables.
-   Implementación de una lista de datos que alimente un componente
    reutilizable.
-   Enlaces individuales a los archivos PDF.
-   Orden descendente por periodo.
-   Adaptación responsive.
-   Integración con el Navbar y Footer compartidos.

### Fuera de alcance

-   Modificar, editar o generar documentos financieros.
-   Cambiar los nombres reales de los archivos PDF.
-   Alterar los periodos o la denominación visible solicitada por la
    contadora.
-   Incorporar información financiera, cifras o explicaciones que no
    estén suministradas por la Fundación.
-   Rediseñar otras páginas.
-   Cambiar el Navbar o el Footer compartidos dentro de esta tarea.
-   Añadir backend, base de datos o dependencias nuevas.

## 4. Contenido del Hero

Utilizar el siguiente contenido:

-   **Etiqueta:** `TRANSPARENCIA INSTITUCIONAL`
-   **Título:** `Estados financieros`
-   **Descripción:**
    `Consulta y descarga los informes financieros de nuestra institución.`

### Dirección visual

-   Reducir la altura del Hero actual.
-   Mantener una presentación institucional y moderna.
-   Utilizar la paleta institucional, con el rojo `#CA1517` como acento.
-   Mantener buena legibilidad y contraste.
-   Evitar que el Hero ocupe demasiado espacio antes de mostrar los
    documentos.
-   No agregar cifras ni afirmaciones institucionales no verificadas.

## 5. Sección de documentos

### 5.1 Presentación

Reemplazar las franjas actuales por filas o tarjetas horizontales
modernas y compactas.

Cada elemento debe mostrar:

-   Rango de años, como título principal.
-   Indicador visual de documento PDF.
-   Acción clara para descargar o abrir el documento.

La presentación debe ser limpia, legible y consistente con la identidad
visual del sitio. Los periodos deben destacar visualmente y la acción de
descarga debe ser fácil de identificar.

### 5.2 Orden obligatorio

Los documentos deben mostrarse siempre del más reciente al más antiguo.

Este orden y la denominación por rango de años son requerimientos
expresos de la contadora de la Fundación y no deben cambiarse durante el
rediseño.

### 5.3 Documentos disponibles

Los archivos se encuentran en:

`public/documents/`

Documentos informados para la versión actual:

    Orden Nombre visible obligatorio   Nombre de archivo informado
  ------- ---------------------------- --------------------------------------
        1 `2025 - 2024`                `ESTADOS FINANCIEROS 2025 FMPUV.pdf`
        2 `2024 - 2023`                `ESTADOS FINANCIEROS 2024 FMPUV.pdf`
        3 `2023 - 2022`                `ESTADOS FINANCIEROS 2023 FMPUV.pdf`
        4 `2022 - 2021`                `ESTADOS FINANCIEROS 2022 FMPUV.pdf`
        5 `2021 - 2020`                `ESTADOS FINANCIEROS 2021 FMPUV.pdf`

**Nota:** los nombres de archivo de la tabla corresponden a los nombres
informados por el usuario. Antes de implementar, comprobar los nombres
exactos y extensiones que existen en el repositorio. No renombrar
archivos para hacerlos coincidir con esta tabla.

## 6. Incorporación de nuevos documentos

La implementación debe estar basada en datos y utilizar un único
componente reutilizable para representar cada documento.

La información de los documentos debe estar centralizada en una lista o
arreglo de configuración. Cada elemento debe contener, como mínimo:

-   `period`: rango de años que se muestra al usuario.
-   `file`: ruta o nombre del PDF ubicado en `public/documents/`.
-   Si resulta necesario para el ordenamiento, un campo numérico de año
    inicial o final que permita ordenar de forma descendente.

Ejemplo conceptual:

``` js
const financialReports = [
  {
    period: "2025 - 2024",
    file: "ESTADOS FINANCIEROS 2025 FMPUV.pdf",
    year: 2025
  },
  {
    period: "2024 - 2023",
    file: "ESTADOS FINANCIEROS 2024 FMPUV.pdf",
    year: 2024
  }
];
```

Este ejemplo es ilustrativo y no obliga a utilizar exactamente esos
nombres de propiedades. El agente puede adaptar la estructura a las
convenciones existentes del proyecto.

### Requisito de mantenimiento

Cuando llegue un nuevo estado financiero, el mantenimiento debe
limitarse a:

1.  Copiar el PDF nuevo en `public/documents/`.
2.  Agregar un elemento a la lista de documentos con su rango de años y
    nombre de archivo.
3.  El nuevo documento debe aparecer en la posición correspondiente,
    respetando el orden del más reciente al más antiguo.

No debe ser necesario duplicar el marcado HTML/Astro, crear otro
componente, modificar la estructura de la página ni cambiar la lógica de
descarga.

Si se implementa ordenamiento automático, debe utilizar el año numérico
y no ordenar alfabéticamente el texto del periodo.

## 7. Descargas

-   Cada fila debe enlazar al PDF correspondiente.
-   El enlace debe apuntar a un archivo existente dentro de
    `public/documents/`.
-   Mantener la descarga o apertura individual de cada documento.
-   No reutilizar el mismo enlace para varios periodos.
-   No mostrar enlaces rotos ni elementos sin archivo asociado.
-   No inventar rutas ni nombres de archivo.

El agente debe verificar la existencia de cada PDF antes de dar por
terminada la implementación.

## 8. Identidad visual y responsive

-   Utilizar la paleta institucional existente.
-   Rojo institucional: `#CA1517`.
-   Mantener fondos claros en la sección de documentos.
-   Mantener coherencia con la Skill `fundacion-univalle-design`.
-   Evitar elementos decorativos que dificulten la lectura o la
    descarga.
-   En escritorio, aprovechar el ancho disponible sin estirar
    innecesariamente las filas.
-   En móvil, conservar el rango de años y la acción de descarga
    visibles y utilizables.
-   Evitar desbordamientos y textos cortados.

## 9. Integración con componentes compartidos

-   Utilizar el Navbar compartido aprobado e integrado en el proyecto.
-   Utilizar el Footer compartido existente.
-   No modificar el código, estilos ni comportamiento del Navbar o
    Footer durante esta tarea.
-   No crear versiones exclusivas de estos componentes para Estados
    Financieros.
-   No alterar otras páginas.

## 10. Restricciones técnicas

1.  El proyecto utiliza Astro.
2.  Utilizar `pnpm` como gestor de paquetes.
3.  No instalar dependencias nuevas.
4.  No incorporar backend, API ni base de datos.
5.  Mantener la arquitectura y convenciones existentes del repositorio.
6.  Evitar estilos globales que afecten otras páginas.
7.  No renombrar ni mover los PDF existentes.
8.  No modificar el contenido de los documentos.
9.  No inventar información financiera ni institucional.

## 11. Plan de ejecución

### Fase 1 --- Auditoría

Antes de modificar código:

-   Revisar la página actual de Estados Financieros.
-   Identificar el Hero y la sección de documentos.
-   Revisar cómo se construyen actualmente los enlaces de descarga.
-   Inspeccionar `public/documents/` y confirmar los nombres exactos de
    los PDF.
-   Revisar la integración actual del Navbar y Footer compartidos.
-   Registrar los archivos que se modificarían.

No realizar cambios fuera del alcance.

### Fase 2 --- Implementación

-   Rediseñar el Hero según el contenido aprobado.
-   Crear la lista centralizada de documentos.
-   Crear o reutilizar un único componente para representar cada
    documento.
-   Renderizar la lista en orden descendente.
-   Mantener los rangos de años visibles exactamente como están
    definidos.
-   Vincular cada elemento con su PDF correspondiente.
-   Implementar el diseño responsive.

### Fase 3 --- Validación

Comprobar:

-   Los cinco documentos aparecen.
-   Los periodos visibles son exactamente `2025 - 2024`, `2024 - 2023`,
    `2023 - 2022`, `2022 - 2021` y `2021 - 2020`.
-   El orden es del más reciente al más antiguo.
-   Cada elemento descarga o abre el PDF correcto.
-   No existen enlaces rotos.
-   El nuevo Navbar y Footer compartidos se muestran correctamente.
-   La página funciona en escritorio, tablet y móvil.
-   No se han modificado otras páginas.

Ejecutar `pnpm build` y corregir los errores relacionados con esta
implementación.

## 12. Criterios de aceptación

-   [ ] El Hero tiene el contenido aprobado.
-   [ ] La página presenta una sección de documentos moderna y clara.
-   [ ] Los cinco documentos actuales están incluidos.
-   [ ] Cada documento muestra el rango de años obligatorio.
-   [ ] El orden es descendente, del más reciente al más antiguo.
-   [ ] Cada documento tiene su propio enlace PDF correcto.
-   [ ] Los documentos se gestionan desde una lista centralizada.
-   [ ] Agregar un documento nuevo solo requiere copiar el PDF y agregar
    un elemento a la lista.
-   [ ] No es necesario duplicar componentes ni modificar la estructura
    de la página para agregar documentos.
-   [ ] Navbar y Footer compartidos funcionan sin modificaciones.
-   [ ] No se han alterado otras páginas ni los archivos PDF.
-   [ ] `pnpm build` finaliza correctamente.

## 13. Entregables

El agente debe presentar:

1.  Resumen de la auditoría.
2.  Archivos modificados.
3.  Estructura de la lista de documentos y explicación breve de cómo
    agregar uno nuevo.
4.  Verificación de los cinco enlaces PDF.
5.  Páginas y tamaños de pantalla comprobados.
6.  Resultado de `pnpm build`.
7.  Pendientes o riesgos detectados.

------------------------------------------------------------------------

## 14. Instrucción final

El diseño puede modernizarse, pero los requisitos administrativos deben
permanecer intactos:

-   Los estados financieros se muestran del más reciente al más antiguo.
-   Cada documento se identifica mediante su rango de años, exactamente
    como lo solicitó la contadora.
-   Cada rango descarga su PDF correspondiente.

La solución debe ser sencilla de mantener: **agregar el archivo a
`public/documents/` y añadir un elemento a la lista de configuración,
sin duplicar componentes ni tocar la estructura de la página.**

Implementar exclusivamente la página de Estados Financieros. No
modificar otras páginas, el Navbar ni el Footer compartidos. Esperar la
revisión del usuario antes de continuar con otra tarea.
