# Registro de cambios

Todos los cambios relevantes de este proyecto se documentan en este archivo.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y el proyecto sigue [Versionado Semántico](https://semver.org/lang/es/).

## [0.1.0] - 2026-11-26

### Añadido

- Captura de audio del sistema por loopback WASAPI (`WasapiListener`) detrás de la interfaz `IAudioListener`.
- Análisis con FFT radix-2 y ventana de Hann (`AudioAnalyzer`) en tres bandas: graves, medios y agudos.
- Visualización en consola con barras de texto.
- Tarea de compilación para VS Code con `cl.exe`.
- `CMakeLists.txt` (C++20, sin dependencias externas).
- README, licencia MIT y este registro de cambios.

### Eliminado

- Binarios y artefactos de compilación (`.exe`, `.obj`, `.ilk`, `.pdb`) y `.vscode/settings.json` del control de versiones.

[0.1.0]: https://github.com/mrln-trrs/audio-mte/releases/tag/v0.1.0
