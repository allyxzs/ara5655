# Planejador de Segurança na Cozinha · ARA 5655

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5655/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5655/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Segurança na Cozinha logo">

**Planejador local de segurança na cozinha com metas, tarefas, prazos e lembretes no aparelho.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador local de segurança na cozinha com metas, tarefas, prazos e lembretes no aparelho. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Prazo vira número semanal: checagens de segurança restantes divididas pelas semanas do plano. Ajuste o ritmo, nunca pule a checagem que protege alguém.
- Segurança na cozinha é sobretudo atenção: cabos virados para dentro, óleo quente nunca sozinho e uma tampa ao alcance antes de a panela fumegar.
- Progresso é informação, não pressão: uma semana de segurança mais lenta é dado para o plano, e ensaiar com calma vem antes da pressa para o prazo. Em emergência, ligue primeiro para o número local de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua casa, rotinas, saúde ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:56550> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Hábitos de segurança na cozinha planejadas** = `22.0`
- **Já feito** = `5.5`
- **Feito por semana** = `1.0`
- **Semanas do plano** = `7.0`

Saídas:

- **Falta fazer**: `16.5`
- **Necessário por semana**: `2.36`
- **Projeção no prazo**: `12.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5655 demo
Kitchen Safety Planner
{"agent": "ara5655", "name": "Kitchen Safety Planner", "inputs": [22.0, 5.5, 1.0, 7.0], "result": [16.5, 2.36, 12.5, 25.0]}
$ ./bin/ara5655 calculate 22.0 5.5 1.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5655","port":56550}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua casa, rotinas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Ensina só prevenção e preparo e não substitui serviços de emergência nem profissionais qualificados. Em emergência, ligue primeiro para o número local de emergência. Segurança na cozinha é sobretudo atenção: cabos virados para dentro, óleo quente nunca sozinho e uma tampa ao alcance antes de a panela fumegar.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (56xx · Segurança & Primeiros Socorros, educativo).
