# Changelog

Todos los cambios notables en **SPEED Multimedia Player** se documentan en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/),
y este proyecto sigue el versionado semántico adaptado a versionados grandes (`x.0`) y parches menores (`x.x.x`).

---

## [3.2.0] - 29/12/2026 (64 bits)
**Tamaño:** ~384 MB  
**Soporte:** Windows 10 y 11 (64 bits)  
**Enfoque:** Playlists unificadas, Editor de Temas visual, integración de metadatos, persistencia de conversión y arranque 5 s más rápido.

### Añadido
- **Gestor de Playlists unificado**: 3 ventanas conectadas (Crear, Agregar y Gestor profesional) para crear, editar nombres, ítems, metadatos, subtítulos, traducción, propiedades, mover, copiar o eliminar sin salir de la ventana.
- **Extensión propia `.spdlist`**: exportar, importar y compartir playlists (con guardado automático interno).
- **Editor de Temas / Marker Skin**: 13 temas base + editor visual en vivo para colores y fondo de la app.
- **Extensión propia `.spthm`**: exportar e importar skins para compartir con amigos.
- **Spedy Tag Meta mejorado**: autocompleta cover, título, álbum, descripción, pista, fecha y artista con internet solo escribiendo el nombre.
- **Menú contextual dinámico**: cambia según el contexto (audio, video, convertidor, etc.).
- **Apertura inteligente de archivos desde el explorador**: si abres audio mientras escuchas música, cierra el actual y abre el nuevo; si abres video, la música se respeta y se abre en ventana aparte; lo mismo con imágenes. Abre `.spdlist` y `.spthm` directamente desde Windows.

### Mejorado
- **Editor de Metadatos**: integración real con reproducción, explorador de música incorporado, automatización de presets en 2 clics, conectores de subtítulos (cambiar/descargar/traducir) y renombrado directo del archivo físico.
- **Convertidor**: cola persistente ante apagones; si añades videos a mitad de conversión, se recuerda y reanuda.
- **Rendimiento**: core de arranque optimizado y `fluent-ffmpeg` actualizado → la app abre **5 segundos más rápido** que la 3.1.5.
- **LUNA (`luna-clasificador`)**: mejorada y optimizada para uso comercial.

### Cambiado
- El sistema de argumentos de la app fue renovado para gestión inteligente de instancias.

### Corregido / Notas
- Sin *breaking changes*. Compatibilidad total con la 3.1.5.

---

## [3.1.5] - 06/12/2026 (64 bits)
**Tamaño:** 376 MB  
**Soporte:** Windows 10 y 11 (64 bits)

### Añadido
- **LUNA (Nuevo módulo)**: clasificador local sin internet ni IA. Detecta series, pelis, shows, programas de TV, grabaciones, videoclips, AMV, anime, batallas del frikismo y grabaciones de teléfono. Extrae duración, capítulo, temporada y metadatos. Integrado en convertidor (sustituye organización automática), reproductor de video y Modo Cine.
- **Modo Cine ampliado**: categorías de shows, programas de TV, novelas (turcas, mexicanas, doramas) y organización con un clic vía LUNA.

### Mejorado
- **Audio**: ecualizador reparado (no se bloquea al activar/desactivar 8 veces), descargas con selección de bitrate/contenedor, ventana de descargas reparada (cover inexistente ya no falla), Modo Historia reparado (sin fugas de RAM).
- **Video**: lista con categorías de LUNA y clasificación en vivo; hover con miniatura, SRT e idiomas; ventana dedicada de personalización de subtítulos; conversión de videos de 8 GB–40 GB (más de 40 GB experimental); core del convertidor reescrito; módulo de reintentos fallidos; guardado JSON con doble salva contra apagones; organización antigua sustituida por LUNA (desactivable).
- **Rendimiento**: Electron 44.10.2 y actualización de librerías; temas universales en todas las ventanas; GMCA con espera reducida de ~20 s a ~3 s; exploradores muestran etiqueta del disco duro.

### Notas
- Sin *breaking changes*. Enfoque en rendimiento, estabilidad y núcleo.

---

## [3.1.0] - 28/09/2026 (64 bits)
**Tamaño:** 321 MB  
**Soporte:** Windows 10 y 11 (64 bits)

### Añadido
- **Audio**: AutoPlay/Dados Custom (lista automática de 2 a 100.000 ítems), edición rápida de metadatos con clic derecho, botón flotante con horas/cantidad, organización por carpetas con playlists, soporte FLAC/MIDI, menú contextual en botonera, visualizador apto para daltónicos, cover tipo vinilo.
- **Video**: soporte real de AVI, MPG, MKV, TS, WMV, M4A con seek perfecto; hover con datos del video actual y siguiente; lista reescrita con tabs dinámicos; botón PLUS con efectos en tiempo real; arrastre de carpetas/unidades completas.
- **Imagen**: historial de vistas, puente Galería ↔ Visualizador, modo Collage mejorado, miniaturas para listas largas, rutas con emojis y rutas largas reparadas.
- **Modo Cine**: nuevo tab tipo Smart TV con soporte de controles remotos, catálogo local, navegación por año/director/actores/género/posters/sinopsis/rankings, estadísticas de visualización.
- **Sistema Admin**: múltiples APIs/keys IMDb, varias cuentas (niños, trabajo, personal), recomendaciones según gustos, contraseñas.
- **CenterControl**: franja roja superior para administrar ADMIN, ajustes, alarmas, apagados programados, reinicios y acceso directo a herramientas.
- **Cajón SP**: recientes reescrito desde 0 con dock extendible, últimos vistos, más/menos repetidos, recomendados, destacados, nunca vistos, tips y filtrado avanzado.
- **Multi-Desk Windows**: ventanas e instancias ilimitadas con configuración independiente, soporte multimonitor, probado hasta 120 ventanas sin pérdida de rendimiento.
- **Convertidor**: opción Copy sin recodificar, modos Experto/Equipo/Audio, organización automática por series/pelis/variados/música, sistema de duplicados, cola editable sin detener conversión, reanudación tras apagón (compatible con Multi-Desk), presets guardables.

### Mejorado / Corregido
- **Audio**: streaming y podcasts reparados, historial de reproducciones corregido, filtro mejorado.
- **Rendimiento**: 3% CPU en reposo, 170 MB RAM y 10% GPU en ventana principal; sin blur ni transparencias, animaciones limitadas a 25 fps.
- **Bugs resueltos**: imagen rota en modo imágenes ya no deja la app en blanco; apertura lenta por errores de DB reparada; limpieza automática de temporales a los 20 s; viaje de video a audio ya no rompe la app; `Repair_lanzador.exe` repara DLLs, EXEs y DB (antivirus Norton y McAfee ya no rompen la app).

### Notas legales
- Sistema de descargas eliminado en países con leyes de copyright; solo activo en países sin esas leyes.

---

## [3.0.0] - 16/05/2026 (64 bits)
**Tamaño:** 300 MB  
**Soporte:** Windows 10 y 11 (64 bits)

### Añadido
- **Spedy Download Pro**: descarga videos de redes sociales con colas, historial automático, subtítulos y elección de calidad/formato.
- **Biblioteca de SPEED**: escaneo de todo el PC, organización local por tipo con scroll infinito, navegación local y nube, renombrar/eliminar/crear carpetas.
- **Centro de Mando**: control total de la app (últimos capítulos, música reciente, clima, batería, tips, ajustes rápidos, backups).
- **13 Temas Visuales**: Púrpura original, Pastel, Bosque, Red-Noche, Noche Azulada, Cielo Azul, XP Claro, Claro, Oscuro, Amber, Matrix, Rojo Fuego y Multicolor.
- **Reproductor de Video mejorado**: conversión a audio MP3 en un clic, modo simple y avanzado.
- **Convertidor con aceleración GPU**: Intel/NVIDIA, recuerda el progreso ante cortes.
- **Ajustes remodelados** y optimización general de fluidez, peso y estabilidad.

---

## [2.9.0] - 24/02/2026 (64 bits)
**Tamaño:** 226 MB  
**Soporte:** Windows 8, 10 y 11 (64 bits)

### Añadido
- **Ecualizador** personalizable con múltiples presets.
- **Visualizador inteligente**: cambia de color según horario y cover.
- **Modo Catálogo**: sugerencias según gustos locales (métricas de uso, likes, repeticiones).
- **Editor de Metadata profesional**: edición mínima/completa, automatización para cientos de audios, edición directa desde el reproductor.
- **Renombrar archivos** desde el menú contextual/lista.
- **Clip (portapapeles inteligente)**: capturas, textos, imágenes, autocompletado para IA, traducciones, subtítulos y metadatos.

### Mejorado / Corregido
- **Reproductor de Video**: retroceder/avanzar 10 s, FLAC sin errores, optimización RAM/GPU (probado en Celeron 1.4 GHz con 4 GB RAM).
- **Bugs resueltos**: IA y módulo de traducción `.srt` y `.vtt`, entre otros.

---

## [2.8.0] - 22/01/2026 (64 bits)
**Tamaño:** 200 MB  
**Soporte:** Windows 8, 10 y 11 (64 bits)

### Añadido
- **Traducción con IA local integrada**: inglés → español sin conexión, sin límites, 100% privada (próximamente más idiomas).
- **Ventana de subtítulos para audio rediseñada**: edición avanzada, gestión local, búsqueda en internet en 2 clics, guardado en PC, traducción automática y soporte de emojis.
- **Sistema de karaoke completo**: ventana a pantalla completa, sincronización precisa, personalización de letras y colores.
- **Soporte para pantallas secundarias** + control remoto vía red desde ventana de notificaciones (Sistema Centralizado de Control SPEED).
- Nuevo logotipo y ajustes visuales.

### Mejorado
- **Convertidor de video**: miniaturas en tiempo real, cálculo de espacio previo, bugs de bitrate corregidos.
- **Entrada de audio**: +10,000 canciones instantáneas sin bloqueos.
- **Consumo de RAM**: ~300 MB en modo estándar (64 bits).
- **Ventana de propiedades** mejorada.

---

## [2.7.0] - 30/12/2025 (64 bits)
**Tamaño:** 179 MB  
**Soporte:** Windows 8, 10 y 11 (64 bits)

### Añadido
- **Galería integrada**: escaneo del PC por ruta, fecha y GPS + editor rápido (recortar, efectos).
- **Reproductor de video mejorado**: Dual Audio, subtítulos integrados, MKV optimizado hasta 4K.
- Nuevos formatos: AAC, FLAC, GIF animado.
- **Convertidor remodelado**: audio y video, subtítulos internos/locales/hardcoded, Dual Audio con detección de idioma, organización por carpetas/géneros sin duplicados.
- **Edición de subtítulos en modo karaoke** (línea por línea).
- **Módulo de propiedades**: codec, peso, miniatura, GPS, tiempo, etc.
- Calculadora con modo claro/oscuro.
- Favoritos integrados en todo el reproductor de audio.
- 5 estilos de visualizador de audio.
- **Dock/widget flotante** para controlar audio y video sin abrir la app.
- Actualización automática, backup completo e integración con Windows.

### Mejorado
- Uso de ~170 MB de RAM; carga de +8,000 canciones con metadatos (meta: 10,000).
- Optimizado para PCs antiguos.
- Corrección de cierres y congelamientos al cargar archivos con historial corrupto.

---

## [2.6] - 24/11/2025 (32 bits y 64 bits)
**Tamaño:** 121 MB  
**Soporte:** Windows 10/11 (32 bits y 64 bits)

### Añadido / Mejorado
- **Reproductor de Video**: lee AVI, WMV, RMBV y 64 formatos más; edición de anotación por frames; integración de API para subtítulos; sugerencias de películas según gustos; captura de pantallas y libro de anotaciones con redimensionamiento.
- **Explorador**: navegación en Mis Documentos y búsqueda en todo el PC.
- **Listas personalizadas** ilimitadas.
- **Visualizador**: 5 tipos de ondas (o aleatorio).
- Remodelación visual completa de bordes.
- Opciones de bajos recursos para PCs antiguos.
- Nueva barra de notificación nativa (audio actual, metadata, favoritos).
- Gestión de backups y actualización automática.
- Integración con Windows e iconos mejorados.
- Menos consumo de GPU y mayor minimalismo.

---

## [2.5] - 18/10/2025 (64 bits)
**Tamaño:** 165 MB  
**Soporte:** Windows 10/11 (64 bits)

### Mejorado
- Corrección de múltiples errores de la 2.4.
- Menos consumo de GPU.
- Convertidor de video: corregido BUG en TS.
- *Nota:* no lee AVI, WMV ni RMBV en esta versión.

---

## [2.4] - 15/10/2025 (32 bits)
**Tamaño:** 131 MB  
**Soporte:** Windows 10/11 (32 bits)

### Añadido
- Soporte de imágenes y edición mejorado.
- Reproductor de video con Bloc y Comentarios.
- Descarga y suma automática/manual de subtítulos y karaoke para audio.
- Lectura automática de subtítulos de video locales.
- **Modo Cine**: poster, nombre, descripciones y detalles de series/películas/videos.

### Mejorado
- Menos consumo de GPU; BUG en TS corregido.
- *Nota:* no lee AVI, WMV ni RMBV.

---

## [2.2] - 28/09/2025 (32 bits, Windows Nativo)
**Tamaño:** 161 MB  
**Soporte:** Windows 10/11 (32 bits)

### Añadido / Mejorado
- Reproductor independiente complementario a SPEED.
- Reproductor de video recuerda dónde te quedaste.
- Lee todos los formatos de audio; ~20 MB de RAM (solucionado fallo en PCs viejos que consumía 3 GB y causaba pantallazo azul).
- Convertidor de video.
- Modo Isla Dinámica mejorado + lectura de cover MP3.
- Modo Cine con poster, nombre, descripciones y sinopsis.
- *Nota:* no lee AVI, WMV ni RMBV.

---

## [2.1] - 21/08/2025 (32 bits, Windows Nativo)
**Tamaño:** 101 MB  
**Soporte:** Windows 10/11 (32 bits)

### Añadido / Mejorado
- Reproductor independiente complementario.
- Reproductor de video sin bugs; lectura de todos los formatos de audio; ~20 MB RAM.
- Interfaz mejorada y animaciones suaves; Isla Dinámica con cover de MP3.
- Instalación independiente y uso con "Abrir con" en Windows.

---

## [2.0] - 13/08/2025 (64 bits, Windows Nativo)
**Tamaño:** 100 MB  
**Soporte:** Windows 10/11 (64 bits)

### Añadido
- Reproductor complementario a SPEED (independiente).
- Lectura de subtítulos `.srt` y `.vtt` locales (adjuntar manualmente).
- Todos los formatos de audio; ~20 MB RAM.
- Interfaz colorida, Modo Isla Dinámica.

---

## [1.9.52] - 01/06/2025 (64 bits)
**Tamaño:** 49 MB (parche)  
**Soporte:** Windows 10/11 (64 bits)  
**Requisito:** Tener instalada la v1.8.20

### Añadido / Corregido
- Reparación de bugs y errores críticos.
- Reproductor de video lee `.srt` y `.vtt` locales manualmente.
- Convertidor de audio mejorado; mejor optimización de RAM.
- Alarmas y avisos de notificaciones.
- Interfaz rediseñada; editor de texto guarda en `.doc`.

---

## [1.8.20] - 22/05/2025 (64 bits)
**Tamaño:** 194 MB  
**Soporte:** Windows 10/11 (64 bits)

### Añadido
- Soporte para 20+ formatos.
- Grabadora de voz.
- Convertidor de audio.
- Explorador de archivos.
- Cuentas y contraseñas.
- Interfaz rediseñada.
- Editor de texto.
- Corrección de bugs críticos.

---

## [1.0.90] - 29/04/2025 (64 bits)
**Tamaño:** 33 MB (parche)  
**Soporte:** Windows 10/11 (64 bits)  
**Requisito:** Tener instalada la v1.0.26

### Añadido
- Confirmación antes de renombrar y eliminar.
- Canvas para visualizador de audio.
- Soporte de micrófono.
- Soporte a códec MP4 y MKV.
- Corrección de errores de la versión anterior.

---

## [1.0.26] - 25/04/2025 (64 bits)
**Tamaño:** 144 MB  
**Soporte:** Windows 8/10 (64 bits)

### Mejorado
- Rendimiento en HD.
- Códec para AVI.
- Función para exportar archivos.
- Nuevo reproductor FLAC.

---