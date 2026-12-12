# Reproductor de música tipo Spotify (C++ / Qt)

Proyecto 1 del curso Algoritmos y Estructuras de Datos II, Instituto Tecnológico de Costa Rica.

> Respaldo sin historial de commits. El repositorio original es [Ismael473/Proyecto1AYED2Spotify](https://github.com/Ismael473/Proyecto1AYED2Spotify).

## Qué hace

- Reproduce música con `QMediaPlayer` y lee los metadatos de cada canción con TagLib.
- Carga una biblioteca de canciones, la muestra en tabla y permite activar la paginación (página siguiente y anterior).
- Muestra en pantalla el uso de memoria de la aplicación.
- Un Arduino con una matriz LED (librería LedControl) y un botón muestra el avance de la canción; se comunica por puerto serie (`QSerialPort`, clase `ArduinoController`).
- Pruebas unitarias con GoogleTest y compilación automática con GitHub Actions (`.github/workflows/main.yml`).

## Cómo compilarlo

```
cmake -B build
cmake --build build
```

Necesita Qt (Multimedia y SerialPort) y TagLib. El sketch del Arduino es `codigoArduinoController.ino`.

## Equipo

Ismael473, Randall-BL y compañeros del curso. Randall hizo:
- el controlador del Arduino y su librería;
- la paginación con barra de desplazamiento;
- la vista del uso de memoria y la carga de canciones;
- el flujo de GitHub Actions.
