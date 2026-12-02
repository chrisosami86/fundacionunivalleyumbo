# SPEC-005 · Content & Assets

**Proyecto:** Rediseño web de Fundación Univalle Yumbo  
**Versión:** 1.0  
**Estado:** Borrador para revisión  
**Fecha:** 2 de diciembre de 2026

---

## 1. Objetivo

Definir cómo se organizarán, seleccionarán y utilizarán los contenidos y recursos visuales del sitio, para que la implementación mantenga coherencia institucional y el agente pueda localizar los archivos sin duplicarlos ni romper las rutas existentes.

## 2. Principios generales

- Utilizar únicamente información y recursos disponibles o expresamente aprobados.
- No inventar nombres de programas, proyectos, alianzas, cifras, resultados, personas ni datos institucionales.
- Diferenciar la información confirmada de aquella que requiere validación.
- Respetar la identidad visual institucional.
- Comprobar ubicación, formato, calidad y uso actual de cada recurso antes de incorporarlo.
- No eliminar, mover ni renombrar archivos existentes sin comprobar primero sus referencias en el proyecto.

## 3. Organización actual de recursos

Los recursos públicos del sitio se encuentran en `public/`, carpeta cuyos archivos se sirven directamente mediante rutas públicas.

La organización existente incluye:

```text
public/
├── documents/
└── images/
```

### 3.1 Documentos

`public/documents/` contiene documentos PDF, principalmente estados financieros publicados por la Fundación.

- Conservar los PDF existentes y sus nombres mientras se verifica su uso.
- Los enlaces deben apuntar a las rutas reales de los archivos.
- No reemplazar ni retirar documentos sin validar su vigencia y publicación.

### 3.2 Imágenes

`public/images/` contiene recursos gráficos utilizados hasta ahora: fotografías, banners, logos, iconos y otros elementos visuales.

Se ha comenzado a organizar material por proyecto:

```text
public/
├── documents/
└── images/
    ├── after_school/
    ├── jovenes_emprendedores/
    └── la_4_para_la_u/
```

Estas carpetas representan la estructura principal acordada. Podrán contener subcarpetas adicionales cuando el volumen o el tipo de material lo justifique. La carpeta `images/` también puede conservar recursos generales de la Fundación que no pertenezcan a un proyecto específico.

**Estado actual:** las nuevas carpetas se crearon y se copiaron recursos en ellas para facilitar la organización. No se han eliminado los archivos originales ni se han cambiado las rutas existentes. Por tanto, pueden existir copias del mismo recurso en distintas ubicaciones. El agente debe comprobar cuál ruta utiliza actualmente cada página y no asumir que las copias nuevas ya sustituyen a los archivos originales.

## 4. Criterios para organizar y utilizar imágenes

- Los recursos propios de un proyecto deben ubicarse en la carpeta de ese proyecto.
- Los recursos institucionales generales deben permanecer separados de los recursos específicos de proyectos.
- Se podrán crear subcarpetas internas cuando ayuden a clasificar fotografías, piezas gráficas u otros recursos.
- Antes de crear una carpeta nueva, revisar si ya existe una ubicación adecuada.
- Mantener nombres de archivo descriptivos y consistentes al incorporar recursos nuevos.
- No renombrar archivos existentes durante el rediseño sin revisar y actualizar todas sus referencias.
- No utilizar fotografías de stock o imágenes generadas como si fueran registros reales de actividades de la Fundación.
- No inferir la identidad, el cargo o el nombre de las personas que aparecen en fotografías.
- Comprobar que las imágenes tengan calidad y proporción adecuadas para el espacio donde se utilizarán.
- Añadir textos alternativos descriptivos cuando la imagen aporte información; las imágenes decorativas deben tener tratamiento accesible.

## 5. Identidad visual

La identidad visual conocida del proyecto incluye:

| Elemento | Definición |
|---|---|
| Rojo carmín | `#CA1517` |
| Blanco nieve | `#FFFEFE` |
| Gris carbón | `#333333` |
| Tipografía | Switzer |

Se han mencionado archivos de Switzer Regular e Italic. Antes de incorporarlos al repositorio definitivo, se deberá comprobar que estén disponibles, identificar sus formatos y pesos, y verificar las condiciones de uso correspondientes.

El logo institucional deberá utilizarse desde un archivo oficial disponible y con calidad suficiente. Se debe confirmar cuál de las variantes existentes es la vigente y apropiada para cada fondo o aplicación. No redibujar ni modificar el logo sin autorización.

## 6. Contenido institucional

La información institucional debe basarse en fuentes proporcionadas por la Fundación o validadas por ella. Los materiales institucionales compartidos durante la planificación, como la presentación PowerPoint y los documentos existentes, pueden servir como fuentes de referencia. Antes de publicar información, se debe comprobar que el dato corresponda al contexto y periodo indicados.

### 6.1 Información que requiere especial validación

- Misión, descripción institucional y funciones vigentes.
- Nombres oficiales y descripciones de líneas de acción.
- Nombres, estado y fechas de los proyectos.
- Cifras de beneficiarios, resultados e impacto.
- Integrantes actuales del Consejo Directivo.
- Logos de entidades, vigencia de alianzas y autorización de uso.
- Datos de contacto, dirección y enlaces institucionales.
- Estados financieros y periodos que deben estar publicados.

Las cifras deberán presentarse con su año, programa o contexto y fuente cuando esa información esté disponible. No se deben presentar cifras históricas como resultados actuales.

## 7. Fotografías, personas y proyectos

La presencia de una fotografía en el repositorio no confirma por sí sola que pueda publicarse en cualquier contexto.

Antes de utilizarla en una sección destacada, se deberá comprobar:
- A qué actividad o proyecto corresponde.
- Si la descripción propuesta coincide con lo que muestra la imagen.
- Si existe autorización o una base válida para su publicación, especialmente cuando aparecen personas identificables.
- Si la imagen está vigente y representa adecuadamente el contenido.

No asignar nombres de personas ni atribuirles cargos basándose únicamente en una fotografía.

## 8. Selección de recursos para cada sección

Para cada sección de la web, el agente deberá:

1. Identificar qué contenido y recurso visual necesita la sección.
2. Revisar primero los archivos existentes en `public/images/` y sus subcarpetas.
3. Comprobar si el recurso tiene una ruta ya utilizada por el sitio.
4. Reutilizar un recurso existente cuando sea apropiado y esté validado.
5. Solicitar o dejar identificado el recurso faltante cuando no exista uno adecuado.
6. Evitar duplicar archivos por comodidad; si se requiere una copia, mantener claro cuál es la fuente y cuál es su uso.

No se debe utilizar una imagen solo porque su nombre de archivo parezca coincidir con una sección: hay que inspeccionar su contenido.

## 9. Pendientes de validación e inventario

El inventario completo de archivos todavía no está documentado. Antes de cerrar la selección de recursos para cada página, se deberá revisar el repositorio y confirmar:

- Qué logos son oficiales y cuáles están vigentes.
- Qué fotografías corresponden a cada proyecto o actividad.
- Qué imágenes tienen autorización para publicación.
- Qué archivos de tipografía están disponibles y sus formatos.
- Qué documentos PDF y periodos deben permanecer publicados.
- Qué recursos actuales están referenciados por las páginas existentes.
- Qué copias organizadas en las nuevas carpetas se utilizarán en el rediseño.

La presentación institucional y los archivos originales de logo y tipografía deberán estar disponibles en el repositorio o ser compartidos para poder verificar sus detalles. Este documento no presupone que esos archivos ya estén incorporados.

## 10. Criterios de aceptación

La gestión de contenidos y recursos se considerará correcta cuando:

- Los recursos estén organizados según la estructura definida o una ampliación justificada de ella.
- Los documentos PDF existentes conserven sus rutas válidas.
- Los recursos de proyectos estén agrupados en sus carpetas correspondientes.
- No se hayan roto rutas de imágenes existentes por mover o renombrar archivos.
- No existan recursos inventados o presentados como material institucional real sin validación.
- Los contenidos pendientes estén identificados y no se publiquen como hechos confirmados.
- Las imágenes utilizadas tengan contexto correcto y tratamiento accesible.
- Los logos y tipografías correspondan a los recursos institucionales autorizados.

## 11. Relación con otros documentos

- **SPEC-001 · Project Overview:** define el propósito, alcance y dirección general.
- **SPEC-002 · Homepage:** define la estructura y contenido de la página de inicio.
- **SPEC-003 · Interactions & Animations:** define los comportamientos y criterios visuales de movimiento.
- **SPEC-004 · Technical Architecture:** define la organización y las decisiones técnicas de implementación.
- **SPEC-005 · Content & Assets:** define la gestión, organización y validación de contenidos y recursos visuales.
