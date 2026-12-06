# Historial de versiones / Changelog

## [v5.3.0-dlss-r3](https://github.com/josephr0100/Blender-DLSS/releases/tag/v5.3.0-dlss-r3) · 2026-12-06

- Se sincronizó el código fuente de la caché de movimiento de DLSS que ya incluía el ejecutable. Con **Persistent Data**, Cycles puede reutilizar el movimiento del fotograma anterior en fotogramas consecutivos compatibles. / Added the source for the DLSS motion cache already present in the executable. With **Persistent Data** enabled, Cycles can reuse motion across eligible consecutive frames.
- El ZIP limpio incluye los scripts de arranque y diagnóstico de Blender para Windows. / The clean ZIP includes Blender's Windows startup and diagnostic scripts.

## [v5.3.0-dlss-r2](https://github.com/josephr0100/Blender-DLSS/releases/tag/v5.3.0-dlss-r2) · 2026-12-04

- El ZIP incluye una carpeta `portable` vacía para que Blender inicie con los ajustes de fábrica y guarde las preferencias por separado. / The ZIP includes an empty `portable` folder so Blender starts with factory defaults and stores preferences separately.

## [v5.3.0-dlss](https://github.com/josephr0100/Blender-DLSS/releases/tag/v5.3.0-dlss) · 2026-12-04

- Primera compilación pública portátil de Blender 5.3.0 para Windows x64. / First public portable Blender 5.3.0 build for Windows x64.
- NVIDIA DLSS Ray Reconstruction en el render final de Cycles, con DLAA a resolución nativa y modos de escalado DLSS. / Cycles final-render support for NVIDIA DLSS Ray Reconstruction, including native-resolution DLAA and DLSS upscaling modes.
- Render de prueba verificado en una GeForce RTX 4090. / Test render verified on a GeForce RTX 4090.

Cada publicación de [GitHub Releases](https://github.com/josephr0100/Blender-DLSS/releases) identifica el código fuente con su etiqueta y reúne las notas, el ZIP de Windows x64 y su suma SHA-256. / Each GitHub release uses a tag to identify its source and includes release notes, the Windows x64 ZIP, and its SHA-256 checksum.
