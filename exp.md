# exp · Gian Santos

> folha do experimento do Code Talk (antes "prova do meu código"). hipótese e limiar são commitados **antes do piloto**;
> o link do commit é a prova. tudo aqui vem de decisões já tomadas, nada foi medido ainda.

## 0 · o que o teste mede

pergunta: o juiz de respostas concorda com o professor?
é pré-condição da ideia. **não mede retenção de conhecimento** (isso é o TCC).

## 1 · hipótese e limiar (fixados antes do piloto)

- métrica: kappa de Cohen (κ) entre cada juiz e o rótulo humano, com IC 95%.
- limiar: **κ ≥ 0,41** (concordância moderada; Landis e Koch, 1977, _Biometrics_ 33(1):159–174).
- leitura: IC 95% todo acima de 0,41 = passou; todo abaixo = caiu; cruzando 0,41 = inconclusivo.
- rótulos: certo / parcial / errado.

## 2 · desenho

### 2.1 · juízes comparados

| juiz               | o que é                                              |
| :----------------- | :--------------------------------------------------- |
| Laya (local)       | classificador zero-shot, sem fine-tuning; é o do app |
| Qwen3-8B como juiz | o "LLM puro" que o professor pediu; local (Ollama)   |
| palavras-chave     | o jeito de hoje (baseline)                           |

Jev (nuvem) fora: sem orçamento. Laya ajustada (fine-tuning): só depois do piloto, com divisão separada, se sobrar tempo.

### 2.2 · dados (40 respostas)

- 16 existentes: 12 sintéticas (`experiments/labeled_answers.json`) + 4 gravações reais.
- 24 novas, gravadas pelo aluno: 12 de Estrutura Condicional e 12 de Vetores (listas).
- trecho de código, pergunta e gabarito gerados pelo Qwen3-8B e revisados pelo aluno.
- rótulo: aluno e professor; reportar também a concordância entre os dois. [a fazer: confirmar com o professor]

### 2.3 · limitações declaradas

- o aluno grava sabendo o rótulo esperado.
- 40 respostas dão IC largo; pode sair inconclusivo.
- parte dos dados é sintética (não conta como participante).
- turma de 40 alunos de IP1 é a escala do produto, não do teste.

## 3 · competidor

Ipeirotis e Rizakos (2026), arXiv 2603.18221, _Communications of the ACM_ v.69 n.11: prova oral por voz, nota por conselho de 3 LLMs, 36 e 37 alunos; α de Krippendorff 0,83/0,95 **entre os LLMs**; correção de US$ 0,29–0,96 por prova. não mediu concordância com o professor, que é o que este teste mede.

## 4 · resultados

piloto rodado em 02/12/2026 com `experiments/run_pilot_judges.py` (repositório `prova-do-meu-codigo`); tabela colada como saiu.
n = 24 respostas, rótulo humano do aluno: 10 certas, 5 parciais, 9 erradas.

| juiz     | acerto | kappa | IC 95%      | veredito (limiar 0,41) |
| :------- | -----: | ----: | :---------- | :--------------------- |
| Laya     |  13/24 |  0.27 | 0.06 a 0.53 | inconclusivo           |
| Qwen3-8B |  21/24 |  0.81 | 0.58 a 1.00 | passou                 |

o juiz de palavras-chave não foi rodado (o critério dele não foi definido).

### 4.1 · desvios do plano (§2.2)

o plano previa 40 respostas (16 existentes + 24 gravadas por voz). o piloto usou só as 24 sintéticas em texto, sem o Whisper, por falta de tempo. hipótese, métrica e limiar (§1) não mudaram.

### 4.2 · o que este resultado não mostra

- as 24 respostas são texto sintético escrito por um LLM (Claude Sonnet 5.5) que conhecia o gabarito; não é voz de aluno, e não conta como participante.
- o rótulo é só do aluno; o professor ainda não rotulou, então não há concordância entre humanos.
- o Qwen3-8B é da mesma família do modelo que gerou as perguntas; isso pode favorecê-lo.
- só 5 respostas parciais; o IC do kappa é largo.
- 3 rótulos do aluno diferem do rótulo pretendido por quem escreveu (`cond-05`, `vet-05` e `vet-06`).
- mede concordância com o rótulo humano, não retenção de conhecimento.

## 5 · mudança de métrica depois do piloto

**esta seção é posterior ao piloto.** o §1 (κ de Cohen, limiar 0,41) foi fixado antes e continua no histórico; a mudança abaixo foi feita depois de os resultados do §4 existirem.

- métrica nova: α de Krippendorff (nominal), com IC 95% por bootstrap (2000 reamostragens, semente 0).
- motivo da mudança: o artigo da NYU (§3) reporta o α, e o κ e o α são métricas diferentes; passar a usar o α deixa os números na mesma métrica.
- limiar novo: **α ≥ 0,800**, escolhido depois de ver os resultados do §4. motivo (do aluno): 0.8 seguindo Krippendorff (2004, p. 241), que estabelece esse valor como referência para considerar os dados suficientemente confiáveis. observação: os cortes de Krippendorff são para confiabilidade entre codificadores em análise de conteúdo; aqui comparam um juiz de LLM com um humano.
- regra de leitura, a mesma do §1: IC 95% todo acima do limiar = passou; todo abaixo = caiu; cruzando = inconclusivo.

script: `experiments/pilot_alpha.py` (repositório `prova-do-meu-codigo`); tabela colada como saiu, n = 24.

| par                          |    α | IC 95%       | veredito (limiar 0,800) |
| :--------------------------- | ---: | :----------- | :---------------------- |
| humano × Laya                | 0.18 | -0.21 a 0.52 | caiu                    |
| humano × Qwen3-8B            | 0.81 | 0.57 a 1.00  | inconclusivo            |
| Laya × Qwen3-8B (par da NYU) | 0.09 | -0.26 a 0.42 | caiu                    |

leitura:

- com o α e o limiar 0,800, o Qwen3-8B deixa de "passar" e fica inconclusivo; com o κ e o limiar 0,41 (§4), passava. o ponto (0,81) é o mesmo nas duas métricas; muda o limiar e a regra do IC.
- o α contra o humano fica próximo do κ (§4): Laya 0,18 contra 0,27; Qwen 0,81 contra 0,81.
- a última linha é o par comparável ao da NYU (LLM contra LLM): 0,09 contra 0,83 e 0,95 deles. a NYU usou 3 LLMs; aqui são 2 modelos locais pequenos, um deles sem ajuste. não é comparação entre sistemas equivalentes.
- o α da NYU é **ordinal**, na nota geral de 0 a 20, depois da deliberação entre os LLMs (Tabela 7 do artigo); o α desta tabela é **nominal**, em 3 rótulos. as duas contas não são idênticas.
- as limitações do §4.2 valem para esta tabela.

## 6 · perguntas compostas no seguimento (análise posterior ao piloto)

**esta seção é posterior ao piloto e usa dados que já existiam** (testes de seguimento do `prova-do-meu-codigo`, `experiments/compare_*.json`). nada foi fixado antes.

- definição da NYU (seção 4 do artigo): "um turno empilhado junta duas ou mais perguntas separadas num único turno do agente". o artigo não diz quem ou o que classificou os turnos.
- números da NYU: 31,2% dos turnos de pergunta (191 de 612) caíram para 10,9% (122 de 1.115); turnos com 3 ou mais perguntas, de 2,9% para 0,3%. a queda veio depois de um "validador programático de turno" que pede ao modelo para reemitir uma só pergunta; o artigo não separa esse efeito das outras correções.
- critério aqui: turno com 2 ou mais `?` conta como pergunta composta (aproximação). os 8 turnos sinalizados e os 12 do Qwen3-8B com o prompt v6 foram lidos à mão: os 8 são mesmo empilhados e nenhum do Qwen v6 junta duas.

| modelo                         | prompt |   n | 2 ou mais perguntas | 3 ou mais |
| :----------------------------- | :----- | --: | ------------------: | --------: |
| Qwen3-8B (local)               | v2     |  19 |              0 (0%) |         0 |
| Qwen3-8B (local)               | v5     |  21 |              0 (0%) |         0 |
| Qwen3-8B (local)               | v6     |  12 |              0 (0%) |         0 |
| Nemotron 3.5 Lightning (nuvem) | v6     |  24 |             5 (21%) |         2 |
| LFM 1,7B (nuvem)               | v6     |  10 |             3 (30%) |         0 |

9 linhas sem pergunta (erro 429 e similares) ficaram fora da contagem.

### 6.1 · o que isto não mostra

- as amostras são pequenas e de uma só pergunta (o fatorial), com 4 áudios; não se comparam em tamanho aos 612 e 1.115 turnos da NYU.
- o formato é diferente: a NYU mede turnos de um agente de voz numa conversa de vários turnos; aqui há uma única pergunta de seguimento.
- contar `?` não pega duas perguntas ligadas por "e" dentro de um único `?`.
- o critério da NYU para classificar um turno não é conhecido.

## 7 · segundo teste: respostas de alunos reais (regra fixada antes de rodar)

**esta regra é escrita antes de os juízes rodarem nesta base.** o aluno viu a distribuição das notas (§7.2) antes de escolher o corte; isso fica declarado.

### 7.1 · base e hipótese

- base: Mohler, Bunescu e Mihalcea (2011), respostas de alunos de uma disciplina de estruturas de dados (Universidade do Norte do Texas), em inglês; cópia `nkazi/MohlerASAG` (Hugging Face), configuração `cleaned`, partição `open_ended`; licença declarada na página: cc-by-4.0 (a conferir antes de redistribuir).
- 2.273 respostas, 79 perguntas, nota de 0 a 5 (média de 2 avaliadores humanos, em múltiplos de 0,5).
- hipótese: o juiz concorda com os avaliadores humanos em respostas de alunos reais.
- métrica e limiar: os mesmos do §5, α de Krippendorff nominal com IC 95% por bootstrap (2000 reamostragens, semente 0), **α ≥ 0,800**; passou, caiu e inconclusivo pela mesma regra do IC.
- juízes: Laya (checkpoint multilíngue do app) e Qwen3-8B, **sem mudar o prompt nem os critérios do piloto** (`run_pilot_judges.py`).

### 7.2 · cortes e amostra (decididos pelo aluno)

| rótulo  | nota média | respostas na base |
| :------ | :--------- | ----------------: |
| errado  | até 2,0    |               171 |
| parcial | 2,5 a 4,5  |               981 |
| certo   | só 5,0     |             1.121 |

- distribuição vista antes da escolha: metade das respostas tem nota 5,0; poucas são erradas.
- amostra equilibrada: 171 de cada classe (todas as erradas), 513 no total, sorteada com semente 0 sobre os ids em ordem; impressão digital da lista de ids (SHA-256 dos ids ordenados, 16 primeiros caracteres): `765ac718907c99a6`.
- os marcadores `<STOP>` dos textos são removidos antes de julgar.
- motivo da escolha do corte (do aluno): as notas de corte foram decididas tentando balancear a base de dados.

### 7.3 · script e resultado

script: `experiments/run_mohler_judges.py` (repositório `code-talk`), rodado com `uv run python experiments/run_mohler_judges.py <mohler_cleaned_oe.json>`.

[a fazer: tabela colada como saiu, depois de rodar]

### 7.4 · limitações previstas

- idioma e domínio diferentes do produto: inglês, estruturas de dados, não explicação de código Python em português; não há voz.
- o rótulo vem de uma nota numérica convertida por um corte escolhido pelo aluno, depois de ver a distribuição.
- a amostra é equilibrada, então não reflete a proporção da base (metade das respostas é nota 5,0).
- o Qwen3-8B foi testado antes com o mesmo prompt no piloto (§4); o prompt não foi ajustado para esta base.
- mede concordância com os avaliadores humanos, não retenção de conhecimento.
