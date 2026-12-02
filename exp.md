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
- as limitações do §4.2 valem para esta tabela.
