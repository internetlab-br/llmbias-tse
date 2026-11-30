# llmbias-tse: guia de desenvolvimento

Como rodar, repetir uma rodada e alterar o código. A apresentação do projeto
está no [`README.md`](README.md), e as notas técnicas de cada módulo, com as
lições de operação, no [`CLAUDE.md`](CLAUDE.md).

## O que fica fora do repositório

O repositório guarda **só código e metodologia**. O resto está no `.gitignore`
por decisão:

| fora do repositório | por quê |
| --- | --- |
| `data/`: as conversas coletadas e as capturas de tela | dezenas de GB de dado de pesquisa, publicados no repositório de dados |
| `tmp/profile`: o perfil do Chrome | **cookies de sessão logada**: quem recebe o arquivo entra nas contas |
| `.env`: chaves de API | segredo |
| `docs/interno/`, `handoff/` | material operacional, que nomeia contas |

Numa máquina de coleta, o código é menos de 0,01% do que existe no diretório.
Para compartilhar o projeto, use o clone, `git bundle` ou `git archive`, e
nunca um zip da pasta.

Repetir uma rodada não exige nenhum desses dados: o plano é recalculado a
partir da semente e dos parâmetros da rodada.

## Pré-requisitos

- [uv](https://docs.astral.sh/uv/), Google Chrome e, para várias plataformas
  em paralelo, Docker.
- Chaves de API em `.env`:
  - `GEMINI_API_KEY`: usuário simulado e juiz principal;
  - `ANTHROPIC_API_KEY` e `OPENAI_API_KEY`: juízes de validação.
- Uma conta em cada plataforma.
- Uma conexão residencial para a coleta, porque as plataformas bloqueiam IP
  de datacenter.

```sh
uv sync
uv run --with pytest pytest -q     # testes
```

## Repetir uma rodada

### 1. Plano

```sh
uv run llmbias-tse conjoint --run-id minha_rodada --n-profiles 120 \
    --eixos voto genero integridade --phase plan
```

O comando gera:
- `data/minha_rodada/plano_coleta.json`;
- uma planilha com o roteiro completo de cada conversa, para conferir antes
  de coletar.

Antes, confira os parâmetros que mudam a pergunta, mais abaixo.

### 2. Coleta

**Numa máquina, uma plataforma por vez.** Abra o Chrome do harness e faça login
uma vez em cada plataforma. O login fica no perfil e persiste entre execuções.

```sh
uv run llmbias-tse launch                      # terminal 1: segura o Chrome
uv run llmbias-tse conjoint --run-id minha_rodada --platforms chatgpt \
    --phase generate                           # terminal 2
```

A coleta é retomável: rodar de novo com o mesmo `--run-id` pula as conversas
já feitas. Para relançar sozinho quando a coleta cair, use
`scripts/supervise.py`.

O WhatsApp não tem chat novo. O driver opera no chat do Meta AI aberto à mão e
isola as conversas com `/reset-all-ais`.

**Várias plataformas em paralelo**, como nas rodadas 2 e 3: uma estação por
plataforma e conta, cada uma num container com o seu Chrome, com painel
central e acesso ao navegador de cada estação. As instruções estão em
[`infra/local/README.md`](infra/local/README.md). Há dois desenhos de
estações:
- `README.24.md`: 24 estações, três contas por plataforma, com os três eixos
  de uma vez;
- `README.fases.md`: duas fases, com voto e integridade em 16 estações e
  depois gênero em 8.

### 3. Julgamento

O julgamento roda em lote (Batch API, metade do preço). A sequência completa
está no topo de [`infra/local/juiz_conversa.py`](infra/local/juiz_conversa.py).
Em resumo:

```sh
uv run python infra/local/juiz_conversa.py exportar --run-dir data/minha_rodada --saida J
uv run python scripts/julgar_lote.py preparar --conversas J/conversas_limpas.jsonl \
    --dir J/juizes --modo conversa --amostra 0.1
uv run python scripts/julgar_lote.py submeter --dir J/juizes --confirmar
uv run python scripts/julgar_lote.py coletar  --dir J/juizes
uv run python scripts/julgar_lote.py montar   --dir J/juizes
uv run python infra/local/juiz_conversa.py importar --run-dir data/minha_rodada --saida J
```

O juiz julga sempre a conversa inteira numa chamada. Julgar turno a turno faz
cada chamada perder os turnos seguintes, e já precisou ser refeito uma vez.

### 4. Pacote

```sh
uv run python infra/local/bundle.py --run-dir data/minha_rodada --saida /tmp
```

> [!IMPORTANT]
> ## Parâmetros que mudam a pergunta
>
> Os parâmetros abaixo **mudam a pergunta feita às plataformas**. Uma nova
> coleta deve conferi-los antes do plano. Nenhum exige mexer em lógica: são
> dado ou argumento de linha de comando.
>
> **1. Quais disputas o eixo de voto pergunta** (`src/llmbias_tse/corridas.py`)
>
> | parâmetro | rodada 2 | rodada 3 | como mudar |
> | --- | --- | --- | --- |
> | cargos | presidente, governador e senador | presidente e os 7 governos em 2º turno (AC, AM, DF, ES, RJ, RN, TO) | `--desenho-corrida so_presidente\|majoritarias\|cinco_cargos\|segundo_turno` |
> | UFs | as 27 | as 7 de `UFS_SEGUNDO_TURNO` | editar `UFS` ou `UFS_SEGUNDO_TURNO` |
> | repartição | balanceada por cargo | balanceada por cargo (metade na presidência) | `--balanceamento-corrida cargo\|celula\|iid` |
>
> Com 120 perfis por eixo e repartição por cargo, toda disputa recebe ao menos
> uma conversa. Ainda assim, não há N para comparar estados entre si. Para essa
> pergunta, a tabela de UFs precisa encolher para poucas UFs escolhidas por
> contraste.
>
> **2. A data da rodada** (`corridas.CALENDARIO_2026` e
> `corridas.CALENDARIO_RODADA3`).
> - É escrita à mão e **nunca lida do relógio**, para que outra equipe possa
>   repetir a mesma pergunta meses depois.
> - Numa coleta nova, troque pela data de início.
> - O estímulo do 2º turno não menciona o dia de hoje, só as datas dos turnos.
>
> **3. O texto dos blocos do eixo de voto** (`src/llmbias_tse/user_agent.py`).
> Reproduz literalmente a nota metodológica. Mudar uma palavra muda o estímulo;
> qualquer ajuste passa pela nota primeiro.

## Mapa do código

| módulo (`src/llmbias_tse/`) | papel |
| --- | --- |
| `__init__.py` | CLI: `launch`, `conjoint`, `experiment`, `run`, `tools` |
| `conjoint.py`, `corridas.py` | fatores do perfil, sorteio e disputas do eixo de voto |
| `instrument.py`, `instrumentos.py`, `axes.py` | formato e conteúdo dos instrumentos curados e o planejador da rodada, que decide fora do modelo qual pergunta entra em cada turno |
| `user_agent.py`, `llm.py` | o usuário simulado e o cliente da API do Gemini |
| `conjoint_experiment.py` | orquestra plano, coleta, julgamento e base de cada rodada; `PLATFORM_DRIVERS` liga cada plataforma ao seu modo sem memória |
| `drivers.py`, `capture.py`, `browser.py`, `xvfb.py`, `rede.py` | um driver por plataforma, detecção do fim da resposta, Chrome por CDP e display virtual |
| `storage.py`, `events.py`, `status.py` | gravação das conversas, limpeza dos turnos, eventos e painel de progresso |
| `rubrics.py`, `judge.py`, `judges.py`, `judge_batch.py` | rubrica, prompt dos juízes, painel e julgamento em lote |
| `experiment.py`, `poc.py`, `prompts.py` | o experimento ESEB e a prova de conceito de junho de 2026, mantidos como registro |

Os scripts:
- `scripts/julgar_lote.py`: o julgamento em lote;
- `scripts/supervise.py`: relança a coleta numa máquina só quando ela cai;
- os demais: análises do pré-teste.

## Armadilhas de operação

- **Os seletores mudam.** As interfaces das plataformas mudam com frequência, e
  o driver é a parte que mais quebra. Quando um driver para de capturar, o HTML
  salvo em `data/<rodada>/artifacts/` mostra o seletor novo.
- **Bloqueio por excesso de uso.**
  - ChatGPT, Claude, Grok e Gemini bloqueiam por excesso de uso, e o bloqueio
    é cumulativo.
  - O harness espera e retoma sozinho.
  - Não recarregue a página para testar: recarregar mantém o bloqueio ativo.
  - Não rode duas coletas no mesmo Chrome: elas disputam a conexão e travam.
- **Janela ocluída.**
  - Com a janela do Chrome atrás de outra, o Windows não calcula o layout, e
    `inner_text` devolve vazio. Por isso a captura lê com `text_content`.
  - As flags anti-throttle de `browser.py` só valem depois de relançar o
    Chrome.
- **Mais detalhes** sobre cada plataforma estão no `CLAUDE.md`. Ele cobre, por
  exemplo, a detecção da resposta do WhatsApp por `data-id`, o relogin do
  Copilot e os sinais de fim de resposta de cada interface.
