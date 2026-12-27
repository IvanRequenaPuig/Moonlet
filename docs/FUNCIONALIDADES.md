# Funcionalidades detalladas de Moonlet v2

## 1. Experiencia principal: el planeta interactivo

- Planeta 3D púrpura que ocupa toda la pantalla.
- Controles de rotación (ratón / touch / teclado).
- Puntos de interés (hotspots) que se revelan al girar o al hacer scroll.
- Sistema de “estrellas encontradas” (contador de descubrimientos).
- Navegación lateral (rail) con indicadores de progreso por parada.
- Botón de sonido (mute / unmute).
- Animación de carga (“despertar el planeta”) con barra de progreso.

## 2. Las seis aventuras

### 2.1 El Observatorio — “Hola, IA”
**Concepto:** Qué es la inteligencia artificial y cómo “piensa”.

El niño mira dentro de un “cerebro” de IA y descubre de forma visual y jugable las ideas básicas de modelos, predicción y aprendizaje.

### 2.2 El Molino de Palabras — “Palabras mágicas”
**Concepto:** La importancia de un buen prompt.

El niño alimenta un molino con palabras claras y ve cómo un deseo difuso se convierte en una instrucción precisa que la IA puede entender.

### 2.3 El Caballete Gigante — “Pinta con palabras”
**Concepto:** Generación de imágenes a partir de texto (text-to-image).

El niño describe lo que imagina y el caballete “pinta” la escena. Aprende la relación entre palabras y resultados visuales.

### 2.4 La Carpa de Historias — “Estudio de historias”
**Concepto:** Generación de narrativa / storytelling con IA.

El niño tira tres dados (héroe, lugar y problema) y construye una historia. La IA le ayuda a completar y mejorar el relato.

### 2.5 El Castillo de Juguetes — “Creadores de juegos”
**Concepto:** Diseño de niveles / juego asistido por IA.

El niño construye un nivel sencillo y ve cómo un personaje lo recorre. Puede ajustar dificultad y observar el resultado.

### 2.6 El Faro — “Seguro y listo”
**Concepto:** Seguridad, privacidad y uso responsable de la IA.

Cinco lámparas = cinco promesas. El niño aprende reglas prácticas: no compartir datos personales, verificar la información, etc.

## 3. Interfaz de las actividades (Sheets)

- Ventana modal centrada con diseño “navy + cobre”.
- Tipografía grande y legible (Anton / Sora).
- Feedback inmediato (pasos completados, respuestas correctas/incorrectas).
- Botones de acción grandes y táctiles.
- Texto de ayuda contextual en la parte inferior.

## 4. Panel para padres (Drawer)

- Accesible desde el encabezado.
- Explica el objetivo pedagógico de Moonlet.
- Información sobre las clases y el contenido.
- Diseño limpio en tonos crema y ciruela.

## 5. Sección final / formulario

- Llamada a la acción: “¿Listo para el despegue?”
- Formulario de previsualización / reserva de clase gratuita.
- Mensaje de confirmación (en la versión real se enviaría; en la preview no se guarda nada).

## 6. Accesibilidad y usabilidad

- Soporte completo de teclado.
- `prefers-reduced-motion` respetado.
- Etiquetas ARIA y roles semánticos.
- Contraste alto en textos importantes.
- Diseño responsive (móvil primero en algunos elementos).
