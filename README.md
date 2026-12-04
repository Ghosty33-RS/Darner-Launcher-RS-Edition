# RS EDITION · Darner Launcher V6

Launcher de escritorio para **Windows** con interfaz neón (tema *Vice City*) que te permite elegir el ejecutable de tu juego, gestionar `darner.exe` y lanzar todo con los parámetros que quieras desde un solo botón: **JUGAR**.

> Hecho por **RebeccaRxS99** · Sin afiliación con Microsoft, desarrolladores, editores ni NVIDIA.

---

## Capturas

<p align="center">
  <img src="images/menu-juego.png" alt="Enrutado y Juego" width="100%">
</p>

<p align="center">
  <img src="images/menu-instalar.png" alt="Instalar y Novedades" width="49%">
  <img src="images/menu-ajustes.png" alt="Ajustes y Tools" width="49%">
</p>

## Para qué sirve: launcher para Darner

Este launcher está hecho **específicamente para [Darner](#qué-es-darner)** (`darner.exe`). Es la forma cómoda de usarlo: en vez de escribir comandos a mano, eliges el juego, ajustas las opciones y pulsas **JUGAR**.

### ¿Qué es Darner?

Darner es el emulador que ejecuta el juego en tu PC (`darner.exe`). Se lanza con un comando como `darner.exe play "juego.exe" [opciones]`, y el launcher se encarga de construir ese comando por ti. Según la propia aplicación, Darner está en desarrollo temprano y la compatibilidad varía según el título.

> Este launcher es una herramienta independiente: **no incluye Darner**. Descarga `darner.exe` desde el propio launcher (botón *Darner | GTA VI | RS Edition*) o colócalo tú junto al juego.

## Qué es

`RS_EDITION_Launcher.exe` es una aplicación de escritorio construida con **Tauri 2** (backend en Rust + interfaz web renderizada con WebView2). Es un ejecutable único de unos 11 MB; no necesita Node, Python ni navegador aparte.

El launcher **no es el emulador**: es un panel de control que:

- guarda la ruta de tu juego y de `darner.exe`,
- construye la línea de comandos con tus ajustes,
- descarga y actualiza `darner.exe` desde un *manifest* (con verificación SHA-256),
- lanza el juego y lleva estadísticas de uso.

## Requisitos

| Requisito | Detalle |
|---|---|
| Sistema | Windows 10 / 11 (64 bits) |
| WebView2 | Runtime de Microsoft Edge WebView2 (viene con Windows 11 y con Edge actualizado) |
| RAM | 32 GB o más recomendados (requisito indicado por Darner) |
| Disco | SSD |
| GPU | NVIDIA RTX con driver reciente (FG 3x/4x/6x solo en RTX 50) |
| Juego | Únicamente copias legales propias |

## Instalación y primer uso

1. Descarga `RS_EDITION_Launcher.exe` y colócalo en una carpeta que quieras (por ejemplo `C:\RS_EDITION\`). No requiere instalador.
2. Ejecútalo. Si Windows SmartScreen muestra un aviso de *editor desconocido*, pulsa **Más información → Ejecutar de todas formas**.
3. En la pestaña **Enrutado & Juego**:
   1. **Paso 01** – pulsa **EXAMINAR .EXE** y elige el ejecutable del juego (por ejemplo `game_scarlett_master.exe`).
   2. **Paso 02** – pulsa **Darner | GTA VI | RS Edition** para descargar `darner.exe`, o indica su ruta con **EXAMINAR**. Si lo dejas vacío, se usa el instalado o el que esté junto al juego.
   3. **Paso 03** – revisa el comando de ejecución generado.
4. Pulsa **JUGAR**.

## Verificar la integridad del archivo

Antes de ejecutarlo, comprueba que el `.exe` que descargaste es el original comparando su hash **SHA-256**:

| Archivo | Tamaño | SHA-256 |
|---|---|---|
| `RS_EDITION_Launcher.exe` | 11 658 752 bytes | `adb8652ea43abf193617d385e54540cad24fbb9da3cb583a499f34f9ad4f160b` |

**PowerShell**

```powershell
Get-FileHash .\RS_EDITION_Launcher.exe -Algorithm SHA256
```

**Símbolo del sistema (CMD)**

```bat
certutil -hashfile RS_EDITION_Launcher.exe SHA256
```

El resultado debe coincidir **exactamente** con el hash de la tabla (mayúsculas o minúsculas da igual). Si es distinto, **no lo ejecutes**: el archivo está corrupto o ha sido modificado. Descárgalo de nuevo desde la fuente oficial.

> Este hash corresponde a la versión publicada del launcher. Cada vez que se publique una nueva versión, actualiza esta tabla.

## Secciones de la interfaz

### 01 · Enrutado & Juego
- Tarjetas de estado: versión local de `darner.exe`, última versión del manifest, juego seleccionado y jugadores en línea (opcional).
- **Biblioteca**: última vez jugado, número de sesiones y tiempo total. Botón *Reiniciar* para ponerlo a cero.
- Botones **Comprobar manifest**, **Cerrar JUEGO** (cierra el proceso de Darner) y **JUGAR**.
- Barra de progreso de descarga con verificación **SHA-256**; si reemplaza una versión anterior conserva una copia `darner.exe.bak`.
- Vista previa en vivo del comando que se va a ejecutar.

> **Cierra el juego desde el launcher.** Con el botón **Cerrar JUEGO** puedes cerrar el juego sin entrar al menú de edición dentro del juego (**F1**). Así, ese menú queda libre para lo que realmente sirve: ajustar los valores del videojuego.

### 02 · Instalar & Novedades
Novedades del manifest, guía de instalación, notas de fiabilidad y cómo comprobar tu PC y GPU (`winver`, Administrador de tareas → Rendimiento).

### 03 · Ajustes & Tools
**Parámetros de lanzamiento**

| Ajuste | Opciones |
|---|---|
| Perfil / Consola | `--series-s`, `--series-x`, sin perfil |
| Resolución | Automático, 1080p → 1440p, 1440p, 4K |
| Límite de FPS | `--fps 30`, `60`, `120`, sin límite |
| Frame Generation | Auto, 2x, 3x, 4x, 6x |
| Tipo de FG | Auto, DLSS, FSR 3 |
| Calidad de texturas | low, medium, high |
| RAM Trim | aggressive, balanced, off |
| GPU / Adaptador | Texto libre (`DARNER_ADAPTER`), útil con varias GPU |
| Argumentos avanzados | `NOMBRE=VALOR` se pasa como `--set`; el resto, tal cual |

**Casillas:** precargar shaders (`--preload`), actualizar `darner.exe` automáticamente, `DARNER_POOL_TRIM=1`, `DARNER_REFLEX=on`, minimizar/ocultar el launcher al jugar y contarme en «jugadores en línea».

**Herramientas Darner:** precargar shaders, limpiar caché, descargar DLSS / FSR 3 / D3D12 (Win 10) / MFG Unlocker, y abrir las carpetas de **Logs** y **Emu**. Hay una consola integrada que muestra el resultado.

**Audio:** música ambiental (synthwave integrado o enlace directo a `.mp3` / `.ogg` / `.wav`), volumen, sonidos de menú y su volumen.

**Apariencia:** 4 temas (*Sunset*, *Noche neón*, *Océano*, *Blanco / Miami*), ambiente de fondo (luciérnagas, lluvia o apagado), cielo de la cabecera (auto, amanecer, día, atardecer, noche) y secuencia de inicio al pulsar JUGAR (`ESC` para omitirla).

Idioma: botón **ES → EN** en la barra superior.

## Comando que genera el launcher

Con los valores por defecto, la línea queda así:

```text
"darner.exe" play "C:\Ruta\Al\Juego.exe" --series-s --fps 30 --set DARNER_RAM_TRIM=aggressive --set DARNER_TEXTURE_QUALITY=low --set DARNER_POOL_TRIM=1 --set DARNER_REFLEX=on --set DARNER_SKIP_TITLE_ASSERTS=1
```

Cada ajuste de la pestaña 03 añade o quita su parte correspondiente.

## Manifest y actualizaciones

El launcher consulta un *manifest* JSON cada 10 minutos con este formato:

```json
{
  "emulator": {
    "version": "2026.12.04",
    "url": "https://.../darner.exe",
    "sha256": "<hash>",
    "size": 21150720,
    "date": "2026-12-04",
    "notes": "..."
  },
  "news": [
    { "date": "2026-12-04", "title": "...", "body": "..." }
  ]
}
```

Si no hay conexión usa el manifest integrado. La descarga solo se acepta si el SHA-256 coincide.

## Jugadores en línea (opcional y anónimo)

Desactivado por defecto. Si lo activas en Ajustes, el launcher envía un **ID aleatorio anónimo** a un servidor de presencia (Cloudflare Worker) para mostrar cuántos jugadores hay en línea y jugando. Puedes cambiar la URL del servidor o dejarlo apagado.

## Solución de problemas

- **No arranca / pantalla en blanco:** instala o actualiza *WebView2 Runtime*.
- **SmartScreen bloquea el .exe:** *Más información → Ejecutar de todas formas*.
- **Aviso de ruta inválida:** comprueba que apunta a un `.exe` existente.
- **Falla la descarga:** el hash SHA-256 no coincide o no hay `url` en el manifest; revisa la consola de herramientas.
- **Varias GPU:** escribe el nombre de tu tarjeta (p. ej. `RTX 5070 Ti`) en *GPU / Adaptador*.
- **Incidencias del emulador:** revisa `%LOCALAPPDATA%\darner\logs\` (o el botón *Carpeta Logs*) y mantén copia de seguridad de tus partidas.

## Próximas actualizaciones

El launcher seguirá recibiendo **varias actualizaciones en los próximos días**, entre ellas:

- Más idiomas (actualmente ES y EN).
- Corrección de pequeños fallos que vayan surgiendo.

Cada versión nueva tendrá su propio hash SHA-256 en la sección [Verificar la integridad del archivo](#verificar-la-integridad-del-archivo). Si encuentras un fallo, abre un *issue* en el repositorio.

## Aviso legal

Darner está en desarrollo temprano y la compatibilidad varía según el título. Este proyecto no está afiliado ni respaldado por Microsoft, desarrolladores, editores ni NVIDIA. Úsalo solo con copias legales que poseas. Se proporciona «tal cual», sin garantías.

## Créditos

Hecho para jugar sin complicaciones · **RebeccaRxS99** · RS EDITION
