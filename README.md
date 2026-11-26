# audio-mte

Analizador de audio de consola para Windows que captura el sonido del sistema por loopback WASAPI y muestra la energía de graves, medios y agudos en tiempo real.

![Estado](https://img.shields.io/badge/estado-experimental-orange)
![Licencia](https://img.shields.io/badge/licencia-MIT-blue)
![C++](https://img.shields.io/badge/C%2B%2B-20-00599C)
![Plataforma](https://img.shields.io/badge/plataforma-Windows-0078D6)

## Estado del proyecto

**Experimental.** Es un ejercicio de arquitectura modular (captura de audio separada del análisis). Funciona, pero tiene limitaciones conocidas de precisión que se detallan más abajo.

## Características

- Captura del audio que suena en el dispositivo de salida por defecto (modo loopback de WASAPI, sin micrófono).
- FFT radix-2 propia (2048 muestras por bloque) con ventana de Hann.
- Energía por banda: graves (20–150 Hz), medios (150–4000 Hz) y agudos (4000–20000 Hz).
- Salida en consola: tres barras de texto que se redibujan en la misma línea.
- Interfaz `IAudioListener` para poder sustituir la fuente de audio sin tocar el análisis.

## Stack

| Componente | Versión |
|---|---|
| Lenguaje | C++20 (CMake) / estándar por defecto de MSVC (tarea de VS Code) |
| Audio | WASAPI (`mmdeviceapi.h`, `audioclient.h`) |
| Bibliotecas del sistema | `Ole32.lib`, `User32.lib` |
| Dependencias externas | Ninguna |

## Requisitos

- Windows 10 u 11.
- Visual Studio 2019 o posterior (o Build Tools) con la carga de trabajo «Desarrollo para el escritorio con C++».
- CMake 3.20 o posterior (opcional, solo para la compilación con CMake).

## Instalación y compilación

### Con `cl.exe` (consola de desarrollador)

Desde «Developer Command Prompt for VS», en la raíz del repositorio:

```bat
cl /std:c++20 /EHsc /utf-8 /nologo /Fo:bin\ /Fe:bin\main.exe ^
   src\main.cpp ^
   src\modules\audio_listener\WasapiListener.cpp ^
   src\modules\audio_analyzer\AudioAnalyzer.cpp ^
   Ole32.lib User32.lib
```

La carpeta `bin/` se conserva en el repositorio (con `.gitkeep`) porque `cl.exe` no crea la carpeta de salida.

### Con VS Code

Abra VS Code desde la consola de desarrollador y ejecute la tarea de compilación por defecto (`Ctrl+Shift+B`, «Construir Audio MTE»). Genera `bin\main.exe`.

### Con CMake

```bat
cmake -S . -B build
cmake --build build --config Release
```

El ejecutable queda en `build\Release\audio_mte.exe`.

## Uso

1. Reproduzca cualquier audio en el equipo (música, vídeo).
2. Ejecute `bin\main.exe` (o `build\Release\audio_mte.exe`).
3. La consola muestra la frecuencia de muestreo del dispositivo y las barras `BASS`, `MID` y `HIGH`.
4. Cierre con `Ctrl+C`.

La ganancia visual es fija (`GAIN = 5000` en `src/main.cpp`); ajústela si las barras quedan siempre vacías o siempre llenas.

## Estructura del proyecto

```
src/
  main.cpp                         Bucle principal y dibujo de barras
  modules/
    audio_listener/
      IAudioListener.h             Interfaz de fuente de audio
      WasapiListener.h/.cpp        Captura loopback con WASAPI
    audio_analyzer/
      AudioAnalyzer.h/.cpp         Buffer, ventana de Hann, FFT y bandas
bin/                               Salida de la compilación con cl.exe
.vscode/tasks.json                 Tarea de compilación para VS Code
CMakeLists.txt                     Compilación con CMake
```

## Limitaciones conocidas

- El audio estéreo intercalado (L, R, L, R…) se pasa a la FFT como si fuera mono; no se promedian los canales, lo que deforma las bandas.
- Se asume formato float de 32 bits sin comprobar el `SubFormat` de `WAVEFORMATEXTENSIBLE`.
- La FFT es recursiva y reserva memoria en cada nivel; los bloques no se solapan.
- La banda de agudos no se acota a la frecuencia de Nyquist cuando la frecuencia de muestreo es baja.
- Ganancia fija y sin escala en dB.
- El bucle principal es infinito y no hay salida ordenada: `listener.Stop()` no llega a ejecutarse; se usa `Sleep(1)` como espera.
- Gestión COM con macro `SAFE_RELEASE` propia en lugar de `ComPtr`.
- Solo Windows; el `CMakeLists.txt` se detiene con un error en otros sistemas.

## Autor

Marlon Torres Espinoza ([@mrln-trrs](https://github.com/mrln-trrs)).

## Licencia

Distribuido bajo la licencia MIT. Consulte [LICENSE](LICENSE).
