# Cartografía y dibujo de mapas · Calculadora de escala y distancia · ARA 3691

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Convierte medidas de mapa para hojas de mapa: distancia y área reales desde la escala que escribes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Convierte medidas de mapa para hojas de mapa: distancia y área reales desde la escala que escribes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- La escala es una proporción: 1:50000 significa 1 cm en papel = 500 m en el terreno.
- El área escala con el cuadrado: duplica el denominador y cuadruplica el área real por cm2.
- Mide a lo largo de la ruta con cuerda o curvimetro; la regla recta corta curvas.
- Un mapa impreso puede encoger o estirarse: revisa la barra de escala impresa antes de medir.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:36910> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Distancia en el mapa (cm)** = `8.0`
- **Denominador de escala (1:x, escribe x)** = `25000.0`
- **Área en el mapa (cm2)** = `40.0`
- **Hojas** = `1.0`

Salidas:

- **Distancia real (km)**: `2.0`
- **Metros por cm de mapa**: `250.0`
- **Área real (km2)**: `2.5`
- **Área total, todas las hojas (km2)**: `2.5`

```console
$ ./bin/ara3691 demo
Cartography & Map Making Scale & Distance Calculator
{"agent": "ara3691", "name": "Cartography & Map Making Scale & Distance Calculator", "inputs": [8.0, 25000.0, 40.0, 1.0], "result": [2.0, 250.0, 2.5, 2.5]}
$ ./bin/ara3691 calculate 8.0 25000.0 40.0 1.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3691","port":36910}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no navegación: este agente no tiene mapa externo, GPS ni datos en vivo: cada distancia, escala, desplazamiento y declinación es un número que escribes de tu mapa o plan. La matemática de ruta, rumbo y esfuerzo es exacta para el modelo declarado (desplazamientos locales planos, esfuerzo tipo Naismith), pero el terreno real, el clima, los cierres y tu condición deciden el día. Lleva siempre mapa y brújula reales y revisa fuentes oficiales antes de ir.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (36xx · Maps, Territories & Orientation).
