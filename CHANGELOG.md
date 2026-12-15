## [0.9.27] - 2026-12-15

### Added
- Diagnostico **seguro** (sin recorrer archivos) para USB que cuelgan el Explorador
- **Expulsar USB** y **Desmontar a la fuerza** (Windows)

## [0.9.26] - 2026-12-13

### Fixed
- Conversion: cierre explicito de imagenes, guardado atomico, gc y notificacion al Explorador (menos bloqueos copiar/pegar/borrar)

## [0.9.24] - 2026-12-09

### Fixed
- Metadatos: pagina en blanco por manejador JS de drag-and-drop incompatible

## [0.9.23] - 2026-12-09

### Fixed
- Audio: escritura in-place con mutagen (evita WinError 5 Acceso denegado al replace)
- _atomic_replace: reintentos y aparcado del destino si el archivo esta bloqueado
- Metadatos: zona arrastrar y soltar + mejor resolucion de rutas

## [0.9.22] - 2026-11-22

### Fixed
- Metadatos WinError 17: temporales en la misma unidad que el archivo (F: vs C:\\Temp)
- Notificaciones NiceGUI tras rebuild de paneles (slot eliminado)

## [0.9.21] - 2026-11-19

### Fixed
- Metadatos: RuntimeError al quitar archivo/panel (rebuild diferido fuera del slot eliminado de NiceGUI)

## [0.9.20] - 2026-11-19

### Changed
- Metadatos: quitar archivo, quitar panel completo, restaurar valores y vaciar todos los paneles

## [0.9.19] - 2026-11-18

### Changed
- Metadatos: panel independiente por tipo (PDF / JPEG / Audio)
- Lectura automatica al seleccionar; muestra valor actual y campo editable
- Aplicar/Simular por tipo o global; solo escribe campos modificados

## [0.9.18] - 2026-11-18

### Changed
- Metadatos: selector grafico multi-archivo + lista agrupada por tipo (PDF/JPEG/Audio)
- Ruta manual solo como opcion secundaria (expansion)

## [0.9.17] - 2026-11-18

### Added
- Metadatos **fase 2 — audio**: MP3, FLAC, OGG/Opus, M4A/AAC, WMA, WAV (mutagen)
- Mismos campos UI (creador→artist, asunto→album, copyright, comment, licencia)
- Copia temporal + save + verificacion + backup

## [0.9.16] - 2026-11-18

### Added
- **Metadatos** (`/tools/metadata`): leer/editar creador, autor, derechos, licencia, titulo (PDF + JPEG)
- Escritura atomica, verificacion post-escritura, backup `.filesage_meta.bak`, dry-run
- Dependencia `piexif` para EXIF JPEG sin re-encodear pixeles

## [0.9.15] - 2026-10-06

### Fixed
- No copiar System Volume Information / $Recycle.Bin
- Timeout adaptativo (archivos pequeños se saltan antes en USB lentos)
- Stall más agresivo (12s sin progreso)

## [0.9.14] - 2026-10-06

### Added
- Diagnostico Windows: Get-Volume, Get-PhysicalDisk, SMART PredictFailure, eventos System (disk/NTFS 7,11,51,55,98,153…)

## [0.9.13] - 2026-10-06

### Fixed
- Connection lost: progreso ya no notifica UI desde hilos de trabajo
- Stall 20s / timeout 90s → omite archivo y sigue; resumen de incompletos al final
- Errores de job no tumban el servidor NiceGUI

## [0.9.12] - 2026-10-06

### Fixed
- Copia por bloques (1 MB) con timeout 90s por archivo y cancelacion real
- Archivos colgados se omiten y se continua; cancelar ya no espera el archivo entero

## [0.9.11] - 2026-10-06

### Added
- Diagnostico de disco/USB (`/tools/disk`)
- Copia de carpetas con progreso por archivo (ya no se queda al 0%)

## [0.9.10] - 2026-10-06

### Fixed
- Version de UI siempre desde archivo VERSION (ya no se queda en 0.8.16 del config de usuario)
- Ventana nativa maximizada / centrada al iniciar

## [0.9.9] - 2026-10-06

### Fixed
- Copiar/Mover desde unidad o carpeta: expande el contenido al destino
- Con omitir, salta lo que ya existe

## [0.9.8] - 2026-10-06

### Fixed
- Copiar/Mover: el origen del selector se incluye al preparar plan (ya no exige el paso extra)
- Mensajes claros si la ruta no existe; normalizacion de unidades Windows (`F:` → `F:\`)

### Improved
- UI de transfer: secciones Origen / Destino; carpetas completas etiquetadas en el plan

## [0.9.7] - 2026-10-06

### Added
- **Copiar / Mover** (`/tools/transfer`): plan, dry-run, conflictos rename/skip/overwrite
- Integracion con seleccion de Buscar e Historial (MOVE reversible)

## [0.9.6] - 2026-09-28

### Added
- **Fase D Buscar**: filtros (tamano, fecha, solo imagenes, excluir FileSage_*)
- Sugerencias contextuales tras la busqueda
- Presets de busqueda persistidos en ~/.filesage/search_presets.json

## [0.9.5] - 2026-09-28

### Added
- **B2 Imagenes similares** (dHash + Hamming): Herramientas → Imagenes similares
- Modo separado de duplicados exactos; umbral configurable; papelera con progreso

## [0.9.3] - 2026-09-28

### Added
- **FileSage.bat** / **FileSage.ps1** en la raiz (doble clic, sin comandos)
- Menu interactivo `scripts/launcher_menu.py`
- Archivo **VERSION** + `scripts/sync_version.py`
- Documentacion `docs/LAUNCHER.md` y README orientado al launcher

### Improved
- run_filesage.py muestra version y soporta --menu

## [0.9.2] - 2026-09-26

### Added
- Suite de integridad (`tests/integrity/` + `scripts/run_integrity.py`)
  - Salud de codigo, rutas web, imports, flujos motor≈UI, contratos de sesion
  - Regresion: Smart no debe usar state['results']

## [0.9.1] - 2026-09-26

### Fixed
- KeyError results en Smart: codigo de Buscar se habia fusionado por error en page_smart

## [0.9.0] - 2026-09-26

### Added
- Cache de hashes (path+size+mtime) para rescaneos mas rapidos (B1)
- Estrategias al limpiar duplicados: newest / oldest / shortest_name / prefer_path (A4)
- Vista previa con lista antes de enviar a papelera (A2)

### Improved
- Progreso en ejecucion de acciones (A1)
- Historial: texto sobre que se puede deshacer (A3)
- Ajuste: activar/desactivar cache de hashes

# Changelog

Todos los cambios relevantes de FileSage se documentan aqui.
Formato basado en [Keep a Changelog](https://keepachangelog.com/) y [Semantic Versioning](https://semver.org/).

## [0.8.16] - 2026-09-01

### Improved
- Buscar: operaciones in-situ con barra de progreso (papelera, duplicados, convertir)
- execute_actions_progressed en el motor
- Navegar a otras secciones queda como opcion avanzada

## [0.8.15] - 2026-09-01

### Improved
- Busqueda inteligente: ignora carpetas FileSage_* y metadatos genericos; prioriza nombre

## [0.8.14] - 2026-09-01

### Fixed
- Buscar: por defecto solo nombre de archivo (no carpetas como FileSage_converted)

## [0.8.13] - 2026-09-01

### Added
- Buscar: acciones (papelera, exportar, copiar) y puente a Duplicados/Smart/Convertir/Organizar/Limpieza
- Seleccion compartida entre herramientas (session_store)

## [0.8.12] - 2026-09-01

### Fixed
- Duplicados: solo contenido identico (hash multi-region + completo + verificacion)
- Mismo tamano ya no genera falsos positivos (p. ej. MP3 distintos)

## [0.8.11] - 2026-09-01

### Fixed
- Convertidor: no duplica salidas; detecta formato real; omite *_converted y destinos existentes

## [0.8.10] - 2026-08-29

### Improved
- Panel de Estado/progreso siempre visible (barra, %, cancelar)
- Duplicados: progreso por fases (escaneo 0–40 %, hash 40–100 %)

## [0.8.9] - 2026-08-29

### Improved
- Diagnostico de red: latencia TCP multi-destino y velocidad estimada leve (CDN)
- Heuristicas por latencia alta / bajada muy lenta

## [0.8.8] - 2026-08-29

### Added
- Diagnostico inteligente de red + causa probable y reparaciones seguras

## [0.8.7] - 2026-08-29

### Fixed
- Icono nativo: usar start_args + WM_SETICON (Windows); nunca icon= en create_window

## [0.8.6] - 2026-08-29

### Fixed
- Arranque nativo: no pasar icon= a pywebview si la version no lo soporta

## [0.8.5] - 2026-08-29

### Improved
- Carpetas vacías: barra de acciones visible (simular / papelera / definitivo)

## [0.8.4] - 2026-08-29

### Added
- Icono propio FileSage (SVG/PNG/ICO) en ventana nativa y favicon web

## [0.8.3] - 2026-08-28

### Added
- Selector inteligente de puerto libre (evita choques con otras apps)
- Preferidos 8765+; fallback automatico; FILESAGE_PORT; --port 0 = auto

## [0.8.2] - 2026-08-28

### Added (Bloque 3)
- Limpieza profunda: carpetas vacias + archivos antiguos
- Dry-run / papelera / borrado definitivo (confirmacion escrita)
- Vaciar papelera del sistema (Windows API / macOS / Linux XDG)
- Pulido visual: hover en cards

## [0.8.1] - 2026-08-28

### Added (Bloque 2)
- Organizar por tipo: plan, dry-run y mover a FileSage_Organizado/
- Engine.build_organize_plan / organize_plan_to_actions
- Herramientas → Organizar por tipo (web)

## [0.8.0] - 2026-08-28

### Added (Bloque 1)
- Aviso de workspace peligroso / perfil completo
- Exclusiones recomendadas (AppData, .git, node_modules…) conmutables en Ajustes
- Un solo job global: botones de accion se deshabilitan mientras hay trabajo

## [0.7.4] - 2026-08-27

### Fixed
- Etiquetas truncadas en convertidor (Formato de salida / Calidad)
- Convertidor: no reconvierte mismo formato (jpg≈jpeg) ni archivos en FileSage_converted

## [0.7.3] - 2026-08-27

### Added
- Aviso al cambiar de seccion con trabajo en curso
- Notificacion al terminar un job (tambien si estabas en otra pagina)
- Persistencia de resultados por seccion (Espacio, Duplicados, Smart, Buscar)

## [0.7.2] - 2026-08-27

### Fixed
- ActionType.COPY implementado (safe_copy)

### Added
- Herramienta Carpetas vacias
- Herramienta Comprimir ZIP
- docs/ANALYSIS.md (bugs, mejoras, roadmap herramientas)

## [0.7.1] - 2026-08-27

### Added
- Directorio de trabajo maestro (persistido en ~/.filesage/workspace.json)
- Boton Examinar… con dialogo nativo de carpeta (WebView)
- Por seccion: usar workspace o carpeta individual

## [0.7.0] - 2026-08-27

### Fixed
- Layout web roto (sidebar/contenido): ahora header + left_drawer nativos NiceGUI

### Added
- Seccion Herramientas + convertidor de imagenes (cualquier formato → PNG/JPG/WEBP/…)
- Carpeta de salida inteligente FileSage_converted

## [0.6.1] - 2026-08-27

### Added
- Web: barra de progreso + Cancelar (Espacio, Duplicados, Smart, Buscar)
- Smart: checkboxes, seleccionar todos / quitar seleccion
- docs/MANUAL_TEST_WEB.md checklist de prueba en PC

## [0.6.0] - 2026-08-27

### Changed
- UI web por defecto en **ventana nativa** (pywebview), estilo app de escritorio
- Shell visual rediseñado: sidebar, tipografia, cards, colores mas premium
- `--browser` en launcher para forzar navegador

## [0.5.2] - 2026-08-27

### Added
- Web: estados vacios y microcopy en todas las paginas
- Web: export JSON/CSV (Espacio y Duplicados) con descarga
- Log por defecto en ~/.filesage/filesage.log
- Tests de paridad web/engine

### Changed
- UI web mas clara y consistente

## [0.5.1] - 2026-08-27

### Changed
- UI Qt/web: tema mas elegante (radios, tipografia, status bar, tooltips)
- Launcher: --gui / --web / --check / --install / --port
- Empaquetado aplazado; docs/STABILITY.md con checklist hacia 1.0

## [0.5.0] - 2026-08-27

### Added
- Etapa E: paridad web — Smart, Buscar, Historial, Config
- Duplicados web: dry-run y limpieza a papelera con confirmacion
- Smart web: generar plan, simular y ejecutar seleccion alta
- Settings web: dry-run, papelera, min size, ocultos

## [0.4.0] - 2026-08-27

### Added
- Etapa D: adaptador web NiceGUI (`presentation/web/`)
- Paginas: Dashboard, Espacio, Duplicados, About
- Extra opcional: `pip install filesage[web]`
- Comandos: `filesage web`, `filesage-web`

## [0.3.2] - 2026-08-27

### Changed
- Etapa C: adaptador Qt estabilizado
- Asistente: progreso %, cancelar escaneo, navegacion corregida
- Barra de estado global en MainWindow
- Errores con detalle (dialogo + etiqueta)
- Plan Smart y paginas Espacio/Duplicados con progreso visible

## [0.3.1] - 2026-08-27

### Added
- ProgressReporter y CancellationToken (contrato de aplicacion)
- Progreso real en scan / duplicados / smart plan
- Cancelacion cooperativa desde UI (Espacio, Duplicados)
- Tests de progreso (25 total)

## [0.3.0] - 2026-08-27

### Changed
- Licencia MIT → GPL-3.0-or-later
- Formalizado contrato ApplicationAPI (application/api.py)
- presentation/ ya no importa services/ ni infrastructure/
- Version 0.3.0

### Added
- docs/ARCHITECTURE.md
- Engine.identify_file, new_action_id, smart_plan_to_actions

## [0.2.0] - 2026-08-27

### Added
- Modo Smart con plan de limpieza (confianza alta/media) y organizacion por tipo de archivo
- Columna "Que es" con tipo MIME y metadatos (Pillow, tinytag, pypdf, puremagic)
- Iconos vectoriales (QtAwesome) y animaciones de transicion
- Pagina Buscar (nombre, extension, metadatos opcionales)
- Seleccionar visibles / quitar seleccion / solo confianza alta en Plan inteligente
- Filtro de texto en el plan Smart
- Configuracion persistente en ~/.filesage/config.yaml
- Lanzador robusto scripts/run_filesage.py

### Changed
- Dashboard responsive (1/2/3 columnas) con scroll
- Tema sidebar con mayor especificidad (evita botones "pegados" en azul)
- Navegacion exclusiva con QButtonGroup
- Version de app 0.2.0

### Fixed
- Solapamiento de tarjetas en el Dashboard
- Estado de botones del menu lateral que permanecian iluminados
- Dependencias deprecadas (PyPDF2/mutagen) sustituidas por pypdf y tinytag

## [0.1.0] - 2026-08-26

### Added
- Fundacion modular, scanner, espacio, duplicados, acciones, GUI base, CLI
