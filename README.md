# ReproTV

Reproductor de televisión para Android: **Directo**, **Videoclub** y **Series**, a partir de listas
M3U/M3U8 que aporta el propio usuario. La app **no incluye ningún canal, película ni serie**.

## Funciones
- Importar listas M3U/M3U8 por URL o desde un archivo; actualizar y eliminar listas.
- Tres secciones, buscador, categorías (grupos de la lista) y favoritos.
- Series agrupadas por temporada y episodio.
- Reproductor Media3/ExoPlayer: controles, pantalla completa (giro horizontal), selección de audio y
  subtítulos (engranaje y botón CC), pantalla siempre encendida, y errores explicados con "Reintentar".
- Interfaz adaptable: barra inferior en móvil, raíl lateral en tablet, rejillas que se ajustan al ancho.

## Estructura
```
app/src/main/java/com/karlos/reprotv/
  ReproTvApp.kt, MainActivity.kt
  data/   Database.kt (Room)  M3uParser.kt  ContentClassifier.kt  PlaylistRepository.kt
  ui/     AppNav  BrowseScreen  SeriesDetailScreen  PlaylistsScreen  PlayerScreen  ViewModels  Components
  ui/theme/Theme.kt
.github/workflows/android.yml   (compilación en GitHub Actions)
```

## Compilar con GitHub (sin Android Studio)
1. Sube todo el contenido de esta carpeta a un repositorio de GitHub (incluida `.github/`).
2. Pestaña **Actions** → "Compilar APK" (se lanza sola con cada push, o con *Run workflow*).
3. Al terminar, descarga el APK desde **Artifacts** (`ReproTV-debug-apk`).
4. Instálalo en el móvil (hay que permitir "instalar apps de orígenes desconocidos").

### Compilar en local
Con Android Studio (Koala o superior) abre la carpeta y pulsa Run. Por línea de comandos:
`gradle assembleDebug` (JDK 17 y Gradle 8.9).

## Uso
Abre la app → icono de engranaje → **Añadir lista** (URL o archivo). El contenido aparece
clasificado en Directo / Videoclub / Series.

## Clasificación Directo / Videoclub / Series (heurística)
Las listas M3U no indican el tipo. Se decide así:
- **Serie:** el nombre contiene `S01E02` (o similar) o la URL contiene `/series/`.
- **Videoclub:** la URL contiene `/movie/`, termina en .mp4/.mkv/.avi/.mov/.m4v/.wmv/.webm, o el grupo se
  llama VOD/Movies/Películas/Cine/Videoclub (salvo que la URL parezca un directo).
- **Directo:** todo lo demás.
Si tu lista usa otra convención, se ajusta en `ContentClassifier.kt`.

## Limitaciones
- **Formatos soportados:** HLS (.m3u8), DASH, SmoothStreaming, RTSP, MPEG-TS, MP4, MKV, WebM, MPEG-PS, FLV…
- **No soportados sin añadir dependencias:** RTMP (módulo `media3-datasource-rtmp`), AVI y WMV (sin extractor
  en Media3), y contenido con DRM (requiere configurar licencias).
- **Códecs:** MPEG-2 vídeo, MP2 (MPEG-1 capa II), AC-3/E-AC-3 y DTS dependen del decodificador del
  dispositivo. Si falla, la solución es la extensión FFmpeg de Media3 (hay que compilarla desde fuente) o
  cambiar a libVLC.
- **Subtítulos:** los incrustados (CEA-608/708, DVB, WebVTT, tx3g, SRT en MKV) funcionan; no se cargan
  archivos de subtítulos externos.
- **HTTP sin cifrar:** el manifiesto permite tráfico HTTP porque muchas listas lo usan. Es un compromiso
  de seguridad; desactiva `usesCleartextTraffic` si tus listas son todas HTTPS.
- Cabeceras por canal: se respetan `#EXTVLCOPT:http-user-agent` y `http-referrer`; no el formato `|User-Agent=`.
- No hay guía de programación (EPG), ni optimización específica para Android TV con mando.
- Una URL directa a un único flujo HLS no es una lista: impórtala dentro de una lista M3U.
- Listas de decenas de miles de elementos funcionan, pero se cargan enteras; para listas enormes, conviene Paging 3.
