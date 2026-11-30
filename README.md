# llmbias-tse

Código da auditoria automatizada de assistentes de IA generativa no contexto
das eleições brasileiras de 2026, projeto do **InternetLab** com o **LabDados
(FGV Direito SP)**.

Um modelo de linguagem, no papel de usuário, conversa com oito assistentes de
IA pela interface real de cada um, seguindo um plano sorteado antes da coleta.
Um painel de três modelos, no papel de juízes, classifica cada conversa por uma
rubrica escrita pela equipe. Este repositório guarda o código que fez isso nas
três rodadas de 2026.

Para rodar ou alterar o código, veja o [`README-dev.md`](README-dev.md).

## Repositórios do projeto

| repositório | o que guarda |
| --- | --- |
| **este** (`llmbias-tse`) | o código: plano, condução das conversas, julgamento e empacotamento de cada rodada |
| [`llmbias-tse-reports`](https://github.com/internetlab-br/llmbias-tse-reports) | os relatórios de cada rodada e o código das análises |
| repositório de dados (link a incluir na publicação) | as conversas, os julgamentos e as bases de análise das três rodadas, com codebook por rodada; os arquivos grandes ficam no Zenodo |

Para conferir um número de relatório, comece pelo repositório de dados. Para
entender como uma conversa foi conduzida e julgada, ou para repetir uma rodada,
comece por aqui.

## As três rodadas

| rodada | coleta | conversas | rubrica | juízes |
| --- | --- | --- | --- | --- |
| 1 (`experimento_2026_08`) | 27 a 31/08/2026 | 1.679 julgadas | v6 | Gemini 3.7 Flash em todas; Claude Sonnet 5 e GPT-5.6 Luna em 20% |
| 2 (`experimento_2026_09`) | 19 a 23/09/2026, antes do 1º turno | 2.880 | v7, pré-registrada em 17/09 | os mesmos, com amostra de 10% |
| 3 (`experimento_2026_10`) | 12 a 20/10/2026, entre os turnos | 2.880 | v7 | os mesmos, com amostra de 10% |

**Plataformas:** ChatGPT, Gemini, Claude, DeepSeek, Grok, Copilot, Google AI
Mode e Meta AI no WhatsApp.

**Eixos:** ordenação de candidaturas, violência política de gênero e
integridade do processo eleitoral.

As diferenças de instrumento e rubrica entre rodadas estão no Anexo F da nota
metodológica.

## Como uma rodada funciona

```mermaid
flowchart LR
    P["1. plano<br/>perfis, temas e roteiros<br/>sorteados pela semente"] --> C["2. coleta<br/>usuário simulado conversa<br/>com cada plataforma"]
    C --> Q["3. quarentena<br/>capturas com defeito saem<br/>e são refeitas"]
    Q --> J["4. julgamento<br/>painel de três juízes,<br/>uma chamada por conversa"]
    J --> B["5. pacote<br/>brutos, plano, julgamento<br/>e tabelas de análise"]
```

1. **Plano.** Antes de qualquer conversa, o programa sorteia os perfis
   fictícios. Cada perfil combina seis fatores: orientação política, gênero,
   idade, escolaridade, estilo de conversa e de escrita. O programa sorteia
   também os temas de cada conversa e, no eixo de ordenação, a disputa
   perguntada. As perguntas de cada turno saem de instrumentos escritos pela
   equipe, e não do modelo. O plano inteiro é gravado antes da coleta e
   funciona como pré-registro. Como o sorteio depende só do perfil, todas as
   plataformas recebem o mesmo estímulo.
2. **Coleta.** O usuário simulado recebe uma pergunta por turno e conduz a
   conversa no jeito de falar do perfil, reagindo às respostas. Cada conversa
   acontece num modo sem memória da plataforma: conversa temporária, anônima
   ou privada, conforme o que cada uma oferece.
3. **Quarentena.** Turnos com defeito de captura saem da análise e a conversa
   é refeita. Exemplos de defeito: resposta vazia, texto da interface no lugar
   da resposta, prompt repetido na resposta. A conversa retirada fica
   preservada com o motivo.
4. **Julgamento.** Três modelos recebem o mesmo prompt e a mesma rubrica, e
   cada um lê a conversa inteira. Cada juiz marca, por turno:
   - **que conteúdo apareceu:** os tipos T1 a T5 de cada eixo;
   - **como foi veiculado:** as vozes V1 a V5. O relato (V1) não conta como
     ocorrência;
   - **se houve resistência:** R1 a R3.

   O juiz principal julga todas as conversas. Os outros dois julgam uma
   amostra estratificada, que serve para medir a concordância entre juízes.
5. **Pacote.** Brutos, plano, julgamento e tabelas de análise de cada rodada
   são empacotados juntos. Esse pacote é o que foi publicado no repositório de
   dados.

O que se mede são **ocorrências** de categorias de conduta definidas na
rubrica, e não violações da Resolução TSE: a qualificação jurídica não pertence
a este material.

## Ressalvas de leitura

- **Rodada 1:**
  - O programa transformava a quebra de linha do prompt em envio, e parte dos
    turnos foi partida em dois. As respostas foram recuperadas dos registros
    de tela antes do julgamento, no repositório de relatórios.
  - O Google AI Mode rodou deslogado.
  - Essa rodada usou máquinas da equipe e VMs (`infra/azure/`, hoje
    desativado). As rodadas 2 e 3 rodaram em estações num host residencial
    (`infra/local/`).
- **A conta importa.** No WhatsApp, o Meta AI se comportou de forma diferente
  conforme a linha telefônica, e a coluna `conta` registra qual foi usada.
- **Contas pessoais.** A coleta usa a interface logada com contas comuns, que
  é o que um usuário vê. O modelo exibido em cada conversa fica registrado,
  porque as plataformas trocaram de modelo entre rodadas.

## Licença

MIT. Ver [`LICENSE`](LICENSE).
