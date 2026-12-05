# Sistema Solar 3D

Simulación interactiva del sistema solar en el navegador, centrada en la Tierra.
Las posiciones de los planetas se calculan de forma aproximada para la fecha simulada.
Tamaños y distancias no están a escala.

## Tecnologías
- HTML + JavaScript (módulos ES)
- [Three.js](https://threejs.org/) 0.160 (cargado desde CDN)
- Texturas generadas proceduralmente (ruido fBm)

## Cómo verlo
Abre `index.html` en un navegador moderno (requiere internet para cargar Three.js).

## Controles
- **Arrastrar:** girar la cámara · **Rueda:** zoom · **Clic en un planeta:** enfocar
- **Teclas 0–9:** cambiar de cuerpo · **Espacio:** pausa
- Barra inferior: velocidad de simulación, volver a hoy, mostrar órbitas y etiquetas

## Próximos pasos
- Texturas realistas para la Tierra y la Luna (ver `docs/`).
