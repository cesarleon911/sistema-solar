# Diseño: texturas realistas para la Tierra y la Luna

**Fecha:** 2026-12-05 · **Tamaño:** cambio pequeño · **Estado:** pendiente de aprobación

## Intención
Proyecto personal de prueba. La Tierra actual no se ve realista porque sus continentes
se generan con ruido aleatorio. El objetivo es que la Tierra y la Luna se vean como en
las fotografías reales. El resto de planetas queda igual (no son prioridad).

## Objetivos
- Tierra con continentes reales, nubes reales, luces de ciudades en el lado nocturno,
  brillo especular del sol sobre los océanos y relieve (normal/bump map).
- Luna con su superficie real (mares, cráteres) y relieve.
- Datos de Tierra y Luna (y rutas de texturas + fuentes) en `datos/planetas.json`.

## No-objetivos
- No se tocan Mercurio, Venus, Marte, Júpiter, Saturno, Urano, Neptuno ni el Sol.
- No se cambian órbitas, escalas ni la interfaz.

## Anti-objetivos (sería un fracaso aunque "funcione")
- Que la página dependa de servidores ajenos para mostrarse.
- Que la carga se vuelva lenta (texturas > ~10 MB en total).
- Usar imágenes con licencia dudosa.

## Enfoques considerados
| Enfoque | Ventaja | Desventaja | Decisión |
|---|---|---|---|
| A) Texturas descargadas en `texturas/` | Offline, controlado, sin terceros | Requiere servidor local | **Elegido** |
| B) Texturas desde URL externa | Sin descargas | Depende de terceros, se rompe | Descartado |
| C) Mejorar ruido procedural | Sin archivos | Continentes inventados: no cumple | Descartado |

## Decisiones (propuestas de Claude, a confirmar)
- **Fuentes de imagen:** NASA, dominio público (sin obligación de cita, aun así se cita):
  - Tierra día: NASA Visible Earth — *Blue Marble Next Generation*.
  - Tierra noche: NASA Earth Observatory — *Black Marble*.
  - Nubes: NASA Visible Earth — mapa de nubes global.
  - Luna: NASA Scientific Visualization Studio — *CGI Moon Kit* (datos LRO), color + desplazamiento.
- **Resolución:** 2048×1024 (equilibrio calidad/peso, ~1–2 MB por imagen).
- **Datos científicos** (diámetro, distancias, etc.) de Tierra y Luna: Claudia verifica con
  fuentes universitarias, sin Wikipedia.
- **Render de la Tierra:** shader que mezcla día/noche según la dirección del Sol,
  océanos con máscara especular, nubes en capa aparte (ya existe), atmósfera actual se mantiene.
- **Respaldo:** si una textura no carga, se usa la textura procedural actual (la página nunca queda en negro).
- **Seguridad:** añadir `integrity` (SRI) / fijar versión de Three.js; el JSON se lee con
  `fetch` y se valida antes de usarlo; nada de `innerHTML` con datos del JSON sin escapar.
- **Ejecución:** abrir con servidor local (`python -m http.server` dentro de `proyecto clase 2`).

## Queda a criterio del implementador
- Nombres exactos de archivos de textura y estructura interna del JSON.
- Ajustes finos de iluminación/exposición.
