# Cómo instalar Readarr en Docker - Gestor de libros y audiolibros

## Readarr: Gestor de libros electrónicos y audiolibros tipo Sonarr

⚠️ **PROYECTO DEPRECADO (Junio 2025)**: Readarr ha sido archivado por su equipo de desarrollo debido a la degradación de los metadatos y la falta de mantenedores activos. LinuxServer.io ha deprecado su imagen Docker. Esta guía se mantiene para referencia histórica.

## ¿Qué era Readarr?

Readarr era una aplicación de código abierto que actuaba como gestor y organizador de libros electrónicos y audiolibros, similar a cómo Sonarr lo hace para series de TV. Monitoreaba múltiples feeds RSS para detectar nuevos lanzamientos de autores favoritos y los descargaba, clasificaba y renombraba automáticamente.

Era parte del ecosistema *arr (junto con Sonarr, Radarr, Lidarr, etc.) y se integraba con clientes de descarga como qBittorrent, Deluge, SABnzbd y Transmission.

Integración con Calibre: Readarr podía integrarse con el servidor de contenido de Calibre para añadir libros automáticamente a la librería y gestionar conversiones de formato.

## Características principales (históricas)

### Monitoreo automático
Vigilaba feeds RSS para detectar nuevos libros y audiolibros de tus autores favoritos automáticamente.

### Descarga automatizada
Se integraba con clientes de BitTorrent y Usenet (qBittorrent, SABnzbd, NZBGet, Deluge, etc.).

### Organización inteligente
Renombrado automático de archivos y carpetas según reglas personalizables.

### Upgrades de calidad
Detectaba versiones de mejor calidad de libros ya descargados y los actualizaba (ej. PDF a EPUB).

### Integración con Calibre
Añadía libros automáticamente a la librería de Calibre e iniciaba conversiones de formato.

### Interfaz web moderna
UI consistente con el resto de aplicaciones del ecosistema *arr (Sonarr, Radarr, Lidarr).

### Búsqueda manual
Búsqueda interactiva de releases con filtros y selección manual de la mejor versión.

### Soporte de metadatos
Buscaba metadatos de libros para organización y visualización en la interfaz.

## Instalación con Docker (referencia histórica)

### Opción 1: Docker Run

```bash
docker run -d \
 --name=readarr \
 -e PUID=1000 \
 -e PGID=1000 \
 -e TZ=Europe/Madrid \
 -p 8787:8787 \
 -v /ruta/readarr/config:/config \
 -v /ruta/libros:/books \
 -v /ruta/descargas:/downloads \
 --restart unless-stopped \
 lscr.io/linuxserver/readarr:develop
```

### Opción 2: Docker Compose (recomendado)

```yaml
services:
  readarr:
    image: lscr.io/linuxserver/readarr:develop
    container_name: readarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Madrid
    volumes:
      - /ruta/readarr/config:/config
      - /ruta/libros:/books
      - /ruta/descargas:/downloads
    ports:
      - "8787:8787"
    restart: unless-stopped
```

Accede a http://localhost:8787 para configurar Readarr.

## Configuración avanzada

### Variables de entorno

```
PUID=1000
PGID=1000
TZ=Europe/Madrid
```

### Estructura de volúmenes

- `/config`: Configuración y base de datos de Readarr
- `/books`: Librería de libros organizada
- `/downloads`: Carpeta de descargas del cliente de torrent

Tip de permisos: Asegúrate de que el usuario PUID/PGID tenga permisos de lectura/escritura en los volúmenes montados. Usa `id tu_usuario` para obtener tu UID/GID.

## Integración con Calibre

Readarr podía integrarse con el Calibre Content Server para:

- Añadir libros automáticamente a la librería de Calibre tras descargarlos
- Convertir formatos automáticamente (ej. MOBI a EPUB)
- Sincronizar metadatos entre Calibre y Readarr

Configuración en Readarr:
Settings > Calibre > Enable Calibre Integration
Host: calibre-server-ip
Port: 8080 (por defecto del Calibre Content Server)
Username/Password: si aplica

## Alternativas activas a Readarr

Dado que Readarr fue archivado, te recomiendo considerar estas alternativas:

### Alternativas para libros electrónicos

- **LazyLibrarian**: Gestor de libros con integración con downloaders y notificaciones
- **Calibre-Web + calibre**: Gestión de biblioteca con interfaz web elegante
- **Ubooquity**: Servidor de cómics y ebooks (aunque tampoco recibe muchas actualizaciones)

### Alternativas para audiolibros

- **Audiobookshelf**: Servidor de audiolibros self-hosted muy completo y activo
- **BookSonic**: Servidor de streaming de audiolibros

### Ecosistema *arr alternativo

- **Sonarr**: Series de TV
- **Radarr**: Películas
- **Lidarr**: Música
- **Whisparr**: Contenido adulto

## Casos de uso (históricos)

- Biblioteca digital personal: Automatización de adquisición y organización de ebooks
- Coleccionistas de series: Mantenimiento de series de libros completas y ordenadas
- Audiolibros: Gestión de biblioteca de audiolibros con descarga automática
- Integración Calibre: Automatización del flujo de trabajo de conversión y organización
- Multi-formato: Mantenimiento de copias EPUB, MOBI, PDF y AZW3 sincronizadas

### Referencias (archivadas)

- [Repositorio oficial de Readarr - GitHub (Archivado)](https://github.com/Readarr/Readarr)
- [Wiki de Readarr en Servarr.com](https://wiki.servarr.com/readarr)
- [Imagen Docker de LinuxServer (Deprecated)](https://github.com/linuxserver/docker-readarr)
- [RReading-Glasses (mirror de metadatos no oficial)](https://github.com/blampe/rreading-glasses)
- [Audiobookshelf (Alternativa recomendada)](https://github.com/DTSong/Audiobookshelf)
- [LazyLibrarian (Alternativa activa)](https://github.com/DobyTang/LazyLibrarian)

---

## Redes

- 📼 Youtube: [https://www.youtube.com/@genbyte](https://www.youtube.com/@genbyte)
- ⛓ Github: [https://github.com/JLalib](https://github.com/JLalib)
- 💻 Blog: [https://genbyte.blogspot.com/](https://genbyte.blogspot.com/)
- 🐦 X (Twitter): [https://twitter.com/gen_byte](https://twitter.com/gen_byte)