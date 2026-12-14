# Flores amarillas

Tarjeta interactiva hecha con HTML, CSS y JavaScript. Al abrirla aparece un saludo iluminado letra por letra. Al pulsar el botón, la tarjeta muestra una escena de flores animadas con música.

## Cómo verla

1. Descarga el repositorio desde **Code → Download ZIP** y descomprime el archivo.
2. Abre [index.html](./index.html) en el navegador.
3. Pulsa **CLICK AQUÍ** para pasar del saludo a las flores.

La página funciona sin instalar dependencias. La fuente y el audio se cargan desde internet.

## Cómo funciona

- **HTML** define las dos escenas y el reproductor de audio.
- **CSS** usa `@keyframes` y `animation-delay` para escalonar el brillo de las letras y la apertura de las flores. En pantallas de hasta 574 px se reduce el tamaño del saludo.
- **JavaScript** controla el cambio de escena y genera corazones con diferentes tamaños, colores y posiciones. La función `createHearts()` retira cada elemento del documento después de la animación.
