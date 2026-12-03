# demo · roteiro de logística

> roteiro operacional da demonstração de 09/12 (a banca usa sozinha). só passos, checagens e planos de reserva;
> nenhuma fala. a rubrica da nota 5 pede: "o avaliador usou sozinho e viu a técnica central processar uma entrada que ele escolheu".

## 1 · arquitetura da demo (opção C decidida)

- o app roda no desktop (`uv run prova-web`, porta 8000); o Tailscale Funnel o publica em `https://arch.tail79bd44.ts.net`.
- a banca abre o link no próprio celular (sem Tailscale) e responde por voz; a entrada é a fala que ela escolhe.
- um notebook mostra `/professor` (atualiza sozinho a cada 10 s) com as respostas chegando.
- o app serve uma pergunta fixa (o fatorial, `question.py`); as perguntas do piloto não estão no app.

## 2 · antes do dia (D-1)

- [ ] desktop ligado, acordado (sem suspensão) e na tomada; WSL aberto.
- [ ] `tailscale funnel status` mostra `(Funnel on)` só durante a demo; desligar fora dela.
- [ ] teste de ponta a ponta no celular com dados móveis (Wi-Fi desligado): abrir o link, permitir o microfone, responder, ver o veredito e o seguimento.
- [ ] medir (não estimar) o tempo da 1ª resposta e do seguimento depois de o app ter subido; anotar aqui: [a medir].
- [ ] notebook: abrir `/professor` pelo link público e confirmar que as respostas aparecem.
- [ ] decidir o que o `/professor` mostra: sessões antigas de `recordings/` ficam visíveis. opção sem apagar nada: subir o app a partir de uma pasta nova (a pasta `recordings/` é relativa ao diretório atual).
- [ ] proteger o `/professor` com senha (alteração guardada em `git stash`, "teacher password protection"): decisão pendente.
- [ ] vídeo de reserva de 1 a 2 min gravado e testado; o link do deck e do vídeo vai no slot `demo` do painel (confirmar o prazo).

## 3 · roteiro de 3 minutos (ações)

| tempo | ação                                                                              |
| :---- | :-------------------------------------------------------------------------------- |
| 0:00  | a banca abre o link no celular; a pergunta e o trecho de código aparecem          |
| 0:30  | a banca grava a resposta por voz, dizendo o que escolher                          |
| 1:00  | o Whisper transcreve, a Laya julga e o veredito aparece no celular                |
| 1:30  | o Qwen faz a pergunta de seguimento; a banca responde de novo                     |
| 2:15  | no notebook, `/professor` mostra as duas respostas, o áudio e o veredito          |
| 2:45  | se a confiança da Laya for menor que 60%, a resposta aparece marcada para revisão |

os tempos são alvos; trocar pelos tempos medidos do ensaio.

## 4 · planos de reserva

- **internet ou Funnel falha:** passar o vídeo de reserva e mostrar o app pela tailnet no celular de quem estiver nela.
- **microfone bloqueado no celular da banca:** o app aceita enviar um arquivo de áudio (📎).
- **app não sobe:** vídeo de reserva.
- **desktop desligado:** vídeo de reserva (a opção B, tudo num notebook, não foi testada).

## 5 · depois da demo

- [ ] `tailscale funnel --bg off`.
- [ ] conferir o que ficou em `recordings/` e decidir o que fazer com ele (nada é apagado sem lista e aprovação).

## 6 · em aberto

- prazo do deck e do vídeo (o site dizia 02/12).
- senha no `/professor`.
- tempos medidos.
