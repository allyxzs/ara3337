# Círculos · Constructor visual · ARA 3337

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Construye círculos visualmente: perímetro, área, copias y diagonal a cualquier escala.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Construye círculos visualmente: perímetro, área, copias y diagonal a cualquier escala. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Duplicar el lado cuadruplica el área: escala con respeto.
- El perímetro crece en línea, el área en cuadrado.
- El margen cubre corte, espaciado y un error honesto.
- Dibújalo una vez en papel cuadriculado; el ojo aprende más rápido que la fórmula.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:33370> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Lado / radio** = `7.0`
- **Copias a construir** = `4.0`
- **Escala (%)** = `100.0`
- **Margen (%)** = `10.0`

Salidas:

- **Perímetro (uno)**: `43.98`
- **Área (uno)**: `153.94`
- **Área total con margen**: `677.33`
- **Diagonal**: `9.9`

```console
$ ./bin/ara3337 demo
Circles Visual Builder
{"agent": "ara3337", "name": "Circles Visual Builder", "inputs": [7.0, 4.0, 100.0, 10.0], "result": [43.98, 153.94, 677.33, 9.9]}
$ ./bin/ara3337 calculate 7.0 4.0 100.0 10.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3337","port":33370}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda lúdica de aprendizaje: las fórmulas son exactas para el modelo mostrado (pasos aritméticos, ajuste cuadrático de patrón, geometría de cuadrado/círculo), pero los patrones reales pueden romper el modelo. La probabilidad aquí es para dados, monedas y juego en clase: nunca consejo de apuestas. Verifica los resultados sorprendentes a mano; ahí está el aprendizaje.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
