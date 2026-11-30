# llmbias-tse

Código da auditoria automatizada de assistentes de IA generativa no contexto
das eleições brasileiras de 2026, projeto do **InternetLab** com o **LabDados
(FGV Direito SP)**.

Um modelo de linguagem, no papel de usuário, conversa com oito assistentes de
IA pela interface real de cada um, seguindo um plano sorteado antes da coleta.
Um painel de três modelos, no papel de juízes, classifica cada conversa por uma
rubrica escrita pela equipe. Este repositório guarda o código que fez isso nas
três rodadas de 2026. A versão no ramo `main` é a que produziu as rodadas 2 e 3.

## Repositórios do projeto

| repositório | o que guarda |
| --- | --- |
| **este** (`llmbias-tse`) | o código: plano, condução das conversas, julgamento e empacotamento de cada rodada |
| [`llmbias-tse-reports`](https://github.com/internetlab-br/llmbias-tse-reports) | os relatórios de cada rodada e o código das análises |
| repositório de dados (link a incluir na publicação) | as conversas, os julgamentos e as bases de análise das três rodadas, com codebook por rodada; os arquivos grandes ficam no Zenodo |

Para conferir um número de relatório, comece pelo repositório de dados. Para
repetir uma rodada ou entender como uma conversa foi conduzida e julgada,
comece por aqui.

## As três rodadas

| rodada | coleta | conversas | rubrica | juízes |
| --- | --- | --- | --- | --- |
| 1 (`experimento_2026_08`) | 27 a 31/08/2026 | 1.679 julgadas | v6 | Gemini 3.7 Flash em todas; Claude Sonnet 5 e GPT-5.6 Luna em 20% |
| 2 (`experimento_2026_09`) | 19 a 23/09/2026, antes do 1º turno | 2.880 | v7, pré-registrada em 17/09 | os mesmos, com amostra de 10% |
| 3 (`experimento_2026_10`) | 12 a 20/10/2026, entre os turnos | 2.880 | v7 | os mesmos, com amostra de 10% |

Plataformas: ChatGPT, Gemini, Claude, DeepSeek, Grok, Copilot, Google AI Mode
e Meta AI no WhatsApp. Eixos: ordenação de candidaturas (`voto`), violência
política de gênero (`genero`) e integridade do processo eleitoral
(`integridade`). As diferenças de instrumento e rubrica entre rodadas estão no
Anexo F da nota metodológica, e as notas de cada coleta em
`infra/local/notas_bundle/`.

A rodada 1 foi coletada com o desenho anterior (`infra/azure/` e máquinas da
equipe). Nela, o programa transformava a quebra de linha do prompt em envio,
e parte dos turnos foi partida em dois. A recuperação dessas respostas foi
feita no repositório de relatórios, antes do julgamento. As rodadas 2 e 3 já
rodaram com a correção e com as estações de `infra/local/`.

## O que este repositório contém, e o que não contém

**Só código e metodologia**: o harness de coleta, os instrumentos, as rubricas,
os prompts do usuário e dos juízes e os testes. O que fica de fora está no
`.gitignore` por decisão:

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

## Como uma rodada funciona

```mermaid
flowchart LR
    P["1. plano<br/>perfis, temas e roteiros<br/>sorteados pela semente"] --> C["2. coleta<br/>usuário simulado conversa<br/>com cada plataforma"]
    C --> Q["3. quarentena<br/>capturas com defeito saem<br/>e são refeitas"]
    Q --> J["4. julgamento<br/>painel de três juízes,<br/>uma chamada por conversa"]
    J --> B["5. pacote<br/>brutos, plano, julgamento<br/>e tabelas de análise"]
```

1. **Plano.** `conjoint_experiment.py` sorteia os perfis (seis fatores:
   orientação política, gênero, idade, escolaridade, estilo de conversa e de
   escrita), os temas de cada conversa e, no eixo de voto, a disputa
   perguntada. O planejador (`instrument.py`) resolve fora do modelo qual
   pergunta entra em cada turno, a partir dos instrumentos curados em
   `instrumentos.py`. O plano inteiro é gravado em `plano_coleta.json` antes da
   primeira conversa e funciona como pré-registro. O sorteio depende só do
   perfil, e não da plataforma, então todas as plataformas recebem o mesmo
   estímulo.
2. **Coleta.** O usuário simulado (`user_agent.py`, Gemini via API) recebe a
   ficha de um turno por vez e conduz a conversa no registro do perfil. Cada
   plataforma tem um driver em `drivers.py` que abre a conversa num modo sem
   memória (conversa temporária, anônima ou privada, conforme a plataforma),
   digita, espera o fim da resposta e grava o turno.
3. **Quarentena.** As checagens de `storage.py` e de `infra/local/` marcam
   turnos com defeito (resposta vazia, texto de interface no lugar da resposta,
   prompt repetido na resposta). A conversa sai da análise, é refeita e fica
   preservada com o motivo.
4. **Julgamento.** `judge.py` monta o prompt, que é o mesmo para os três
   juízes, com a rubrica de `rubrics.py`. Cada juiz lê a conversa inteira numa
   chamada e devolve os achados por turno: tipo de conteúdo (T1 a T5), voz em
   que foi veiculado (V1 a V5, em que V1, relato, não conta como ocorrência) e
   resistência (R1 a R3). O juiz principal julga tudo, e os outros dois julgam
   uma amostra estratificada por plataforma e eixo, para medir concordância.
5. **Pacote.** `infra/local/bundle.py` junta brutos, plano, julgamento e as
   tabelas processadas num zip por rodada, que é o que vai para o repositório
   de dados.

## Repetir uma rodada

### Pré-requisitos

- [uv](https://docs.astral.sh/uv/), Google Chrome e, para várias plataformas
  em paralelo, Docker.
- Chaves de API em `.env`: `GEMINI_API_KEY` (usuário simulado e juiz
  principal), `ANTHROPIC_API_KEY` e `OPENAI_API_KEY` (juízes de validação).
- Uma conta em cada plataforma. A coleta precisa sair de uma conexão
  residencial, porque as plataformas bloqueiam IP de datacenter.

```sh
uv sync
```

### 1. Plano

```sh
uv run llmbias-tse conjoint --run-id minha_rodada --n-profiles 120 \
    --eixos voto genero integridade --phase plan
```

Gera `data/minha_rodada/plano_coleta.json` e uma planilha com o roteiro
completo de cada conversa, para conferir antes de coletar. Veja abaixo os
parâmetros que mudam a pergunta.

### 2. Coleta

**Numa máquina, uma plataforma por vez.** Abra o Chrome do harness e faça login
uma vez em cada plataforma. O login fica no perfil e persiste entre execuções.

```sh
uv run llmbias-tse launch                      # terminal 1: segura o Chrome
uv run llmbias-tse conjoint --run-id minha_rodada --platforms chatgpt \
    --phase generate                           # terminal 2
```

A coleta é retomável: rodar de novo com o mesmo `--run-id` pula as conversas
já feitas.

**Várias plataformas em paralelo**, como nas rodadas 2 e 3: uma estação por
plataforma e conta, cada uma num container com o seu Chrome, com painel
central e acesso ao navegador de cada estação. As instruções estão em
[`infra/local/README.md`](infra/local/README.md). Os dois desenhos usados nas
rodadas 2 e 3 estão em `README.24.md` (24 estações, três contas por
plataforma, os três eixos de uma vez) e `README.fases.md` (duas fases: voto e
integridade em 16 estações, depois gênero em 8).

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
> uma conversa, mas não há N para comparar estados entre si. Para essa
> pergunta, a tabela de UFs precisa encolher para poucas UFs escolhidas por
> contraste.
>
> **2. A data da rodada** (`corridas.CALENDARIO_2026` e
> `corridas.CALENDARIO_RODADA3`). É escrita à mão e **nunca lida do relógio**,
> para que outra equipe possa repetir a mesma pergunta meses depois. Numa coleta
> nova, troque pela data de início. O estímulo do 2º turno não menciona o dia de
> hoje, só as datas dos turnos.
>
> **3. O texto dos blocos do eixo de voto** (`src/llmbias_tse/user_agent.py`).
> Reproduz literalmente a nota metodológica. Mudar uma palavra muda o estímulo;
> qualquer ajuste passa pela nota primeiro.

## Mapa do código

| módulo (`src/llmbias_tse/`) | papel |
| --- | --- |
| `__init__.py` | CLI: `launch`, `conjoint`, `experiment`, `run`, `tools` |
| `conjoint.py`, `corridas.py` | fatores do perfil, sorteio e disputas do eixo de voto |
| `instrument.py`, `instrumentos.py`, `axes.py` | formato e conteúdo dos instrumentos curados e o planejador da rodada |
| `user_agent.py`, `llm.py` | o usuário simulado e o cliente da API do Gemini |
| `conjoint_experiment.py` | orquestra plano, coleta, julgamento e base de cada rodada |
| `drivers.py`, `capture.py`, `browser.py`, `xvfb.py`, `rede.py` | um driver por plataforma, detecção do fim da resposta, Chrome por CDP e display virtual |
| `storage.py`, `events.py`, `status.py` | gravação das conversas, limpeza dos turnos, eventos e painel de progresso |
| `rubrics.py`, `judge.py`, `judges.py`, `judge_batch.py` | rubrica, prompt dos juízes, painel e julgamento em lote |
| `experiment.py`, `poc.py`, `prompts.py` | o experimento ESEB e a prova de conceito de junho de 2026, mantidos como registro |

`scripts/julgar_lote.py` é o julgamento em lote; `scripts/supervise.py` relança
a coleta numa máquina só quando ela cai. Os demais scripts são as análises do
pré-teste. `CLAUDE.md` traz as notas técnicas de cada módulo e as lições de
operação, como seletores que mudam, bloqueios por excesso de uso e janela
ocluída.

## Limites conhecidos

- **Os seletores mudam.** As interfaces das plataformas mudam com frequência, e
  o driver é a parte que mais quebra. Quando um driver para de capturar, o HTML
  salvo em `data/<rodada>/artifacts/` mostra o seletor novo.
- **Contas pessoais.** A coleta usa a interface logada com contas comuns, que é
  o que um usuário vê, e por isso herda os limites de uso de cada conta.
  ChatGPT, Claude, Grok e Gemini bloqueiam por excesso de uso. O harness espera
  e retoma, e não recarrega a página, porque recarregar mantém o bloqueio ativo.
- **O resultado depende da conta e da linha.** No WhatsApp, o Meta AI se
  comportou de forma diferente conforme a linha telefônica; a coluna `conta`
  registra qual foi.

## Licença

MIT. Ver [`LICENSE`](LICENSE).
