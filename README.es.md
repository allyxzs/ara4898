# Guía de Vestuario de Época · ARA 4898

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4898/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4898/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Vestuario de Época logo">

**Guía interactiva de vestuario de época con orientación educativa, mitos y verdades y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de vestuario de época con orientación educativa, mitos y verdades y preguntas frecuentes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Enseña el primer paso cosible, no toda la prenda: quien llega aprende terminando una costura bien hecha, con la guía abierta junto a la máquina.
- La silueta de época vive en la estructura interna: construye corsé, miriñaque o relleno primero, investiga una década a fondo y etiqueta lo documentado frente a lo inventado.
- El progreso es información, no presión: una semana de costura más lenta es un dato para el plan, y el descanso de manos y ojos va antes que la prisa por la prueba.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu armario, tus medidas corporales o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:48980> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Temas por aprender (proyectos de vestuario de época)** = `30.0`
- **Temas ya cubiertos** = `7.5`
- **Temas por semana** = `1.0`
- **Semanas de estudio** = `10.0`

Salidas:

- **Temas restantes**: `22.5`
- **Necesario por semana**: `2.25`
- **Proyección de cubiertos**: `17.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4898 demo
Period Costume Guide
{"agent": "ara4898", "name": "Period Costume Guide", "inputs": [30.0, 7.5, 1.0, 10.0], "result": [22.5, 2.25, 17.5, 25.0]}
$ ./bin/ara4898 calculate 30.0 7.5 1.0 10.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4898","port":48980}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu armario y tus medidas corporales nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo, y las medidas corporales quedan solo en este dispositivo. Respeta los derechos de patrones y diseños; usa patrones comerciales bajo su licencia. La silueta de época vive en la estructura interna: construye corsé, miriñaque o relleno primero, investiga una década a fondo y etiqueta lo documentado frente a lo inventado.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (48xx · Moda, Textil y Vestuario).
