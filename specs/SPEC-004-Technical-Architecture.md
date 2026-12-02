# SPEC-004 · Technical Architecture

**Proyecto:** Rediseño web de Fundación Univalle Yumbo  
**Versión:** 1.0  
**Estado:** Borrador para revisión  
**Fecha:** 2 de diciembre de 2026

---

## 1. Objetivo

Definir la organización del código, las tecnologías y los criterios técnicos que guiarán la implementación del rediseño, manteniendo el sitio ligero, mantenible y preparado para incorporar nuevas páginas.

## 2. Estado técnico actual

Según el `package.json` compartido, el proyecto utiliza:

| Tecnología / paquete | Versión declarada |
|---|---:|
| Astro | `^5.5.6` |
| Tailwind CSS | `^4.0.9` |
| `@tailwindcss/vite` | `^4.0.9` |
| `@midudev/tailwind-animations` | `^0.2.0` |
| `@justinribeiro/lite-youtube` | `^1.8.2` |

El proyecto utiliza Astro, Tailwind CSS y Vercel para despliegue. No consume actualmente servicios de backend, API ni bases de datos.

**Nota:** se recibió `package.json`, pero no el archivo de bloqueo `pnpm-lock.yaml`. Por tanto, las versiones realmente instaladas y el árbol completo de dependencias deberán comprobarse antes de actualizar.

## 3. Gestor de paquetes

El gestor de paquetes oficial del proyecto será **pnpm**. Todas las instalaciones, actualizaciones y ejecuciones de scripts deberán realizarse con pnpm.

Comandos habituales:

```bash
pnpm install
pnpm dev
pnpm build
pnpm preview
```

Se deberá mantener `pnpm-lock.yaml` como archivo de bloqueo oficial. No se deben generar ni mantener archivos de bloqueo de npm o Yarn (`package-lock.json` o `yarn.lock`) ni mezclar gestores de paquetes en el mismo flujo de trabajo.

## 3. Arquitectura general

El sitio será una aplicación web estática construida con Astro. Astro generará las páginas y entregará HTML al navegador; JavaScript se incorporará únicamente cuando una interacción o animación lo requiera.

No se implementarán en esta etapa:
- Backend propio.
- API propia.
- Base de datos.
- Sistema de autenticación o gestión de usuarios.

## 4. Estructura oficial de carpetas

La siguiente estructura será la referencia para todo el proyecto:

```text
src/
├── components/
│   ├── ui/
│   ├── layout/
│   └── sections/
│
├── layouts/
│   └── MainLayout.astro
│
├── pages/
│   ├── index.astro
│   ├── sobre-nosotros/
│   │   ├── index.astro
│   │   └── components/
│   ├── proyectos/
│   │   ├── index.astro
│   │   └── components/
│   └── estados-financieros/
│       ├── index.astro
│       └── components/
│
├── assets/
├── data/
└── styles/
```

La estructura podrá ampliarse cuando aparezcan nuevas necesidades, manteniendo los criterios de separación definidos a continuación.

### 4.1 Componentes compartidos — `src/components/`

Contendrá elementos reutilizables en distintas páginas:

- `ui/`: elementos pequeños de interfaz, como botones, tarjetas, etiquetas e iconos compuestos.
- `layout/`: elementos estructurales compartidos, como navbar, footer y contenedores.
- `sections/`: secciones completas que puedan reutilizarse en más de una página.

Un componente debe tener una responsabilidad clara y una razón real para reutilizarse. No se crearán componentes únicamente para dividir código que solo se usa una vez y no tiene una función independiente.

### 4.2 Componentes exclusivos — `src/pages/<pagina>/components/`

Cada página podrá tener una carpeta `components` para sus elementos particulares. Por ejemplo, una línea de tiempo propia de «Sobre nosotros» o una galería específica de «Proyectos».

Si un componente comienza a utilizarse en varias páginas, se evaluará trasladarlo a `src/components/`.

### 4.3 Páginas — `src/pages/`

Cada carpeta representa una página y contiene su archivo `index.astro` y, cuando corresponda, sus componentes exclusivos.

Se respetará el enrutamiento basado en archivos de Astro. Por ejemplo, `src/pages/proyectos/index.astro` corresponde a la ruta `/proyectos`.

### 4.4 Layouts — `src/layouts/`

Contendrá las estructuras generales que envuelven las páginas, por ejemplo `MainLayout.astro`, con elementos compartidos como la configuración del documento, metadatos, navbar y footer cuando corresponda.

### 4.5 Recursos, datos y estilos

- `assets/`: imágenes, ilustraciones y otros recursos procesados desde el código.
- `data/`: contenido estructurado que convenga separar del marcado, como listados de proyectos, hitos o cifras.
- `styles/`: estilos globales, fuentes, variables y reglas base.

Los recursos ubicados en `public/` —si se requieren— se reservarán para archivos que deban servirse directamente mediante una URL pública.

## 5. Tecnologías y dependencias

### 5.1 Base del proyecto

- **Astro:** framework principal y generación de páginas estáticas.
- **Tailwind CSS:** sistema principal de utilidades de estilo.
- **Vercel:** plataforma de despliegue existente.

Se conservarán estas tecnologías mientras sigan cubriendo las necesidades del proyecto.

### 5.2 Estrategia de animaciones

Se utilizará una combinación de CSS nativo y Motion:

- **CSS nativo:** transiciones, estados hover/focus, transformaciones sencillas y animaciones que no requieran lógica JavaScript.
- **Motion:** animaciones que necesiten secuencias, aparición al entrar en pantalla, efectos escalonados, animaciones vinculadas al scroll o control programático.

Se retirará `@midudev/tailwind-animations`, ya que no cubre las necesidades visuales previstas.

No se incorporará GSAP en esta etapa. Solo se reconsiderará si aparece un requisito de animación que no pueda resolverse adecuadamente con CSS y Motion.

Motion se utilizará desde módulos JavaScript/TypeScript importados por las páginas o componentes Astro que lo necesiten. No se añadirá una capa de React o Vue únicamente para animar elementos.

### 5.3 Rendimiento y carga

- No cargar Motion globalmente si una página no lo necesita.
- Importar únicamente las funciones requeridas.
- Priorizar `transform` y `opacity` en animaciones.
- Evitar listeners de scroll costosos y animaciones continuas innecesarias.
- Mantener el contenido esencial disponible aunque JavaScript no se ejecute.
- Respetar `prefers-reduced-motion`.
- Comprobar el rendimiento en dispositivos móviles y conexiones limitadas.

## 6. Política de actualización de dependencias

Las dependencias deberán revisarse antes de comenzar la implementación.

La actualización seguirá estos criterios:

1. Revisar las versiones instaladas y las dependencias directas y transitivas mediante `pnpm-lock.yaml`.
2. Consultar las guías oficiales de migración cuando haya cambios de versión mayor.
3. Actualizar de forma controlada, evitando mezclar cambios no relacionados.
4. Ejecutar instalación limpia, compilación (`pnpm build`) y pruebas visuales.
5. Corregir incompatibilidades antes de continuar con el rediseño.

No se actualizará una dependencia únicamente porque exista una versión más reciente. La actualización debe ser compatible y aportar mantenimiento, seguridad o una mejora útil.

Como referencia de consulta al elaborar este documento, la documentación consultada mostraba Astro 7.4.14 y Tailwind CSS 4.3.5. Estas versiones no constituyen una orden de actualización automática: se deberá comprobar compatibilidad con el proyecto y revisar las guías de migración antes de adoptarlas.

## 7. Principios de implementación

- Evitar duplicación de código.
- Mantener una separación clara entre componentes compartidos y componentes específicos de página.
- Preferir componentes Astro para contenido estático y reservar JavaScript para interacciones que lo necesiten.
- Mantener dependencias externas al mínimo necesario.
- No introducir frameworks adicionales sin una necesidad justificada.
- Conservar rutas y contenido de las páginas existentes salvo que un spec posterior indique lo contrario.
- Mantener accesibilidad, diseño responsive y rendimiento como requisitos transversales.

## 8. Criterios de aceptación

La arquitectura se considerará implementada correctamente cuando:

- La estructura de carpetas siga la organización definida en este documento.
- Los elementos compartidos estén centralizados y no duplicados entre páginas.
- Los componentes exclusivos permanezcan dentro de la página correspondiente.
- Las páginas mantengan las rutas esperadas de Astro.
- El sitio pueda compilarse y desplegarse como sitio estático.
- `@midudev/tailwind-animations` haya sido retirado si ya no existe código que dependa de él.
- Motion se cargue únicamente en las páginas o componentes que lo utilicen.
- Las animaciones respeten la preferencia de movimiento reducido.
- La compilación de producción finalice correctamente.

## 9. Pendientes técnicos

Antes de ejecutar las actualizaciones e iniciar la implementación se deberá revisar:

- El archivo `pnpm-lock.yaml`.
- La versión de Node.js utilizada en desarrollo y despliegue.
- Los archivos de configuración de Astro y Tailwind.
- Los componentes y estilos actuales que dependan de `@midudev/tailwind-animations`.
- La compatibilidad de las versiones objetivo con la configuración actual.

Estos puntos quedan como tareas de inspección del repositorio; no se asumirán como resueltos a partir únicamente del `package.json`.

## 10. Relación con otros documentos

- **SPEC-001 · Project Overview:** define el propósito, alcance y dirección general.
- **SPEC-002 · Homepage:** define la estructura y contenido de la página de inicio.
- **SPEC-003 · Interactions & Animations:** define los comportamientos y criterios visuales de movimiento.
- **SPEC-004 · Technical Architecture:** define la organización y las decisiones técnicas de implementación.
- **SPEC-005 · Content & Assets:** definirá la gestión y los requisitos de contenidos y recursos visuales.
