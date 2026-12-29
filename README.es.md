# Cronista de Cultura en la Ciudad · ARA 6038

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6038/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6038/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Cultura en la Ciudad logo">

**Diario de eventos culturales asistidos.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Diario de eventos culturales asistidos. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Escribe el diario de la ciudad mientras está caliente: la tiendita nueva de la esquina, la línea de autobús que cambió y el arreglo que agradecerás el mes que viene.
- La cultura se esconde a la vista: museos, teatros, bibliotecas y entradas gratuitas llenan la semana si la agenda es tuya.
- El progreso es información, no presión: una semana de ciudad más lenta es un dato para el plan, y la vida real marca el ritmo antes que cualquier plazo. Para decisiones de salud o emergencia, busca un profesional calificado o servicios de emergencia.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus vecinos, tu casa o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:60380> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Eventos de la ciudad por registrar (eventos culturales)** = `78.0`
- **Ya registrados** = `19.5`
- **Registrados por semana** = `3.0`
- **Semanas de la retrospectiva** = `8.0`

Salidas:

- **Falta registrar**: `58.5`
- **Necesario por semana**: `7.31`
- **Proyección de registrados**: `43.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara6038 demo
Culture in the City Chronicler
{"agent": "ara6038", "name": "Culture in the City Chronicler", "inputs": [78.0, 19.5, 3.0, 8.0], "result": [58.5, 7.31, 43.5, 25.0]}
$ ./bin/ara6038 calculate 78.0 19.5 3.0 8.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara6038","port":60380}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus vecinos, tu casa y tus notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo y ningún dato de vecinos o de tu casa se envía a ningún lugar. No reemplaza a un profesional calificado ni a los servicios de emergencia y no da recomendación personalizada de salud o seguridad. Salud y emergencia son solo educativos: en una emergencia, llama a los servicios de emergencia. La cultura se esconde a la vista: museos, teatros, bibliotecas y entradas gratuitas llenan la semana si la agenda es tuya.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (60xx · Barrio, Ciudad y Vida Urbana).
