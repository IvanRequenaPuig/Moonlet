# Moonlet v2 — Aventuras de IA para niños curiosos

> Un pequeño planeta púrpura donde los niños de 7 a 12 años aprenden cómo funciona la Inteligencia Artificial **jugando**: giran el planeta, tocan lo que encuentran y se adentran en **seis aventuras**.

---

## Autor

**Ivan Requena Puig**

---

## Descripción del proyecto

**Moonlet** es una experiencia web interactiva y educativa diseñada para acercar la inteligencia artificial a los niños de forma lúdica, segura y comprensible.

El usuario explora un planeta 3D interactivo. Al girarlo y tocar puntos de interés, desbloquea seis “paradas” o aventuras que enseñan conceptos clave de la IA mediante mini-juegos y actividades:

| Parada              | Nombre en español          | Concepto que enseña                          |
|---------------------|----------------------------|----------------------------------------------|
| The Observatory     | El Observatorio            | ¿Qué es la IA? Cómo “piensa”                 |
| The Word Mill       | El Molino de Palabras      | Prompts claros y magia de las palabras       |
| The Giant Easel     | El Caballete Gigante       | Generación de imágenes a partir de texto     |
| The Story Tent      | La Carpa de Historias      | Generación de historias / narrativa con IA   |
| The Toy Castle      | El Castillo de Juguetes    | Creación de juegos / niveles con IA          |
| The Lighthouse      | El Faro                    | Seguridad, privacidad y uso responsable      |

Al final hay una sección orientada a padres y un formulario de previsualización / reserva de clases.

---

## Capturas de pantalla

### Vista principal del planeta

![Vista inicial del planeta Moonlet](assets/01-hero-planeta.png)

### Menú / navegación

![Menú de navegación](assets/menu.png)

### 1. El Observatorio — Hola, IA

![Aventura El Observatorio](assets/observatorio.png)

### 2. El Molino de Palabras — Palabras mágicas

![Aventura Magic Words](assets/MagicWords.png)

### 3. El Caballete Gigante — Pinta con palabras

![Aventura Paint with Words](assets/PainWithWords.png)

### 4. La Carpa de Historias — Estudio de historias

![Aventura Story Studio](assets/StoryStudio.png)

### 5. El Castillo de Juguetes — Creadores de juegos

![Aventura Game Makers](assets/GameMakers.png)

### 6. El Faro — Seguro y listo

![Aventura Safe & Smart](assets/SafeYSmart.png)

### Panel para padres (Drawer)

![Panel para padres](assets/Drawer.png)

### Formulario final

![Formulario de reserva](assets/Formulario.png)

---

## Funcionalidades principales

- **Planeta 3D interactivo** (WebGL / Three.js o similar) que se puede girar con el ratón o el dedo.
- **Seis aventuras educativas** con mini-juegos y actividades interactivas.
- **Sistema de progreso** con indicadores visuales (rail de navegación, estrellas encontradas).
- **Hojas de actividad (sheets)** con interfaz amigable para niños (botones grandes, tipografía clara, feedback inmediato).
- **Panel para padres** (drawer) con explicaciones sobre el contenido pedagógico.
- **Formulario de contacto / reserva** de clases gratuitas de previsualización.
- **Diseño responsive** (móvil, tablet y escritorio).
- **Accesibilidad**: soporte de teclado, `prefers-reduced-motion`, etiquetas ARIA.
- **Carga progresiva** con pantalla de espera y barra de progreso.
- **Sonido opcional** (botón de mute).

---

## Stack tecnológico

| Capa              | Tecnología                          |
|-------------------|-------------------------------------|
| Frontend          | HTML5, CSS3 (custom properties), JavaScript vanilla |
| 3D / Visuales     | Canvas WebGL + modelos/texturas (≈17 MB) |
| Tipografías       | Anton, Sora, Fraunces, Figtree (Google Fonts) |
| Hosting de assets | CDN de Higgsfield / CloudFront      |
| Arquitectura      | Página cargadora (loader) + iframe con el contenido principal |
| Estilo visual     | Tema “noche púrpura + oro + crema”  |

> Nota: el contenido principal (modelos 3D, texturas y lógica de las aventuras) está alojado en un CDN externo porque el tamaño total supera los límites típicos de un proyecto Aura. El archivo `src/index.html` actúa como **loader** que descarga e inserta la página completa.

---

## Estructura del repositorio

```
Moonlet/
├── README.md                 ← Este archivo
├── docs/
│   ├── FUNCIONALIDADES.md    ← Descripción detallada de cada aventura
│   ├── STACK.md              ← Detalles técnicos
│   └── TRADUCCIONES.md       ← Textos originales → español
├── src/
│   ├── index.html            ← Página cargadora (loader) – inglés
│   └── index.es.html         ← Página cargadora (loader) – español
└── assets/
    ├── 01-hero-planeta.png
    ├── menu.png
    ├── observatorio.png
    ├── MagicWords.png
    ├── PainWithWords.png
    ├── StoryStudio.png
    ├── GameMakers.png
    ├── SafeYSmart.png
    ├── Drawer.png
    └── Formulario.png
```

---

## Cómo ver el proyecto

1. Abre `src/index.html` (o `src/index.es.html` para la versión en español del loader) en un navegador moderno (Chrome, Firefox, Safari, Edge).
2. La página descargará automáticamente el contenido principal desde el CDN.
3. Espera a que el planeta “despierte” (puede tardar unos segundos en conexiones lentas).
4. Gira el planeta, toca los puntos de interés y explora las seis aventuras.

> **Requisito**: conexión a internet (los modelos y texturas se cargan desde CloudFront).

---

## Público objetivo

- **Niños**: 7–12 años
- **Padres y educadores**: que quieran introducir la IA de forma segura y lúdica
- **Escuelas**: posible uso en talleres o clases de introducción a la IA

---

## Licencia y uso

Este repositorio contiene el **loader**, la documentación y las capturas de pantalla. El contenido principal (modelos, texturas y lógica de las aventuras) está alojado en un CDN de terceros y pertenece a su autor.

---

## Contacto del autor

**Ivan Requena Puig**

---

*Moonlet v2 — Un pequeño planeta, grandes ideas.*
