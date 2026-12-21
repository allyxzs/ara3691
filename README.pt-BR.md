# Cartografia e desenho de mapas · Calculadora de escala e distância · ARA 3691

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Converte medidas de mapa para folhas de mapa: distância e área reais a partir da escala que você digita.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Converte medidas de mapa para folhas de mapa: distância e área reais a partir da escala que você digita. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Escala é proporção: 1:50000 significa 1 cm no papel = 500 m no terreno.
- Área escala com o quadrado: dobre o denominador, quadruplique a área real por cm2.
- Meça ao longo da rota com barbante ou curvímetro; régua reta corta curvas.
- Mapa impresso pode encolher ou esticar: confira a barra de escala impressa antes de medir.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:36910> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Distância no mapa (cm)** = `8.0`
- **Denominador da escala (1:x, digite x)** = `25000.0`
- **Área no mapa (cm2)** = `40.0`
- **Folhas** = `1.0`

Saídas:

- **Distância real (km)**: `2.0`
- **Metros por cm de mapa**: `250.0`
- **Área real (km2)**: `2.5`
- **Área total, todas as folhas (km2)**: `2.5`

```console
$ ./bin/ara3691 demo
Cartography & Map Making Scale & Distance Calculator
{"agent": "ara3691", "name": "Cartography & Map Making Scale & Distance Calculator", "inputs": [8.0, 25000.0, 40.0, 1.0], "result": [2.0, 250.0, 2.5, 2.5]}
$ ./bin/ara3691 calculate 8.0 25000.0 40.0 1.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3691","port":36910}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não navegação: este agente não tem mapa externo, GPS nem dados ao vivo - cada distância, escala, deslocamento e declinação é um número que você digita do seu mapa ou plano. A matemática de rota, rumo e esforço é exata para o modelo declarado (deslocamentos locais planos, esforço tipo Naismith), mas terreno real, clima, interdições e sua condição decidem o dia. Leve sempre mapa e bússola reais e confira fontes oficiais antes de ir.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (36xx · Maps, Territories & Orientation).
