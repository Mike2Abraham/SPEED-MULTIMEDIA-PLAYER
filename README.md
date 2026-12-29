# Documentación de SPEED

<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_25.png" width="100%">
</p>

## 🧭 Índice

- 🌟 [SPEED Multimedia Player: integración y solución](#speed-multimedia-player-es-integración-es-tu-mejor-solución)
- 🎬 [¿Qué es esta app?](#qué-es-esta-app)
- 🧰 [¿Qué tiene SPEED adentro que lo hace especial?](#qué-tiene-speed-adentro-que-lo-hace-especial)
  - 🗂️ [GMA — Gestor de Multimedia Ampliada](#gma--gestor-de-multimedia-ampliada)
- 📖 [¿De dónde salió SPEED?](#de-dónde-salió-speed)
- 💻 [Plataforma y requisitos](#plataforma-y-requisitos)
  - 🪟 [Sistemas operativos compatibles](#sistemas-operativos-compatibles)
  - ⚙️ [Requisitos mínimos de hardware](#requisitos-minimos-de-hardware)
  - 💾 [Almacenamiento: HDD vs SSD](#almacenamiento-hdd-vs-ssd)
- 🧪 [Tecnología y beneficios](#tecnología-y-beneficios)
  - 🧱 [Stack principal](#stack-principal)
  - 📦 [Librerías de Node utilizadas](#librerías-de-node-utilizadas)
  - ✨ [Beneficios de esta tecnología](#beneficios-de-esta-tecnología)
  - 📜 [Modelo de licencia](#modelo-de-licencia)
- ⚖️ [Derechos de autor, licencia y privacidad](#derechos-de-autor-licencia-y-privacidad)
  - ©️ [Propiedad intelectual](#propiedad-intelectual)
  - 📝 [Términos de licencia](#términos-de-licencia-resumen-compacto)
  - 🔒 [Privacidad](#privacidad)
  - 📥 [Cómo se instala](#cómo-se-instala-para-el-usuario-final)
- 🎁 [Beneficios](#beneficios)
  - 🆓 [Gratuito, de verdad](#gratuito-de-verdad)
  - 👤 [Pensado para el usuario común](#pensado-para-el-usuario-común)
  - 🔗 [Todo conectado: una node suite para la multimedia](#todo-conectado-una-node-suite-para-la-multimedia)
  - 🚀 [En evolución constante](#en-evolución-constante)
  - ✅ [Resumen en una línea](#resumen-en-una-línea)
- 🚫 [¿Para quién NO es SPEED?](#para-quién-no-es-speed)
- 🤝 [Colaboración y comunidad](#colaboración-y-comunidad)
  - 🙋 [¿Cómo puedes ayudar?](#cómo-puedes-ayudar)
  - ✉️ [Contacto](#contacto)
- 🧩 [Límites actuales de SPEED](#límites-actuales-de-speed)
  - 📂 [Formatos verificados](#formatos-verificados)
  - ▶️ [Cómo funciona la reproducción de video](#cómo-funciona-la-reproducción-de-video)
  - 🎞️ [La excepción: TS y MKV](#la-excepción-ts-y-mkv)
  - ⚔️ [Comparativa con VLC y PotPlayer](#comparativa-con-vlc-y-potplayer)
- 🆕 [Novedades de la versión 3.2.0](#novedades-de-la-versión-320)
  - 🎵 [Gestor de Playlists](#1-nuevo-gestor-de-playlists-sistema-unificado-de-3-ventanas)
  - 🎨 [Editor de Temas / Skin](#2-nuevo-editor-de-temas--skin-marker-skin)
  - 🏷️ [Editor de Metadatos y Spedy Tag Meta](#3-mejoras-en-el-editor-de-metadatos-y-spedy-tag-meta)
  - 🔄 [Mejoras en el Convertidor](#4-mejoras-en-el-convertidor)
  - 🖱️ [Menú contextual dinámico](#5-menú-contextual-dinámico)
  - ⚡ [Rendimiento y sistema de argumentos](#6-rendimiento-y-sistema-de-argumentos)
  - 🔧 [Mejoras internas](#7-mejoras-internas)
  - 🔄 [Compatibilidad](#8-compatibilidad)
  - ⭐ [Destacado de la versión](#destacado-de-la-versión)
- 🧰 [Todo lo que hace SPEED Multimedia Player hoy (v3.2.0)](#todo-lo-que-hace-speed-multimedia-player-hoy-v320)
  - 🗂️ [GMA — Gestor de Multimedia Ampliada](#1-gma--gestor-de-multimedia-ampliada-el-corazón-de-speed)
  - 🎬 [Reproductor de Video y Modo Cine](#2-reproductor-de-video-motor-de-reproducción-y-modo-cine)
  - 🎧 [Reproductor de Audio y Biblioteca Musical](#3-reproductor-de-audio-y-biblioteca-musical)
  - 🔄 [Convertidor de Video y Audio](#4-convertidor-de-video-y-audio-con-aceleración-gpu)
  - 🌐 [Traductor Local de Subtítulos](#5-traductor-local-de-subtítulos-srt-vtt-ass)
  - ⬇️ [Descargador de Video y Audio](#6-descargador-de-video-y-audio-spedy-download-pro)
  - 🏷️ [Editor de Metadatos](#7-editor-de-metadatos-y-spedy-tag-meta)
  - 📃 [Gestor de Playlists](#8-gestor-de-playlists-nuevo-en-320)
  - 🎨 [Editor de Temas y Skin](#9-editor-de-temas-y-skin-marker-skin-nuevo-en-320)
  - 🗃️ [Biblioteca y Explorador de Archivos](#10-biblioteca-y-explorador-de-archivos)
  - 🍿 [Modo Cine](#11-modo-cine-smart-tv-local)
  - 🛠️ [Sistema Admin y CenterControl](#12-sistema-admin-y-centercontrol)
  - 📌 [Cajón SP](#13-cajón-sp-recientes-y-recomendaciones)
  - 🖥️ [Multi-Desk Windows](#14-multi-desk-windows)
  - 🌙 [Módulo LUNA](#15-módulo-luna-clasificador-local)
  - 📈 [Rendimiento y Estabilidad](#16-rendimiento-y-estabilidad)
  - 🔔 [Notificaciones, Alarma y Control](#17-notificaciones-alarma-y-control)
  - ✅ [Resumen final: ¿qué es SPEED hoy?](#resumen-final-qué-es-speed-hoy)
- 🧑‍💻 [Casos de uso reales: SPEED en acción](#casos-de-uso-reales-speed-en-acción)
  - 🎞️ [Videoteca: convertir y organizar videos](#1-videoteca-semi-comercial-convertir-y-organizar-cientos-de-videos-al-día)
  - 🌐 [Traducción masiva de subtítulos](#2-traducción-masiva-de-subtítulos-sin-internet-estudio-o-cuarto-de-traducción)
  - 🎤 [Noche de karaoke en casa](#3-noche-de-karaoke-en-casa)
  - 🎵 [Organizar una colección de música](#4-organizar-una-colección-de-música-de-10000-canciones-con-metadatos-rotos)
  - 🎧 [Convertir un video a MP3](#5-convertir-un-video-largo-a-mp3-en-un-clic)
  - 🩹 [Ver un video dañado o incompleto](#6-ver-un-video-dañado-o-incompleto-que-otros-reproductores-rechazan)
  - 🖥️ [Trabajar con varias pantallas y ventanas](#7-trabajar-con-4-pantallas-y-120-ventanas-a-la-vez-multi-desk-en-producción)
  - 🛠️ [Rescatar un equipo viejo para multimedia](#8-rescatar-un-equipo-viejo-para-multimedia-celeron-y-4-gb-de-ram)
  - 💽 [Gestionar discos, USBs y servidores](#9-gestionar-discos-duros-externos-usbs-y-servidores-locales-desde-un-solo-lugar)
  - 🎨 [Compartir playlists y temas](#10-crear-y-compartir-playlists-y-temas-personalizados-con-amigos)
  - 🍿 [Retomar una serie donde la dejaste](#11-ver-una-serie-y-recordar-siempre-en-qué-capítulo-te-quedaste)
- 📊 [Pruebas y rendimiento real](#pruebas-y-rendimiento-real-capturas-en-vivo)
  - 📉 [Uso de recursos en ejecución](#uso-de-recursos-en-ejecución-versión-315)
  - 🔎 [Pruebas de arranque y búsqueda](#pruebas-de-arranque-y-búsqueda)
  - 🪟 [Compatibilidad comprobada](#compatibilidad-comprobada)
- 🏁 [Cierre: lo que SPEED es y lo que no](#cierre-lo-que-speed-es-y-lo-que-no)

Hola y saludos. Acabas de encontrar a:

## **SPEED MULTIMEDIA PLAYER ES INTEGRACIÓN, ES TU MEJOR SOLUCIÓN**

---

## ¿Qué es esta app?

<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_8.jpg" width="100%">
</p>

Es una suite multimedia con un conjunto de herramientas para la ayuda y automatización doméstica y semi-comercial. Por ende, SPEED intenta mejorar tu día a día con el tratamiento de multimedia en tu ordenador. SPEED dejó de ser un simple reproductor para convertirse en tu mejor ayuda para el software de Windows en cuanto a multimedia. Y estaremos a partir de ahora haciéndotelo entender con pruebas.

---

## ¿Qué tiene SPEED adentro que lo hace especial?

Tiene:

- **Convertidor de video propio**
- **Descargador de video y audio**
- **Reproductor de video, audio e imágenes**
- **Traductor de subtítulos** (SRT, VTT y ASS; próximo SMI) de forma local, donde no solo traduces uno sino una librería de miles de subtítulos sin problemas, estilo cola, solo con pocos clics (de inglés a español)
- **Editor de metadatos para audio**
- **Organizador de videos** parecido a KODI (más bien te crea una biblioteca para tus músicas y videos)
- **Gestor de tus playlists de audios** (donde creas playlists y puedes luego compartirlas a más personas)
- **Gestor de tus playlists de videos** (donde creas miles de listas personalizadas, cada una con un propósito X)
- **Explorador de archivos incorporado**

Y lo más importante:

### GMA >> Gestor de Multimedia Ampliada
<p align="center">
  <img src="./Capturas de Pantalla/Screenshosdds.png" width="100%">
</p>
Es una ventana común y centralizada donde tienes el poder de conectar todo lo que hace SPEED: los subs de audios para karaoke, los subs de videos para tus pelis, tus músicas favoritas, interacción, tus videos, tus discos duros, USBs, servidores e internet. Todo desde una ventana creada con la idea de facilitar la entrada y salida de archivos a la app. En otras palabras: **una biblioteca hecha a medida para ti**.

---

## ¿De dónde salió SPEED?
<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_28fdfd.png" width="100%">
</p>


SPEED es un proyecto que empezó formalmente el **10 de enero de 2024**. Aunque no había app en la web, ya SPEED trabajaba como un reproductor-biblioteca para los dispositivos de audio con almacenamiento interno (donde SPEED gestionaba el audio de estos equipos).

SPEED fue creciendo poco a poco, desde la versión:

`v0.1 → v1.0.7 → v1.0.9 → v1.0.27 → v1.8 → v1.9 → v2.0 → v2.2 → v2.3 → v2.4 → v2.5 → v2.6 → v2.7 → v2.9 → v3.0 → v3.1.5`

**Y HOY TE PRESENTAMOS LA >>> v3.2.0**

<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_24.png" width="100%">
</p>

---

Quiero exhortar que este trabajo, aunque ha sido algo largo y con más de dos años de horas de trabajo gratuito, muchas personas me han ayudado a depurar la app y darle una mejor visión. Seguiré contando con su apoyo. Muchas gracias. (inclinación japonesa formal)

Perfecto, con esos datos me da para armarte el pedazo 2 completo. Te lo dejo listo para pegar, con tablas, y respetando tu tono. Los `<<<>>>` los quito del documento final.

---

```

```

## Plataforma y requisitos

[![Platform](<https://img.shields.io/badge/Platform-Windows-lightgrey?style=for-the-badge>)](#)

SPEED Multimedia Player está diseñado exclusivamente para **Windows**. No hay versiones para Linux, macOS ni Android, y no las habrá en el corto plazo. El enfoque es uno solo: hacer que funcione perfecto en Windows.

### Sistemas operativos compatibles
<p align="center" display="flex">
  <img src="./Capturas de Pantalla/Screenshot_29.png" width="30%">
  <img src="./Capturas de Pantalla/Screenshot_28.png" width="30%">
</p>

| Versión                   | Soporte         | Notas                                   |
| -------------------------- | --------------- | --------------------------------------- |
| Windows 10 64 bits         | ✅ Completo     | Probado desde la build 1608 en adelante |
| Windows 11 64 bits         | ✅ Completo     | Probado hasta la build 25H              |
| Windows 10/11 32 bits      | ⚠️ Parcial    | Solo en versionados grandes (x.0)       |
| Windows 8 / 7 / anteriores | ❌ No soportado | Sin planes                              |

**Sobre la versión de 32 bits:** SPEED compila una versión de 32 bits únicamente en los versionados grandes (cuando cambia el número mayor, por ejemplo de 3.0 a 4.0). Entre versiones pequeñas (3.1, 3.2, etc.) solo se distribuye la de 64 bits. Es decir: las versiones **1.0, 2.0, 3.0** tienen su variante de 32 bits; las intermedias, no. (ver más en la página web oficial https://speed2-1urw.onrender.com/)


**Nota sobre Windows 11 22H:** algunas cosas pueden fallar por permisos y por el antivirus Windows Defender. Está algo corregido, pero puede seguir fallando en esa build concreta. En el resto de versiones probadas la estabilidad es buena.

### Requisitos minimos de hardware
<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_30.png" width="100%">
  <img src="./Capturas de Pantalla/Screenshot_31.png" width="100%">
</p>

| Nivel                          | CPU                 | RAM            | GPU                    | Experiencia                                |
| ------------------------------ | ------------------- | -------------- | ---------------------- | ------------------------------------------ |
| **Mínimo funcional**    | Dual-core 2.4 GHz   | 2 GB           | Sin GPU dedicada       | Funciona, algo lento pero corre            |
| **Mínimo con GPU**      | Dual-core 2.4 GHz   | 2 GB           | GPU dedicada 2 GB VRAM | Funciona bastante bien                     |
| **Óptimo estable**      | Intel Celeron N4100 | 3.3 GB usables | 1.2 GB VRAM            | Rápido, estable, sin bloqueos ni relentos |
| **Probado en baja gama** | Celeron 1.6 GHz     | 2 GB / 4 GB    | Sin GPU                | Lento pero soportable                      |

**Resumen práctico:** con un dual-core de 2.4 GHz y 2 GB de RAM corre, aunque lento. Si añades una GPU dedicada de al menos 2 GB de VRAM, corre bastante bien. El punto óptimo estable y usable está en un Celeron N4100 con 3.3 GB de RAM usable y 1.2 GB de VRAM.

### Almacenamiento: HDD vs SSD

| Disco         | Tiempo de apertura | Rendimiento tras abrir |
| ------------- | ------------------ | ---------------------- |
| **HDD** | 20 a 25 segundos   | Rápido                |
| **SSD** | 3 a 5 segundos     | Rápido                |

**¿Por qué la diferencia?** Al abrir, SPEED siempre revisa la SQL y la encriptación de datos. Eso hace que en HDD la apertura sea tardía (20–25 segundos). En SSD se reduce a 3–5 segundos. Una vez abierto, el rendimiento es rápido en ambos casos.

```

```

## Tecnología y beneficios

SPEED no es un wrapper de nada ni un fork de otro reproductor. Está construido desde cero con un stack pensado para rendir en Windows y ser fácil de mantener.

### Stack principal

| Componente                    | Tecnología        | Uso                                        |
| ----------------------------- | ------------------ | ------------------------------------------ |
| **Lenguaje principal**  | JavaScript         | Núcleo de la app                          |
| **Interfaz**            | HTML + CSS         | UI y estilos                               |
| **Backend / sistema**   | Node.js + Electron | Comunicación con el OS vía child-process |
| **Scripts del sistema** | PowerShell + CMD   | Tareas de integración con Windows         |
| **Python**              | ~0.2% del código  | Tareas puntuales                           |

**Electron:** `^44.10.2`
**Compilado:** `electron-builder ^26.8.1`
**Ofuscación:** `javascript-obfuscator ^5.4.3`
**FFmpeg / FFprobe / FFplay:** compilados desde [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) — build `ffmpeg-2026-11-16-git-d35e13b9e0-essentials_build.7z`

### Librerías de Node utilizadas

SPEED usa este conjunto de librerías. Créditos legítimos a sus respectivos desarrolladores:

```json
"dependencies": {
    "@distube/ytdl-core": "^4.16.12",
    "@journeyapps/sqlcipher": "^5.3.1",
    "@xenova/transformers": "^2.17.2",
    "1.0.3": "^1.0.3",
    "7zip-bin": "^5.2.0",
    "cors": "^2.8.5",
    "everything-client": "^0.0.5",
    "express": "^5.2.1",
    "extract-zip": "^2.0.1",
    "filesize": "^10.1.0",
    "fluent-ffmpeg": "^2.1.3",
    "fs-extra": "^11.3.2",
    "id3-parser": "^3.0.0",
    "luna-clasificador": "^1.3.0",
    "moment": "^2.30.1",
    "music-metadata": "^7.14.0",
    "node-7z": "^3.0.0",
    "node-abi": "^4.40.0",
    "node-disk-info": "^1.3.0",
    "node-fetch": "^2.7.0",
    "node-id3": "^0.2.9",
    "node-unrar-js": "^2.0.2",
    "pdfkit": "^0.18.0",
    "probe-image-size": "^7.2.3",
    "sharp": "^0.34.5",
    "speed-file-manager": "^1.0.0",
    "sqlite3": "^6.0.1",
    "systeminformation": "^5.31.5",
    "undici": "^8.3.0",
    "uuid": "^8.3.2",
    "yt-dlp-exec": "^1.0.2"
}


```

**Nota:** `luna-clasificador` y `speed-file-manager` son librerías propias del desarrollador de SPEED, publicadas en npm para uso libre y open source. El resto son librerías de terceros; los créditos son de sus respectivos autores.

### Beneficios de esta tecnología

- **Electron + Node + child-process**: integración directa con Windows sin depender de frameworks pesados.
- **FFmpeg compilado**: control total sobre el motor de video y audio.
- **SQLCipher**: base de datos local encriptada.
- **Transformers local**: traducción de subtítulos sin depender de la nube.
- **Ofuscación**: el código distribuido no es legible directamente.

### Modelo de licencia

SPEED es **gratuito**, pero **no es open source**. La app es de código cerrado, aunque muchos motores internos propios del desarrollador están publicados en npm como uso libre. Es decir: la app es gratuita y cerrada, pero varios de sus componentes son open source.

```

---

```

## Derechos de autor, licencia y privacidad

### Propiedad intelectual

La app entera está hecha desde cero, sin copiar ni intentar copiar nada existente. Los logos, íconos, imágenes, sonidos y efectos fueron dibujados y creados a mano. Todo es propiedad intelectual del desarrollador: **Mike2Abraham** (Abraham de Jesús Piñiri Megret).

### Términos de licencia (resumen compacto)

**SPEED Multimedia Player — v3.2.0**
Copyright (c) 2026 Abraham de Jesús Piñiri Megret

| Punto                         | Detalle                                                                                                                                                                                   |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Licencia**            | Parcialmente código cerrado / parcialmente código abierto                                                                                                                               |
| **Precio**              | Completamente gratuito                                                                                                                                                                    |
| **Prohibido**           | Copiar, vender, clonar, desmantelar, hacer ingeniería inversa, distribuir sin autorización, apropiarse del software, extraer/editar/modificar cualquier elemento                        |
| **Derechos concedidos** | Licencia limitada, personal, no exclusiva, no transferible y revocable para usar el binario con fines personales y no comerciales                                                         |
| **Garantía**           | El software se entrega "TAL CUAL", sin garantías de ningún tipo                                                                                                                         |
| **Responsabilidad**     | El autor no se responsabiliza por el mal uso, daños futuros, ni daños a personas, empresas, industrias, instituciones, religiones o creencias. El usuario asume toda la responsabilidad |
| **Indemnización**      | El usuario indemniza al autor por cualquier reclamación derivada del uso indebido                                                                                                        |
| **Terminación**        | La licencia termina automáticamente si se incumple cualquier término; el usuario debe destruir todas las copias                                                                         |
| **Seguridad**           | El software ha sido analizado con VirusTotal y es seguro                                                                                                                                  |
| **Aceptación**         | Si estás de acuerdo con los términos, puedes usar el software                                                                                                                           |

### Privacidad

SPEED **no espía al usuario**, **no recopila información personal** y **no tiene servidor centralizado**. Todo funciona localmente en tu computadora. Puedes auditarla con apps que revisen el tráfico de red.

**Excepción:** los subtítulos descargados por el usuario se suben a un servidor público únicamente para mejorar:

- La detección de metadatos
- El algoritmo de reconocimiento de música
- Los tiempos de los subtítulos

Solo se suben el subtítulo y el nombre de la música misma. **Nada más.** No se sube nombre de usuario ni información personal.

### Cómo se instala (para el usuario final)

SPEED es una app meramente para el consumidor, hecha para ser intuitiva y fácil de usar:

1. Descarga el instalador.
2. Descomprímelo.
3. Pásale tu antivirus para que estés confiado.
4. Instala dando clic en **Siguiente → Siguiente → Siguiente**.
5. Listo. SPEED es usable en toda su expresión.

```


```

## Beneficios

SPEED no está hecho para programadores ni para expertos en multimedia. Está hecho para ti, que quieres que las cosas funcionen sin pelearte con el software.

### Gratuito, de verdad

SPEED es completamente gratis. No hay versión "premium", no hay funciones bloqueadas tras un pago, no hay suscripción, no hay anuncios. Descargas, instalas y usas todo lo que la app trae. Punto.

### Pensado para el usuario común

La curva de aprendizaje está invertida a propósito:

| Perfil de usuario                      | Curva de aprendizaje                                                                                |
| -------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Alguien que no sabe mucho de PC        | Amplia pero guiada: casi todo son asistentes (wizards) y guías paso a paso, sin palabras técnicas |
| Alguien que sabe usar Word y poco más | Curva chica: la app se entiende sola                                                                |
| Alguien con experiencia técnica       | Curva casi nula: encuentra las herramientas directo                                                 |

La idea es simple: **si sabes usar Word, sabes usar SPEED**. No necesitas saber qué es un códec, un contenedor o un bitrate. Tú eliges qué quieres hacer y la app te lleva de la mano.

### Todo conectado: una node suite para la multimedia

SPEED no es un montón de herramientas sueltas. Es una **node suite**: todas las herramientas se conectan y se entrelazan entre sí. El GMA (Gestor de Multimedia Ampliada) es la ventana central donde confluye todo: tus videos, tus músicas, tus playlists, tus subtítulos, tus discos duros, tus USBs, tus servidores e internet.

Eso significa que:

- Lo que conviertes con el convertidor queda disponible en tu biblioteca.
- Lo que descargas con el descargador entra directo a tu colección.
- Lo que traduces con el traductor de subtítulos se asocia automáticamente a tu video.
- Lo que editas con el editor de metadatos se refleja en tu biblioteca de audio.
- Lo que organizas con el organizador tipo KODI se conecta con tus playlists.

**No saltas entre apps. Todo pasa en SPEED.**

### En evolución constante

SPEED no está terminado ni pretende estarlo. Se sigue mejorando con el paso del tiempo: nuevas versiones, nuevas herramientas, nuevos motores. Y lo que tú quieras agregar, proponer o corregir es bienvenido (más sobre esto en la sección de colaboración).

La app creció de un reproductor-biblioteca para dispositivos de audio a una suite multimedia completa en Windows. Y sigue creciendo.

### Resumen en una línea

**Gratis, fácil de usar, todo conectado, y en mejora continua.** Eso es SPEED.

```

--- 
```

## ¿Para quién NO es SPEED?

Para que no haya malentendidos:

| No es para ti si...                                                 | Porque...                                                                                                                   |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Buscas edición profesional de video (Premiere, DaVinci, Final Cut) | SPEED no es un editor de video profesional; es una suite de gestión, reproducción, conversión y organización multimedia |
| Necesitas renderizado en 4K/8K con efectos avanzados                | SPEED prioriza rendimiento y accesibilidad sobre edición avanzada                                                          |
| Quieres una app para Linux, macOS, Android o iOS                    | SPEED es solo para Windows 10/11                                                                                            |
| Buscas una app open source para forkear y redistribuir              | SPEED es gratuita pero de código cerrado (con componentes open source en npm)                                              |
| Esperas soporte empresarial 24/7                                    | SPEED es un proyecto personal gratuito, no una empresa                                                                      |

Si nada de eso te aplica, **SPEED es para ti**.

---

## Colaboración y comunidad

SPEED es un proyecto personal, gratuito y hecho con más de dos años de trabajo. Pero no está cerrado a la ayuda: al contrario, creció gracias a personas que depuraron la app, probaron versiones y aportaron ideas.

### ¿Cómo puedes ayudar?

| Forma de ayudar                     | Qué incluye                                                                                        |
| ----------------------------------- | --------------------------------------------------------------------------------------------------- |
| **Reportar bugs**             | Cuéntame qué falla, en qué versión de Windows, con qué hardware y qué estabas haciendo        |
| **Probar versiones**          | Instala las nuevas versiones y dime qué tal van en tu equipo                                       |
| **Proponer ideas**            | ¿Falta una herramienta? ¿Se puede mejorar algo? Escríbeme                                        |
| **Sugerir mejoras de UI/UX**  | Si algo no se entiende o se siente incómodo, dímelo                                               |
| **Compartir la app**          | Si te sirve, pásasela a alguien que le pueda servir                                                |
| **Traducir o revisar textos** | Si ves erratas o cosas mejorables en la documentación o la interfaz                                |
| **Auditar la app**            | SPEED no espía ni recopila datos; puedes auditarla con apps de tráfico de red y contarme qué ves |

### Contacto

¿Quieres colaborar, reportar algo o simplemente decir que SPEED te sirvió?

📧 **apinirimegret@gmail.com**

Escríbeme sin miedo. Toda ayuda, idea o crítica constructiva es bienvenida. SPEED sigue creciendo gracias a gente como tú.

## Límites actuales de SPEED

SPEED reproduce más formatos de los que tiene verificados internamente. FFmpeg soporta casi todo, pero la app solo tiene **probados y testeados** los siguientes formatos. Si un formato no está en esta lista, puede fallar directamente, aunque FFmpeg pueda decodificarlo.

### Formatos verificados

| Tipo             | Formatos probados                                                                                                             |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Audio**  | mp3, wav, ogg, flac, aac, m4a, wma, opus, aiff, alac, ac3, eac3, mka, amr, ape, tak, wv, aax, mid, midi, au, gsm              |
| **Video**  | mp4, mkv, ts, avi, mov, webm, wmv, vob, flv, f4v, m4v, mpg, mpeg, 3gp, 3g2, mts, m2ts, mxf, ogv, rm, rmvb, divx, asf, dv, yuv |
| **Imagen** | png, bmp, webp, jpg, jpeg, heic, heif, raw, avif, tif, tiff, jfif, pjpeg, pjp, ico, cur, svg, dng, cr2, cr3, nef, arw, orf    |

### Cómo funciona la reproducción de video

HTML5 solo soporta de forma nativa **MP4, WebM y códecs como H.264**. Pero SPEED usa **FFmpeg para transcodificar en tiempo real** y pinta el resultado en el HTML. Por eso puede reproducir formatos que HTML5 no soporta.

**Consecuencia:** en formatos ajenos a HTML5, el rendimiento es menor porque depende de FFmpeg transcodificando con un servidor interno. El seek funciona (con las flechas del teclado, no con el cursor), pero no es tan nativo como en los formatos que HTML5 sí soporta.

### La excepción: TS y MKV

Con **TS y MKV**, sin importar el códec ni que sea 4K, el seek es instantáneo y el rendimiento es el normal según el hardware. Ahí SPEED está **en igualdad de condiciones con PotPlayer**.

Además, SPEED puede reproducir **videos incompletos o dañados** en la mayoría de formatos (con MP4 y WebM no puede, pero con los demás sí).

### Comparativa con VLC y PotPlayer
<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_6.png" width="100%">
</p>

| Aspecto                               | SPEED                           | VLC                      | PotPlayer                         |
| ------------------------------------- | ------------------------------- | ------------------------ | --------------------------------- |
| **Años de desarrollo**         | ~3 años                        | ~25 años                | ~20 años                         |
| **Formatos verificados**        | 64+ (lista cerrada)             | Cientos (vía FFmpeg)    | Cientos (vía FFmpeg + OpenCodec) |
| **Seek en formatos no-HTML5**   | Funcional pero reducido         | Nativo                   | Nativo                            |
| **Seek en TS/MKV**              | Instantáneo, igual a PotPlayer | Nativo                   | Nativo                            |
| **Videos dañados/incompletos** | Sí (excepto MP4/WebM)          | Parcial                  | Parcial                           |
| **Relación con HTML5**         | Transcodifica con FFmpeg        | No aplica (motor propio) | No aplica (motor propio)          |

**Conclusión honesta:** en TS y MKV, SPEED está a la par de PotPlayer. En el resto de formatos, **PotPlayer sigue siendo mejor** porque tiene dos décadas de optimización en seek y rendimiento nativo. SPEED tiene 3 años. No es una comparación justa todavía.

---

## Novedades de la versión 3.2.0

La versión 3.2.0 trae dos herramientas nuevas muy pedidas, mejoras profundas en el editor de metadatos y el convertidor, optimización en el arranque y un sistema de argumentos renovado. Sin cambios que rompan compatibilidad: todo lo que funcionaba en la 3.1.5 sigue funcionando igual o mejor.

### 1. Nuevo Gestor de Playlists (sistema unificado de 3 ventanas)
<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_12.png" width="100%">
</p>

Se crearon tres ventanas que ahora funcionan como un solo sistema integrado para gestionar tus listas:

| Ventana                       | Función                                                                                                                                                                                                                            |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Crear**               | Crear playlists desde cero, editar nombres, ítems y metadatos antes de guardar. Como todo está integrado, puedes renombrar, editar metadatos, gestionar subtítulos/traducción, mover, eliminar o copiar sin salir de la ventana |
| **Agregar**             | Añadir nuevas músicas o quitar viejas de una playlist existente, con las mismas herramientas integradas (editar, renombrar, subtítulos, propiedades, mover, eliminar, copiar) antes de confirmar                                 |
| **Gestor de Playlists** | La ventana profesional: importar, exportar, compartir, eliminar, renombrar, modificar y crear tus playlists con tus músicas favoritas                                                                                              |

- **Nueva extensión propia: `.spdlist`**.
<p align="center">
  <img src="./Capturas de Pantalla/sp-spdlistNN.png" width="30%">
</p>

 Al exportar tus playlists se guardan en este formato para compartirlas. Otra persona puede ver tu playlist o armar una galería de listas. (Aunque no es obligatorio: SPEED guarda tus playlists internamente de forma automática).

### 2. Nuevo Editor de Temas / Skin (Marker Skin)
<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_26.png" width="100%">
</p>

Antes SPEED tenía 13 temas fijos. Ahora tiene **13 temas + un editor visual completo** para configurar tus propios colores y fondos de forma intuitiva.

<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_23.png" width="40%">
  <img src="./Capturas de Pantalla/Screenshot_7.png" width="40%">
</p>

- Configuración de colores primarios, secundarios, acentos, fondos, bordes y textos en vivo (los cambios se ven mientras editas).
- Elección del fondo de la app.
- **Nueva extensión propia: `.spthm`**.
<p align="center">
  <img src="./Capturas de Pantalla/theme.png" width="30%">
</p>
 Puedes exportar e importar tus temas para compartirlos con amigos y aplicarlos con un par de clics. (SPEED también los guarda internamente).

### 3. Mejoras en el Editor de Metadatos y Spedy Tag Meta
<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_14.png" width="100%">
</p>
El editor de metadatos ahora es una herramienta central real, no solo un formulario:

- **Integración real con tu música**: puedes editar metadatos, reproducir las pistas, crear listas nuevas o editar listas existentes sin salir del editor.
- **Explorador de música incorporado** para facilitar la búsqueda y selección de archivos.
- **Automatización de presets**: aplica los mismos ajustes de metadatos a todas tus músicas en solo 2 clics.
- **Conectores adicionales**: cambiar subtítulos, descargarlos o traducirlos directamente desde el editor.
- **Renombrado de archivo**: ahora puedes cambiar el nombre del archivo físico desde el editor (antes no se podía).
- **Spedy Tag Meta mejorado**: pequeño asistente que, con internet, te proporciona portada (cover), título, álbum, descripción, pista, fecha y artista para rellenar los campos faltantes solo con escribir el nombre de la música.
<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_15.png" width="90%">
  <img src="./Capturas de Pantalla/Screenshot_16.png" width="90%">
  <img src="./Capturas de Pantalla/Screenshot_17.png" width="90%">
  <img src="./Capturas de Pantalla/Screenshot_18.png" width="90%">
</p>

### 4. Mejoras en el Convertidor

<p align="center">
  <img src="./Capturas de Pantalla/Screenshotsds.png" width="90%">
</p>


- **Cola de conversión persistente ante cortes**: antes, si estabas convirtiendo una lista de videos en vivo y agregabas nuevos videos a mitad de la conversión, un corte de corriente perdía lo último añadido. Ahora **se recuerda y se reanuda**.
- Actualización de la librería `fluent-ffmpeg`.

### 5. Menú contextual dinámico

El menú contextual principal (presente en toda la app) antes era idéntico en todas partes. Ahora **cambia según el contexto**:

- En audio muestra herramientas de música.
- En video muestra herramientas de video.
- En el convertidor muestra opciones de conversión.
- Y así según dónde estés.

### 6. Rendimiento y sistema de argumentos

- **Arranque más rápido**: se trabajó en el core de arranque y se actualizó `fluent-ffmpeg`, logrando **5 segundos menos** en el tiempo de apertura de la app respecto a la 3.1.5.
- **Manejo inteligente de instancias desde el explorador de Windows**:
  - Si estás escuchando música y abres un audio desde el explorador, ya no se abre otra ventana pesada ni se solapan dos audios: se cierra el audio actual y se reproduce el nuevo.
  - Misma lógica para video e imagen.
  - **Excepción inteligente**: si estás escuchando música y abres un video, la música se respeta (no se cierra) y se abre la ventana de video. Lo mismo entre imágenes y viceversa.
  - Ahora puedes abrir archivos `.spdlist` y `.spthm` directamente desde el explorador de archivos sin problemas.

### 7. Mejoras internas
<p align="center">
  <img src="./Capturas de Pantalla/banner.png" width="80%">
</p>

- **`luna-clasificador`** (librería propia en npm usada para organizar y clasificar videos) fue mejorada y optimizada para uso comercial.
- **Rendimiento general**: se mantiene casi igual que en la 3.1.5, solo que la app abre 5 segundos más rápido.

### 8. Compatibilidad

- **Sin cambios que rompan nada**: no hay *breaking changes*. Todo lo que funcionaba en 3.1.5 sigue funcionando en 3.2.0.

---

### Destacado de la versión

⭐ **Gestor de Playlists unificado** (crear, agregar y administrar con `.spdlist`)
⭐ **Editor de Metadatos integrado** con reproducción, presets en 2 clics, renombrado físico y Spedy Tag Meta
⭐ **Editor de Temas visual** con `.spthm` para compartir skins

## Todo lo que hace SPEED Multimedia Player hoy (v3.2.0)

SPEED dejó de ser un reproductor hace mucho tiempo. Hoy es un ecosistema multimedia centralizado donde cada herramienta se conecta con las demás. Aquí está todo lo que la app hace ahora mismo, módulo por módulo.

---

### 1. GMA — Gestor de Multimedia Ampliada (El corazón de SPEED)

El GMA es la ventana central y unificada donde confluye todo el poder de SPEED. Está diseñada para facilitar la entrada y salida de archivos entre tus discos duros, memorias USB, servidores e internet.

**Qué puedes hacer desde el GMA:**

- Conectar tus discos duros, USBs, servidores locales e internet en un solo lugar.
- Gestionar tus bibliotecas de música, videos, imágenes, subtítulos y playlists.
- Acceder a los subtítulos de audio (para karaoke) y de video (para tus películas).
- Interactuar con tus archivos y metadatos sin saltar entre ventanas.
- Arrastrar carpetas o unidades completas para sumarlas al vuelo.
- Visualizar el nombre y etiqueta de cada disco duro en los exploradores (mejora aplicada desde la 3.1.5, con tiempo de espera reducido de ~20s a ~3s).

En resumen: **una biblioteca hecha a medida para ti**, donde todo lo que hace SPEED se integra en una sola interfaz.

---

### 2. Reproductor de Video (Motor de reproducción y Modo Cine)

El reproductor de video de SPEED es capaz de manejar formatos que HTML5 no soporta nativamente gracias a su integración con FFmpeg y transcodificación en tiempo real.

**Capacidades de reproducción:**

<p align="center">
  <img src="./Capturas de Pantalla/Screenshothfh.png" width="80%">
</p>

- **Formatos verificados:** mp4, mkv, ts, avi, mov, webm, wmv, vob, flv, f4v, m4v, mpg, mpeg, 3gp, 3g2, mts, m2ts, mxf, ogv, rm, rmvb, divx, asf, dv, yuv (más de 64 formatos en total, aunque la lista cerrada de verificados es la que garantiza estabilidad).
- **Soporte real de AVI, MPG, MKV, TS, WMV y M4A con seek perfecto** (desde la 3.1.0).
- **TS y MKV**: sin importar el códec ni que sean 4K, el seek es instantáneo y el rendimiento es igual a PotPlayer.
- **Videos dañados o incompletos**: SPEED puede reproducirlos en la mayoría de formatos (excepto MP4 y WebM).
- **Dual Audio y subtítulos integrados**: soporte para pistas de audio múltiples y subtítulos (SRT, VTT, ASS).
- **Hover informativo**: al pasar el cursor sobre un ítem de la lista se muestra miniatura, SRT, idioma de audio e idioma de subtítulos.
- **Botones de retroceso/avance de 10 segundos** y optimización de RAM/GPU.
- **Reproducción de videos de 8GB–30GB** (probado hasta 40GB; más de 40GB es experimental).
- **Modo Cine**: nueva pestaña principal con experiencia tipo Smart TV, soporte de controles remotos, catálogo local con películas, series, shows, programas de TV, novelas (turcas, mexicanas, doramas), navegación por año, director, actores, género, posters, sinopsis, rankings y estadísticas de visualización.
- **Clasificación en vivo con LUNA**: detecta series, pelis, shows, grabaciones, videoclips, anime, AMV, etc., extrayendo duración, capítulo, temporada y metadatos sin depender del nombre del archivo.
- **Captura de pantalla, libro de anotaciones por frames y redimensionamiento**.
- **Lista con categorías dinámicas**: Descargas y Conversiones por defecto, cola instantánea, tabs dinámicos.

---

### 3. Reproductor de Audio y Biblioteca Musical

<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_5.png" width="80%">
</p>

SPEED gestiona tu música de forma centralizada, con herramientas de nivel profesional.

**Reproducción y organización:**

- **Lectura de todos los formatos de audio**: mp3, wav, ogg, flac, aac, m4a, wma, opus, aiff, alac, ac3, eac3, mka, amr, ape, tak, wv, aax, mid, midi, au, gsm.
- **Ecualizador personalizable** con múltiples presets y corrección de bugs (ya no se bloquea al activar/desactivar 8 veces).
- **Visualizador inteligente**: 5 estilos de ondas, cambia de color según el horario y según el cover que está sonando; incluye modo apto para daltónicos y cover tipo vinilo (rota en play, para en pause).
- **Modo Catálogo**: sugerencias según tus gustos basadas en lo que ya tienes en el PC, con métricas de uso, likes y veces repetidas.
- **AutoPlay / Dados Custom**: lista automática de músicas según tus gustos al abrir SMA (configurable de 2 a 100.000 ítems, sin repetir, activable en cualquier contexto de audio).
- **Listas de 10.000 músicas cargan en 20 segundos** con reproducción instantánea.
- **Favoritos integrados** en todo el reproductor.
- **Modo Historia reparado**: salida limpia sin residuos ni fugas de RAM.
- **Karaoke completo**: ventana a pantalla completa, sincronización precisa, personalización de letras y colores.
- **Soporte de streaming y podcasts** (reparado desde la 3.1.0).
- **Soporte de Micrófono** (desde versiones tempranas).
- **Filtro avanzado**: números, emojis, metadatos, fechas, rutas.
- **Organización por carpetas con playlists** y soporte FLAC/MIDI.
- **Menú contextual en botonera**: última/primera canción, buscar en lista, repetir, abrir carpeta, seek exacto.
- **Portapapeles inteligente (Clip)**: capturas de pantalla, guardar textos e imágenes, autocompletado para trabajar con IA, traducciones, edición de subtítulos y metadatos.

---

### 4. Convertidor de Video y Audio con Aceleración GPU

<p align="center">
  <img src="./Capturas de Pantalla/Screenshotdassss.png" width="80%">
</p>

El convertidor es uno de los motores más potentes de SPEED y ha sido reescrito y optimizado en varias versiones.

**Capacidades del convertidor:**

- **Aceleración por GPU**: usa tu tarjeta gráfica (Intel, NVIDIA) para máxima velocidad.
- **Conversión de video a audio (MP3) con un solo clic** desde el reproductor.
- **Modos de conversión**: Simple (resultados rápidos), Avanzado (control total), Experto, Equipo y Audio.
- **Conversión de audio y video** con soporte de subtítulos (internos, locales, hardcoded) y Dual Audio con detección de idioma.
- **Opción Copy sin recodificar** (copia directa de flujos).
- **Organización automática en carpetas** por series, películas, variados o música, mediante el módulo LUNA.
- **Sistema de duplicados** para no reconvertir archivos ya procesados.
- **Cola de conversión reordenable y persistente**: si se va la corriente o hay un apagón, la conversión se reanuda donde quedó (compatible con Multi-Desk).
- **Sistema de guardado con JSON y doble salva** contra corrupción por apagón.
- **Módulo de reintentos fallidos**: detecta la causa, aplica medidas y repara automáticamente (desactivable).
- **Ventanas dedicadas para gestión de salvas y automatizaciones**.
- **Presets guardables** y automatización de tareas.
- **Videos de 8GB a 40GB** (más de 40GB experimental).
- **FFmpeg actualizado** a compilación 2026.

---

### 5. Traductor Local de Subtítulos (SRT, VTT, ASS)

<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_4.png" width="80%">
</p>

Una de las joyas de SPEED: traducción local sin depender de internet, sin límites y 100% privada.

**Características:**

- **Traducción de inglés a español** (próximamente más idiomas) usando IA local integrada (`@xenova/transformers`).
- **Formatos soportados**: SRT, VTT y ASS (próximo SMI).
- **Traducción por cola**: puedes traducir una librería entera de miles de subtítulos con pocos clics.
- **Editor de subtítulos en modo karaoke**: edición línea por línea, ideal para traducir.
- **Ventana dedicada de subtítulos para audio**: edición avanzada, gestión local, búsqueda en internet en 2 clics, guardado en PC, traducción automática y soporte para emojis.
- **Ventana de personalización de subtítulos** con salida 100% garantizada en conversión y colores corregidos.
- **Vista previa SRT editable** y botones para copiar, descargar y traducir directamente.

---

### 6. Descargador de Video y Audio (Spedy Download Pro)

<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_52.png" width="80%">
</p>

- **Descarga videos de redes sociales** pegando el link, eligiendo calidad y formato.
- **Colas de descarga** e historial automático.
- **Selección de bitrate y contenedor** (audio y video).
- **Subtítulos incluidos** en la descarga.
- **Ventana de descargas reparada**: si un cover no existe, la descarga no falla (loader + audio sin cover al finalizar).
- **Nota legal importante**: el sistema de descargas está desactivado en países con leyes estrictas de copyright y solo está activo en países sin esas leyes.

---

### 7. Editor de Metadatos y Spedy Tag Meta

El editor de metadatos es ahora una herramienta central integrada con la reproducción y las listas.

**Funciones:**

- **Edición mínima o completa** de metadatos (título, artista, álbum, género, año, pista, comentario, cover).
- **Automatización para cientos de audios en pocos clics** (aplicar presets).
- **Edición directa desde el reproductor** sin ventanas raras.
- **Reproducción integrada**: puedes escuchar la música mientras editas.
- **Explorador de música incorporado** para facilitar búsqueda y selección.
- **Renombrado de archivos** (ahora puedes cambiar el nombre físico del archivo desde el editor, algo que antes no se podía).
- **Conectores adicionales**: cambiar subtítulos, descargarlos o traducirlos sin salir del editor.
- **Spedy Tag Meta**: asistente con internet que, al escribir el nombre de la música, autocompleta cover, título, álbum, descripción, pista, fecha y artista.
- **Bolita flotante conectada a internet** para autocompletar metadatos desde cualquier parte.
- **Arrastre de carpetas o unidades completas**.

---

### 8. Gestor de Playlists (Nuevo en 3.2.0)

Un sistema unificado de tres ventanas que funciona como una sola herramienta:

- **Crear**: crea playlists desde cero, edita nombres, ítems y metadatos antes de guardar.
- **Agregar**: añade o quita músicas de una playlist existente con todas las herramientas integradas.
- **Gestor de Playlists**: ventana profesional para importar, exportar, compartir, eliminar, renombrar, modificar y crear playlists.
- **Extensión propia `.spdlist`**: exporta y comparte tus listas; otra persona puede verlas o armar una galería.
- **Guardado automático interno**: no necesitas exportar para conservar tus listas.

---

### 9. Editor de Temas y Skin (Marker Skin, Nuevo en 3.2.0)

- **13 temas base**: Púrpura original, Pastel, Bosque, Red-Noche, Noche Azulada, Cielo Azul, XP Claro, Claro, Oscuro, Amber, Matrix, Rojo Fuego y Multicolor.
- **Editor visual completo**: configura colores primarios, secundarios, acentos, fondos, bordes y textos en vivo.
- **Elección del fondo de la app**.
- **Extensión propia `.spthm`**: exporta e importa temas para compartirlos con amigos y aplicarlos con un par de clics.
- **Temas universales** en todas las ventanas (se eliminaron los colores legacy).

---

### 10. Biblioteca y Explorador de Archivos

- **Escanea todo tu PC** y organiza tu música, videos e imágenes en local por tipo.
- **Scroll infinito** para navegar grandes colecciones.
- **Explorador de archivos incorporado**: navega por Mis Documentos, busca en todo el PC, y accede a discos duros, USBs y servidores.
- **Renombra, elimina y crea carpetas** desde la propia app.
- **Galería integrada**: escanea fotos por ruta, fecha y GPS; incluye editor rápido (recortar, efectos), modo Collage (reorganizar, gaps, cantidad, dimensión, resolución) y miniaturas para listas largas.
- **Metadatos de imágenes** y rutas con emojis o rutas largas reparadas.
- **Historial de vistas por imagen** y puente directo entre Galería y Visualizador.

---

### 11. Modo Cine (Smart TV local)

<p align="center">
  <img src="./Capturas de Pantalla/Sin títudasdlo.png" width="80%">
</p> 

- **Catálogo local** de películas, series, shows, programas de TV y novelas (turcas, mexicanas, doramas).
- **Navegación por año, director, actores, género, posters, sinopsis y rankings**.
- **Estadísticas de visualización** y control de dónde te quedaste.
- **Estadísticas globales** de música, imágenes, películas y series.
- **Organización completa con un clic vía LUNA**.

---

### 12. Sistema Admin y CenterControl

- **Conexión de múltiples APIs y keys para IMDb**.
- **Varias cuentas** (niños, trabajo, personal) con soporte de contraseñas.
- **Recomendaciones según gustos** y relleno automático de metadata del Modo Cine.
- **CenterControl**: franja roja superior para administrar ADMIN, ajustes, alarmas, apagados programados y reinicios; acceso directo a Convertidor, Editor de metadata, SMA, Traductor local y Descargador de videos; agregar videos, imágenes o música al vuelo.

---

### 13. Cajón SP (Recientes y Recomendaciones)

<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_6.png" width="80%">
</p>

- **Dock extendible** con últimos vistos y memoria de dónde te quedaste.
- **Más repetidos, menos repetidos, recomendados, destacados y nunca vistos**.
- **Sección de tips + multimedia**.
- **Aplica a audio, video e imagen**, con filtrado avanzado y opciones de gestión.

---

### 14. Multi-Desk Windows

- **Ventanas e instancias ilimitadas** con configuración independiente por ventana.
- **Soporte multimonitor**.
- **Probado hasta 120 ventanas** sin pérdida de rendimiento.
- **Soporte de pantallas secundarias** y control remoto vía red desde la ventana de notificaciones (Sistema Centralizado de Control SPEED).
- **Dock/widget flotante** para controlar audio y video sin abrir la app.

---

### 15. Módulo LUNA (Clasificador Local)

- **Clasificador local sin internet y sin IA**.
- **Detecta**: series, películas, shows, programas de TV, grabaciones, videoclips, AMV, anime, batallas del frikismo, grabaciones de teléfono.
- **Extrae**: duración, capítulo, temporada y metadatos.
- **Implementado en**: convertidor (sustituye la organización automática), reproductor de video (cap/temporada/tipo sin leer nombre + director/actores) y Modo Cine.
- **Organización de conversión completa con un clic**, opcional y desactivable.
- **Optimizado para uso comercial** (librería `luna-clasificador` en npm).

---

### 16. Rendimiento y Estabilidad

- **~450 MB de RAM** en modo estándar; **~320 MB en modo ligero**.
- **3% de CPU en reposo**, 470 MB RAM y 10% GPU en ventana principal.
- **Arranque optimizado**: 5 segundos menos que en la 3.1.5.
- **Probado en equipos de bajos recursos**: Intel Celeron 1.4 GHz con 4 GB RAM y Celeron N4100 con 3.3 GB RAM.
- **Sin blur ni transparencias**, animaciones limitadas a 25 fps para ahorrar recursos.
- **Repair_lanzador.exe**: repara DLLs, EXEs y base de datos automáticamente (antivirus como Norton y McAfee ya no rompen la app).
- **Limpieza automática de temporales** a los 20 segundos.
- **Actualización automática, backup completo y gestión de backups**.
- **Sistema de argumentos mejorado**: si abres un audio mientras escuchas música, se cierra el actual y se reproduce el nuevo; si abres un video, la música se respeta y se abre una ventana para el video. También puedes abrir archivos `.spdlist` y `.spthm` directamente desde el explorador de Windows.

---

### 17. Notificaciones, Alarma y Control

- **Barra de notificación nativa** para ver el audio actual y su metadata, con sistema de favoritos integrado.
- **Alarmas y avisos de notificaciones**.
- **Modo Isla Dinámica** mejorado, con lectura de cover de MP3.
- **Tips de notificaciones con animaciones reactivas**.

---

### Resumen final: ¿qué es SPEED hoy?

SPEED es una **suite multimedia integral para Windows** que combina:

- Un **reproductor de video y audio** capaz de manejar más de 64 formatos verificados, con Modo Cine y karaoke.
- Un **convertidor con aceleración GPU** y cola persistente.
- Un **traductor local de subtítulos** sin internet.
- Un **descargador de video y audio** con colas e historial.
- Un **editor de metadatos** integrado con reproducción y automatización.
- Un **gestor de playlists** unificado con extensión propia `.spdlist`.
- Un **editor de temas visual** con extensión propia `.spthm`.
- Una **biblioteca y explorador** que escanea todo tu PC.
- Un **clasificador local (LUNA)** que organiza tu contenido automáticamente.
- Un **sistema Multi-Desk** con ventanas ilimitadas.
- Un **sistema de cuentas, backups, actualizaciones y control centralizado (CenterControl)**.

Y todo eso **gratis**, **sin anuncios**, **sin espionaje**, y con un rendimiento cuidado para funcionar incluso en equipos modestos.

## Casos de uso reales: SPEED en acción

SPEED no está hecho para quedarse en una vitrina. Aquí hay ejemplos concretos de cómo se usa en el día a día, desde videotecas semi-comerciales hasta el escritorio de una habitación.

---

### 1. Videoteca semi-comercial: convertir y organizar cientos de videos al día

**El escenario:** Un negocio local o una videoteca casera recibe más de **600 videos diarios** en formatos variados (MKV, MP4, etc.) que necesitan quedar listos para reproducción en reproductores de salón que exigen AVI o formatos más compatibles.

**Cómo lo resuelve SPEED:**

1. El dueño abre **tres ventanas del mismo convertidor** en paralelo para repartir la carga (gracias a Multi-Desk y la cola de conversión).
2. Arrastra los lotes de videos MKV/MP4 y los convierte a AVI con aceleración por CPU.
3. Mientras convierte, puede seguir sumando archivos a la cola sin miedo: si se va la corriente, **la cola se reanuda donde quedó**.
4. Al terminar la conversión, **LUNA** entra en acción: detecta automáticamente si es serie, película, show o videoclip, extrae temporada, capítulo y metadatos, y **reorganiza todo en sus carpetas finales**.
5. Resultado: en lugar de un reguero de archivos que hay que ordenar a mano durante horas, todo queda clasificado y listo para usar.

**Por qué destaca:** no es solo un convertidor rápido; es un flujo completo que va de la conversión a la organización automática sin intervención humana.

---

### 2. Traducción masiva de subtítulos sin internet (estudio o cuarto de traducción)

**El escenario:** Tienes una serie o una colección de películas con subtítulos en inglés (SRT, VTT, ASS) y quieres verlas en español, pero no quieres depender de servicios en la nube ni pagar suscripciones por cada archivo.

**Cómo lo resuelve SPEED:**

1. Cargas toda la carpeta de subtítulos en el **Traductor Local**.
2. Seleccionas inglés → español.
3. Lanzas la cola de traducción: miles de subtítulos se traducen **localmente**, sin conexión, sin límites y sin enviar nada a servidores externos.
4. Si quieres ajustar tiempos o líneas antes de traducir, abres el **editor de subtítulos en modo karaoke** línea por línea.

**Por qué destaca:** privacidad total (todo ocurre en tu PC) y capacidad de procesar bibliotecas enteras con pocos clics.

---

### 3. Noche de karaoke en casa

**El escenario:** Quieres organizar una noche de karaoke con amigos usando tus propias pistas y letras, sin depender de YouTube ni de apps cerradas.

**Cómo lo resuelve SPEED:**

1. Desde el **GMA**, conectas tu carpeta de música y tus archivos de letras/subtítulos.
2. Entras al **Modo Karaoke** a pantalla completa.
3. SPEED sincroniza las letras con la música, permite personalizar colores, tipografías y el visualizador de fondo (que cambia según el cover y la hora).
4. Puedes usar el **Dual Audio** y los subtítulos integrados si las pistas vienen de un video.

**Por qué destaca:** el karaoke no es un añadido a medias; tiene ventana dedicada, sincronización y personalización visual.

---

### 4. Organizar una colección de música de 10.000 canciones con metadatos rotos

**El escenario:** Tienes miles de MP3 descargados de distintas fuentes, con títulos como `track01.mp3`, covers mezclados y metadatos incompletos.

**Cómo lo resuelve SPEED:**

1. Cargas toda la biblioteca en el **Editor de Metadatos** (soporta más de 10.000 canciones sin bloquear la interfaz).
2. Usas **Spedy Tag Meta**: escribes el nombre de la canción y el asistente (con internet) autocompleta cover, título, álbum, artista, pista, fecha y descripción.
3. Para las que ya tienen datos parciales, aplicas **presets automatizados** a cientos de audios en un par de clics.
4. Si alguna pista necesita un nombre de archivo coherente, renombras directamente desde el editor (antes no se podía).
5. Guardas tus listas resultantes como playlists y las exportas en `.spdlist` si quieres compartirlas.

**Por qué destaca:** convierte una tarea de fin de semana en una tarde de automatización.

---

### 5. Convertir un video largo a MP3 en un clic

**El escenario:** Tienes un video de una conferencia, un concierto o un podcast en MP4 o MKV y solo quieres el audio para escucharlo en el coche o en el móvil.

**Cómo lo resuelve SPEED:**

1. Abres el video en el reproductor de SPEED.
2. Pulsas el botón de **convertir a audio (MP3) en un clic**.
3. SPEED se encarga del resto con FFmpeg.

**Por qué destaca:** no tienes que abrir un convertidor aparte ni configurar perfiles; el reproductor mismo hace el trabajo.

---

### 6. Ver un video dañado o incompleto que otros reproductores rechazan

**El escenario:** Descargaste una película y se cortó a mitad de descarga, o tienes un archivo antiguo con daños. VLC o el reproductor de Windows se cierran o se niegan a abrirlo.

**Cómo lo resuelve SPEED:**

- El motor de FFmpeg con transcodificación en tiempo real permite **reproducir videos incompletos o dañados** en la mayoría de formatos (excepto MP4 y WebM).
- En MKV y TS, el seek es instantáneo incluso en archivos con problemas.

**Por qué destaca:** rescata contenido que otros reproductores dan por perdido.

---

### 7. Trabajar con 4 pantallas y 120 ventanas a la vez (Multi-Desk en producción)

**El escenario:** Un usuario avanzado quiere ver una película en el monitor principal, otra en el secundario, escuchar música en otra ventana, convertir un lote en una cuarta y tener abierto el editor de metadatos en una quinta.

**Cómo lo resuelve SPEED:**

- **Multi-Desk Windows**: ventanas e instancias ilimitadas con configuración independiente por ventana.
- **Soporte multimonitor**.
- **Probado hasta 120 ventanas** sin pérdida de rendimiento.
- El **Dock/widget flotante** permite controlar el audio y el video sin abrir ventanas nuevas.

**Por qué destaca:** no se limita a "una ventana principal"; permite un flujo de trabajo multitarea real.

---

### 8. Rescatar un equipo viejo para multimedia (Celeron y 4 GB de RAM)

**El escenario:** Tienes una PC antigua con Intel Celeron a 1.4 GHz y 4 GB de RAM y quieres usarla como centro multimedia para música, videos y conversiones ligeras.

**Cómo lo resuelve SPEED:**

- Modo ligero: **~320 MB de RAM** en lugar de los ~450 MB estándar.
- Probado en Celeron 1.4 GHz con 4 GB (funciona) y en Celeron N4100 con 3.3 GB (óptimo estable).
- Animaciones limitadas a 25 fps, sin blur ni transparencias, para no cargar la GPU.
- `Repair_lanzador.exe` repara DLLs/EXEs automáticamente si el antivirus (Norton, McAfee) rompe algo tras una actualización.

**Por qué destaca:** no exige hardware moderno para ser usable; se adapta al equipo que tengas.

---

### 9. Gestionar discos duros externos, USBs y servidores locales desde un solo lugar

**El escenario:** Tienes música y películas repartidas en tres discos duros externos, dos memorias USB y una carpeta compartida en red. Quieres verlo todo sin abrir cinco exploradores distintos.

**Cómo lo resuelve SPEED:**

- El **GMA** centraliza discos duros, USBs, servidores locales e internet en una sola ventana.
- Los exploradores muestran el nombre y la etiqueta de cada disco duro.
- Puedes arrastrar carpetas o unidades completas a la cola del convertidor o al editor de metadatos.
- La **Biblioteca de SPEED** escanea todo el PC (y lo conectado) con scroll infinito y filtros avanzados.

**Por qué destaca:** unifica el almacenamiento disperso en una única interfaz coherente.

---

### 10. Crear y compartir playlists y temas personalizados con amigos

**El escenario:** Quieres pasarle a un amigo tu selección musical para una fiesta y también tu skin personalizada de SPEED para que se vea igual que la tuya.

**Cómo lo resuelve SPEED:**

- Exportas la playlist con la extensión propia **`.spdlist`** y se la envías.
- Tu amigo la importa en su SPEED y ve tus canciones (o arma una galería con varias listas).
- Para el tema visual: creas o editas un skin con **Marker Skin**, lo exportas en **`.spthm`**, y tu amigo lo aplica con un par de clics.
- Ambos formatos se abren directamente desde el explorador de Windows gracias al sistema de argumentos mejorado.

**Por qué destaca:** la personalización y las listas no se quedan encerradas en tu PC; se comparten como archivos portables.

---

### 11. Ver una serie y recordar siempre en qué capítulo te quedaste

**El escenario:** Estás viendo una serie de 8 temporadas y quieres retomarla siempre donde la dejaste, con portada, sinopsis y datos del reparto.

**Cómo lo resuelve SPEED:**

- **Modo Cine**: catálogo local con películas, series, shows y novelas; sinopsis, posters, año, director y actores.
- **Estadísticas de visualización** y memoria de dónde te quedaste.
- **Cajón SP**: últimos vistos y recomendaciones según tus gustos.

**Por qué destaca:** convierte tu carpeta de series en una experiencia tipo Smart TV sin depender de servicios de streaming.

---

**En resumen:** SPEED se usa tanto para trabajos semi-comerciales (convertir y organizar cientos de videos al día) como para el disfrute personal (karaoke, cine en casa, música organizada, subtítulos traducidos sin internet). La gracia no es una sola función aislada, sino que todas se conectan dentro de la misma app.

## Pruebas y rendimiento real (Capturas en vivo)

La mejor forma de comprobar que SPEED cumple lo que promete es verlo trabajando en un entorno real. Estas capturas fueron tomadas en el equipo del desarrollador (Windows 10, entorno de desarrollo activo con múltiples procesos corriendo a la vez).

### Uso de recursos en ejecución (Versión 3.1.5)

<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_jj9.png" width="100%">
</p>

En la captura superior del **Administrador de tareas** se observa el consumo real de SPEED (proceso `Electron (5)`):

- **CPU en reposo/reproducción ligera:** ~0.3% – 4.0% del total del sistema.
- **Memoria RAM:** ~304.1 MB (en modo estándar con la interfaz cargada, manteniéndose en el rango de los ~350 MB documentados).
- **GPU:** ~29.2% cuando está activo con animaciones/visualizador, bajando drásticamente a ~0% en reposo.
- **Disco:** 0 MB/s en reposo (no hay escritura/lectura constante innecesaria).

<p align="center">
  <img src="./Capturas de Pantalla/Screenshot_8.png" width="100%">
</p>

En la segunda captura, con **System Informer (Process Explorer)** y el símbolo del sistema (`electron .`) visibles, se verifica que:

- El proceso principal `SPM-lanzador.exe` y las instancias de `SPM-lanzador.exe` en ejecución consumen apenas entre **4.91% y 1.13% de CPU** y entre **17 MB y 150 MB de Working Set** según el estado.
- El consumo combinado de todo el ecosistema SPEED (lanzador + Electron + procesos hijos) es considerablemente inferior al de un navegador web estándar con una sola pestaña abierta (como se ve en la misma captura con Chrome consumiendo ~415 MB y ~4% de CPU).
- La memoria física total del sistema está en ~78% de uso con el entorno de desarrollo completo abierto (VS Code, Chrome, System Informer, terminal, etc.), lo que confirma que SPEED no monopoliza los recursos ni provoca ahogamiento en el sistema.

### Pruebas de arranque y búsqueda

- **Tiempo de apertura:** 5 segundos menos respecto a la 3.1.5 gracias a la optimización del core de arranque y a la actualización de `fluent-ffmpeg`.
- **Búsqueda en todo el PC:** Integración con `everything-client` y el explorador interno para encontrar archivos al instante sin indexar de nuevo toda la unidad.
- **Escaneo de +10,000 canciones:** Carga fluida sin bloqueo de interfaz, con scroll infinito y metadatos cargados al vuelo.

### Compatibilidad comprobada

Estas pruebas se han realizado en equipos reales con las siguientes características:

- **Windows 10 (build 1608 en adelante) y Windows 11 (hasta build 25H).**
- **PC de bajos recursos:** Intel Celeron 1.4 GHz con 4 GB de RAM (funciona con normalidad en modo ligero).
- **Equipo óptimo:** Intel Celeron N4100 con 3.3 GB de RAM usable y 1.2 GB de VRAM (estable y rápido).
- **Discos HDD y SSD:** apertura en 20–25 s en HDD por revisión de SQL/encriptación, y 3–5 s en SSD.

---

## Cierre: lo que SPEED es y lo que no

SPEED no nació en una oficina corporativa ni tiene un equipo de marketing detrás. Nació en un escritorio, con horas de trabajo gratuito, probado en PCs viejas y en locales de barrio. No pretende ser Premiere, ni DaVinci, ni potplayer. No pretende ser open source si eso significa regalar años de trabajo. 

Pero si algo puedes esperar de SPEED es que **no te va a mentir, no te va a cobrar, no te va a espiar y no te va a dejar tirado cuando más lo necesitas**. 

Si eres de los que odian las apps que te bloquean, te sermonean o te cobran por cada clic, **SPEED es tu casa**. 

Gracias por leer hasta aquí. Y si te sirve, compártelo.

