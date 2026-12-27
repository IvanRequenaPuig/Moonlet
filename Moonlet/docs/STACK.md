# Stack tecnológico — Moonlet v2

## Resumen

| Componente              | Tecnología / detalle                                      |
|-------------------------|-----------------------------------------------------------|
| Lenguaje principal      | JavaScript (ES modules / vanilla)                         |
| Marcado                 | HTML5 semántico                                           |
| Estilos                 | CSS3 + Custom Properties (variables CSS)                  |
| Tipografías             | Anton, Sora, Fraunces, Figtree (Google Fonts)             |
| Renderizado 3D          | WebGL (canvas) + modelos y texturas empaquetados          |
| Carga de assets         | CDN CloudFront (Higgsfield)                               |
| Arquitectura de página  | Loader + iframe (`srcdoc`)                                |
| Tamaño aproximado       | ~17 MB de modelos + texturas                              |
| Frameworks              | Ninguno (vanilla)                                         |
| Backend                 | Ninguno (experiencia 100 % cliente)                       |

## Arquitectura de carga

1. El usuario abre `src/index.html` (el **loader**).
2. El loader muestra una pantalla de espera con el logo de Moonlet y una barra de progreso.
3. Descarga la página completa desde el CDN (`e6033923-6760-41d0-bf6b-375950aca2d5.html`).
4. Inserta el contenido en un `<iframe>` mediante `srcdoc`.
5. El contenido principal comunica el progreso de carga al loader mediante `postMessage` (eventos `moonlet.p` y `moonlet.ready`).
6. Cuando todo está listo, el loader desaparece con una transición suave.

## Colores principales (tema)

```css
--night:   #0b0a24;   /* fondo */
--ink:     #fbf6ea;   /* texto principal */
--gold:    #f4c95d;   /* acentos dorados */
--plum:    #5b3f8c;   /* púrpura */
--cream:   #f6ead2;   /* crema */
--paper:   #fbf3e1;   /* paneles claros */
```

## Notas técnicas

- Los modelos 3D y texturas son demasiado pesados para un proyecto Aura típico, por eso se alojan en CDN.
- El loader incluye reintentos de descarga (hasta 3 intentos) y mensaje de error amigable.
- La experiencia está optimizada para pantallas táctiles y escritorio.
- Se respeta `prefers-reduced-motion` para usuarios sensibles al movimiento.
