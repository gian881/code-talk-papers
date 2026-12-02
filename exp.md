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

[a fazer: tabela colada como saiu do script, depois do piloto]
