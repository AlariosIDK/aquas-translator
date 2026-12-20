# 🎮 Aqua Traslate (FiveM / RedM / GTA RP / SA-MP)

Programa nativo de Windows diseñado para **servidores de rol en inglés**. Funciona en segundo plano de forma silenciosa y traduce tus frases directamente dentro del chat del juego en milisegundos usando IA de **Groq (Qwen)** o **Google Gemini** (con respaldo automático entre ambas si configuras una clave de respaldo).

---

## ⚡ ¿Cómo funciona dentro del juego?

1. Abres el chat del juego (por ejemplo presionando `T` en FiveM).
2. Escribes lo que vas a decir en **español**:
   > *Ejemplo:* `Oye hermano, baja el arma o te vuelo la cabeza`
3. Presionas la tecla rápida (por defecto **`F9`**):
   - El programa selecciona tu texto (`Ctrl+A`), lo copia (`Ctrl+C`).
   - Gemini lo traduce al instante al inglés de rol con jerga callejera y naturalidad.
   - Pega automáticamente la traducción en el chat (`Ctrl+V`):
   > *Resultado en el chat:* `Yo bro, drop the gun or I'll blow your head off!`
   - Escuchas un suave sonido de confirmación.
4. Presionas `Enter` para enviar (o activas la opción de *Auto-Enter* en configuración para que lo envíe de inmediato).

### ✨ Soporte exclusivo para comandos de rol (`/me`, `/do`, `/ooc`)
Si usas comandos de acción de rol, el programa los detecta y mantiene el comando intacto, traduciendo únicamente la acción:
- `/me saca un arma del bolsillo y le apunta` ➡️ `/me pulls a gun out of his pocket and aims at him`
- `/do Se vería sangre en el suelo` ➡️ `/do Blood would be visible on the ground`

---

## 🛠️ Controles y Teclas Rápidas

| Tecla | Acción |
|---|---|
| **`F9`** *(Configurable)* | **Traducir en Chat (ES ➡️ EN):** Selecciona tu texto en el chat, lo traduce a inglés de rol y lo reemplaza automáticamente. |
| **`F10`** *(Configurable)* | **Leer texto seleccionado / copiado (EN ➡️ ES):** Selecciona cualquier texto con el ratón o cópialo, y presiona `F10` para ver la traducción en una notificación flotante de Windows. |
| **`Alt+S`** *(Configurable)* | **Traducir área con el ratón (OCR Visual):** Abre el selector de pantalla para recortar con el ratón cualquier parte del juego (chat, menús, carteles, diálogos) y traducirlo al instante. Presiona `Esc` o clic derecho para cancelar. |
| **`F11` / `Ctrl+F11`** | **Traducción en vivo:** mostrar/ocultar el recuadro que traduce en tiempo real lo que hay en esa parte de la pantalla / moverlo y cambiar su tamaño (ver abajo). |
| **Bandeja del sistema** | Icono junto al reloj de Windows para pausar el traductor, ver el historial de rol o abrir la configuración. |

---

## 📺 Traducción en vivo de la pantalla (cualquier juego o app)

Un recuadro que pones encima de cualquier parte de la pantalla (el chat del juego, diálogos, subtítulos, menús…) y que **traduce al español todo el texto que aparezca ahí**, en cuanto cambia. Usa letra sólida con contorno y el color original de cada línea. Los clics lo atraviesan, así que no molesta para jugar.

| Tecla | Acción |
|---|---|
| **`F11`** | Mostrar / ocultar la traducción en vivo. |
| **`Ctrl+F11`** | **Modo ajuste:** arrastra el recuadro, estíralo desde los bordes, **rueda** = tamaño de letra, **Ctrl+rueda** = opacidad del fondo, **clic derecho** = opciones. **Doble clic o Enter** para fijarlo. |

**Se queda encima del juego, no de todo:** al fijar el recuadro, haz clic en el juego. El recuadro se pega a esa ventana: queda siempre encima del juego, pero si abres otra aplicación, esa aplicación lo tapa igual que al juego. Si minimizas o cierras el juego, desaparece con él. Para pegarlo a otro juego, pulsa `Ctrl+F11`, colócalo y fíjalo de nuevo.

**Stream / capturas:** por defecto el recuadro **no sale** en OBS, Discord ni capturas (así la lectura ve el texto original de debajo). Para que tus espectadores lo vean: bandeja → **"Mostrar el recuadro en stream / capturas"** (también en el clic derecho del modo ajuste). Con eso activado, el programa lee la imagen directamente de la ventana del juego. Si el juego no lo permite, el recuadro se oculta un instante en cada lectura y en el stream se nota un parpadeo leve.

**Consejo:** cuanto más ajustado esté el recuadro al texto que quieres traducir, más rápido y mejor lee.

### Requisitos
- El juego debe estar en **ventana sin bordes** (*Borderless*). En pantalla completa exclusiva Windows no deja dibujar nada encima ni capturar la imagen.
- **Windows 10 (versión 2004) o más nuevo** para que el recuadro no salga en su propia captura. En versiones antiguas también funciona, pero parpadea un poco.
- Cada vez que cambia el texto de dentro del recuadro se hace una petición a la IA (como mucho cada 1,2 s; ajustable en `config.json` → `LiveMinIntervalMs`). Con la capa gratuita, si el texto cambia muy rápido puede salir un aviso de límite y se reintenta solo.
- Si algo no va bien, el archivo `live_debug.log` (junto al .exe) registra cada lectura, lo que respondió la IA y a qué ventana se pegó el recuadro.

### Opcional: SA-MP
En la bandeja → *Traducción en vivo: qué leer* → **Solo SA-MP: archivo chatlog.txt**, lee el chat de SA-MP directamente del archivo `Documentos\GTA San Andreas User Files\SAMP\chatlog.txt` (otra ruta: `config.json` → `LiveSampLogPath`).

### Ajustes en `config.json`
`LiveChatHotkey`, `LiveEditHotkey`, `LiveSource` (`screen` / `samp`), `LiveFontSize`, `LiveBgOpacity` (0-100), `LiveMinIntervalMs`, `LiveShowInCapture`, `LiveSampLogPath`.

---

## 🎭 Estilos de Rol disponibles

En la ventana de configuración puedes cambiar el tono según tu personaje:
- 🗡️ **Medieval / Fantasía (Estilo The Witcher / Skyrim):** Lenguaje natural, creíble y con ambientación de época sin caer en modismos antiguos exagerados (sin *thee/thou/beseech*). Prohibidas palabras del siglo XXI (*OK, cool, bro*), usando alternativas naturales como *Alright, Understood, Very well*. Despedidas directas: *"nos vemos luego"* ➡️ *"I'll see you later"*.
- 🔫 **Pandillero / Callejero (Street & Gangs):** Ideal para bandas, barrios, mafia callejera (usa jerga como *yo, bro, homie, cops, bust*).
- 🚓 **Policial / Legal / EMS:** Vocabulario formal para agentes de policía, radio 10-codes, médicos y abogados.
- 👤 **Cotidiano / Civil:** Para civiles normales, mecánicos, tiendas (inglés conversacional moderno).
- 🤠 **Viejo Oeste (RedM):** Vocabulario de finales del siglo XIX para Red Dead Redemption RP (*partner, reckon, sheriff*).
- 💼 **Mafioso / Alta Sociedad:** Diálogos sofisticados pero intimidantes para mafia organizada.

---

## 🚀 Cómo ponerlo en marcha (paso a paso)

### 1. Requisitos
- **Windows 10 (versión 2004 o superior)** o **Windows 11**.
- Una **API key propia** (gratuita) de **Google Gemini** o de **Groq**.
- El juego en modo **ventana sin bordes** (*Borderless*) si usas la traducción en vivo o el recorte de pantalla.

### 2. Obtener tu clave API gratuita
Puedes usar cualquiera de estas dos (o ambas para respaldo automático):

- **Google Gemini:**
  1. Entra en [Google AI Studio](https://aistudio.google.com/app/apikey).
  2. Inicia sesión con tu cuenta de Google.
  3. Haz clic en **"Create API key"** y copia la clave generada.
- **Groq (Qwen):**
  1. Entra en [Groq Console](https://console.groq.com/keys).
  2. Inicia sesión o crea una cuenta.
  3. Crea una nueva clave y cópiala.

> **Importante:** Este programa **no incluye claves API**. Cada usuario debe configurar la suya.

### 3. Configurar y ejecutar
1. Descarga `AquaTraslate.exe` y colócalo en una carpeta de tu PC.
2. Ejecuta **`AquaTraslate.exe`** haciendo doble clic. *(Si Windows SmartScreen muestra un aviso porque no está firmado digitalmente, haz clic en "Más información" → "Ejecutar de todas formas".)*
3. En la ventana de configuración:
   - Pega tu clave de **Google Gemini** o **Groq** en el campo de API Key (y opcionalmente la otra como respaldo en *Fallback API Key*).
   - Elige el **estilo de rol** que prefieras y las **teclas rápidas** (`F9`, `F10`, `Alt+S`, etc.).
   - Haz clic en **"Guardar y Activar"**.
4. *(Opcional)* También puedes renombrar `config.example.json` a `config.json`, pegar tu clave en `"ApiKey"` y guardar antes de abrir el programa.
5. El programa se minimizará a la **bandeja del sistema** (junto al reloj de Windows) y quedará listo para usarse dentro del juego.

---

## 📁 Archivos incluidos

- **`AquaTraslate.exe`**: Programa ejecutable de Windows (no requiere instalar dependencias).
- **`config.example.json`**: Plantilla de configuración sin claves (al guardar desde el programa se genera tu `config.json` local).
- **`LICENSE`**: Términos de uso (software de código cerrado).

---

## 🔒 Licencia — Código cerrado

Copyright (c) 2026 **Alarios**. Todos los derechos reservados.

Este programa es de **código cerrado** (no es open source). Se permite descargar y usar el ejecutable oficial para uso personal; no está permitido redistribuir, revender, modificar ni realizar ingeniería inversa del software. Consulta el archivo [LICENSE](LICENSE) para más detalles.
