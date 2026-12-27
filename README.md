# Aqua's Translator

Traductor para Windows pensado para servidores de rol en inglés (FiveM, RedM, GTA RP, SA-MP). Corre en segundo plano y traduce lo que escribes dentro del chat del juego usando **Groq (Qwen)** o **Google Gemini**. Si configuras una clave de respaldo y la principal falla, cambia solo a la otra.

## Cómo se usa dentro del juego

1. Abre el chat del juego (por ejemplo, `T` en FiveM).
2. Escribe la frase en español:
   > `Oye hermano, baja el arma o te vuelo la cabeza`
3. Pulsa **`F9`** (se puede cambiar). El programa selecciona el texto (`Ctrl+A`), lo copia (`Ctrl+C`), lo traduce a un inglés natural según el estilo de rol que elegiste y lo pega de vuelta en el chat (`Ctrl+V`):
   > `Yo bro, drop the gun or I'll blow your head off!`

   Si tienes el sonido activado, oirás un aviso corto.
4. Pulsa `Enter` para enviarlo, o activa *Auto-Enter* en la configuración para que se mande solo.

### Comandos de rol (`/me`, `/do`, `/ooc`)

Si el mensaje empieza con un comando de rol, el prefijo se queda tal cual y solo se traduce la acción:

- `/me saca un arma del bolsillo y le apunta` -> `/me pulls a gun out of his pocket and aims at him`
- `/do Se vería sangre en el suelo` -> `/do Blood would be visible on the ground`

## Teclas rápidas

| Tecla | Qué hace |
|---|---|
| **`F9`** (configurable) | **Chat (ES -> EN):** selecciona tu mensaje, lo traduce y lo reemplaza. |
| **`F10`** (configurable) | **Leer (EN -> ES):** traduce el texto seleccionado o copiado y lo muestra en una ventana flotante. |
| **`Alt+S`** (configurable) | **Recortar pantalla (OCR):** eliges un área con el ratón (chat, menús, carteles, diálogos) y la traduce. `Esc` o clic derecho para cancelar. |
| **`F11` / `Ctrl+F11`** | **Traducción en vivo:** muestra u oculta el recuadro sobre la pantalla, o entra en modo ajuste (ver abajo). |
| **Icono en la bandeja** | Junto al reloj de Windows. Desde ahí pausas el programa, ves el historial o abres la configuración. |

## Traducción en vivo de la pantalla

Colocas un recuadro sobre cualquier zona de la pantalla (chat, subtítulos, menús, diálogos) y traduce al español lo que vaya apareciendo ahí. Respeta los colores de cada línea y mantiene en su sitio lo que ya estaba traducido. Los clics atraviesan el recuadro, así que puedes seguir jugando normal.

| Tecla | Qué hace |
|---|---|
| **`F11`** | Muestra u oculta el recuadro. |
| **`Ctrl+F11`** | **Modo ajuste:** muévelo, cambia su tamaño desde los bordes, usa la **rueda** para el tamaño de letra, **Ctrl+rueda** para la opacidad del fondo y **clic derecho** para más opciones. **Doble clic o Enter** para fijarlo. |

**Cómo funciona:** el texto se lee en tu propio PC con el OCR de Windows y solo se envían a la IA los mensajes nuevos, junto con hasta 7 anteriores como contexto para que entienda la escena y el slang. Mientras llega la traducción se ve el original atenuado (y un puntito azul en la esquina). Lo que ya está en español se muestra tal cual, y lo repetido sale de memoria, así que no gastan peticiones.

Cuando fijes el recuadro, haz clic en el juego. Queda sujeto a esa ventana: se mantiene encima del juego, pero si cambias a otra app, esa app lo tapa. Si minimizas o cierras el juego, se oculta con él. Para usarlo en otro juego, pulsa `F11` con ese juego delante y el recuadro se pasa a él.

**OBS, Discord y capturas:** por defecto el recuadro no aparece en streams ni capturas (así lee el texto limpio que hay debajo). Si quieres que se vea en stream, activa **"Mostrar el recuadro en stream / capturas"** desde la bandeja, la ventana de configuración o el clic derecho del modo ajuste. En Windows 11 el juego se lee directamente de su ventana, así que el recuadro no parpadea. En Windows 10 puede notarse un parpadeo leve si el juego no permite esa lectura.

Ajusta el recuadro lo más posible al texto: traduce más rápido y mejor.

### Requisitos de este modo
- El juego tiene que estar en **ventana sin bordes** (*Borderless*). En pantalla completa exclusiva Windows bloquea dibujar encima y capturar la imagen.
- **Windows 10 (versión 2004) o más nuevo** para que el recuadro no se capture a sí mismo. En versiones anteriores funciona, pero parpadea un poco.
- Un idioma con OCR instalado en Windows (el español o el inglés ya lo traen). Sin él también funciona, pero la IA tiene que leer la imagen completa y tarda bastante más.
- **Cupo gratuito:** Gemini gratis permite pocas peticiones por minuto. Si el chat va muy rápido, el programa junta varios mensajes en cada petición. Una **clave de respaldo distinta** (otra cuenta de Google o Groq) suma cupo; repetir la misma clave no sirve.
- **Varias claves:** en cualquiera de los dos campos puedes poner varias separadas por comas. Si una falla o se queda sin cupo, se usa otra. Groq es la más rápida; en la traducción en vivo se prefiere Gemini, que suena más natural, y Groq queda de respaldo.
- Si algo falla, revisa `live_debug.log` (junto al `.exe`): modo de captura, tiempos de cada traducción y errores de la IA.

### Solo SA-MP (opcional)
En la bandeja ve a *Traducción en vivo: qué leer* -> **Solo SA-MP: archivo chatlog.txt**. Lee directo de `Documentos\GTA San Andreas User Files\SAMP\chatlog.txt`. Si lo tienes en otra ruta, cámbiala en `config.json` -> `LiveSampLogPath`.

### Opciones en `config.json`
`LiveChatHotkey`, `LiveEditHotkey`, `LiveSource` (`screen` / `samp`), `LiveFontSize`, `LiveBgOpacity` (0-100), `LiveMinIntervalMs` (solo sin OCR de Windows), `LiveShowInCapture`, `LiveSampLogPath`.

## Estilos de rol

Desde la configuración puedes elegir el tono del personaje:

- **Medieval / Fantasía (estilo The Witcher / Skyrim):** natural y de época, sin arcaísmos exagerados (*thee*, *thou*, *beseech*). Evita expresiones modernas (*OK, cool, bro*) y usa otras acordes (*Alright, Understood, Very well*). Por ejemplo, *"nos vemos luego"* queda *"I'll see you later"*.
- **Pandillero / Callejero:** jerga de barrio y bandas (*yo, bro, homie, cops, bust*).
- **Policial / Legal / EMS:** registro formal, códigos de radio (10-codes), médicos y abogados.
- **Cotidiano / Civil:** inglés normal de calle para civiles, mecánicos o tiendas.
- **Viejo Oeste (RedM):** vocabulario de finales del siglo XIX (*partner, reckon, sheriff*).
- **Mafioso / Alta sociedad:** trato formal y frío para crimen organizado.

## Cómo ponerlo a funcionar

### 1. Qué necesitas
- **Windows 10 (2004 o superior)** o **Windows 11**.
- Una **API key gratuita** de **Google Gemini** o **Groq**.
- El juego en **ventana sin bordes** (*Borderless*) si vas a usar la traducción en vivo o el recorte de pantalla.

### 2. Consigue tu API key
Puedes sacar una de estas dos, o las dos si quieres tener respaldo:

- **Google Gemini:** entra en [Google AI Studio](https://aistudio.google.com/app/apikey), inicia sesión con tu cuenta de Google, pulsa **Create API key** y copia la clave.
- **Groq (Qwen):** entra en [Groq Console](https://console.groq.com/keys), inicia sesión, crea una clave nueva y cópiala.

> El programa no trae claves: cada persona usa la suya.

### 3. Configura y abre el programa
1. Descarga `AquasTranslator.exe` y guárdalo en una carpeta cualquiera de tu PC.
2. Ábrelo con doble clic. Si salta el aviso de Windows SmartScreen (el ejecutable no está firmado digitalmente), pulsa **Más información** -> **Ejecutar de todas formas**.
3. En la ventana que se abre:
   - Pega tu clave de **Google Gemini** o **Groq** en el campo de API Key (y la segunda en *Fallback API Key* si quieres respaldo).
   - Elige el estilo de rol y las teclas que te resulten cómodas.
   - Pulsa **Guardar y Activar**.
4. Si prefieres hacerlo antes de abrirlo, renombra `config.example.json` a `config.json`, pega tu clave en `"ApiKey"` y guarda.
5. El programa queda minimizado en la bandeja del sistema (junto al reloj), listo para usar dentro del juego.

## Archivos del repositorio

- **`AquasTranslator.exe`**: ejecutable de Windows, no hace falta instalar nada más.
- **`config.example.json`**: plantilla de configuración sin claves (al guardar desde la app se crea tu `config.json` local).
- **`LICENSE`**: condiciones de uso (código cerrado).

## Licencia (código cerrado)

Copyright (c) 2026 **Alarios**. Todos los derechos reservados.

Aqua's Translator es software de código cerrado. Puedes descargar y usar el ejecutable oficial para uso personal. No está permitido redistribuirlo, revenderlo, modificarlo ni hacerle ingeniería inversa. Más detalles en [LICENSE](LICENSE).
