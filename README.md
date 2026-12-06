# FryIA · Monitor web

Página que muestra en tiempo real lo que publica el traductor Braille FryIA (ESP32-S3) por MQTT:

- Corriente total, voltaje del bus, corriente de un punto y temperatura, con indicadores y gráficas (todas juntas y una por variable, con la línea de límite de protección).
- El modo en que está el sistema (Normal, Escritura, Lectura, Prueba, Falla), con una réplica de la pantalla de ese modo, el texto escrito, la frase en lectura, los puntos levantados y las teclas oprimidas.
- Una copia exacta de la pantalla TFT del dispositivo.
- Exportar los datos a CSV.

Colores del tema **Terminal** del dispositivo.

## Publicar con GitHub Pages

1. Crea un repositorio público (por ejemplo `fryia-monitor`) y sube `index.html` a la raíz.
2. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`, **Save**.
3. Al minuto la página queda en `https://TU-USUARIO.github.io/fryia-monitor/`.

## Conexión

| | Dispositivo (firmware) | Página |
|---|---|---|
| Servidor | `broker.emqx.io:1883` (TCP) | `wss://broker.emqx.io:8084/mqtt` |
| Tema | `MQTT_TEMA` en `config.h` | campo "Tema del dispositivo" |

Temas que publica el dispositivo:

- `TEMA/estado`: JSON cada 0,5 s (variables, modo, celdas, texto).
- `TEMA/pantalla`: imagen de la pantalla en RLE (RGB565) cada segundo si cambió, y completa cada 10 s.
- `TEMA/conexion`: `en_linea` al conectarse.

El servidor es público: cualquiera que conozca el tema puede ver los datos (no se envía nada privado). El tema se puede cambiar en la página (se recuerda en el navegador) o con `?tema=fryia/otro-tema` en la dirección.

`?demo` en la dirección (o el botón **Simulación**) muestra datos simulados para probar la página sin el dispositivo.
