# 📜 Histórico do projeto · Raquetes e Raquetadas

Registro do que foi feito neste projeto: o que foi pedido, o que foi decidido e como
cada mudança foi verificada. O projeto é desenvolvido em conversa com o **Claude (IA da
Anthropic)**, com o autor dirigindo as decisões. Horários no fuso de Manaus.

**Como manter:** cada alteração nova ganha uma entrada no fim da linha do tempo.

**Antes deste repositório:** o jogo nasceu como **Pong Family Champ**. Toda a história
até o fim do período de teste (do primeiro pedido até a premiação da campeã, Fabiana)
está em [`wendel-git/pong-family-champ` → HISTORICO.md](https://github.com/wendel-git/pong-family-champ/blob/main/HISTORICO.md).
Aquele projeto fica guardado como estava.

---

## 📍 Estado atual

| Item | Situação |
|---|---|
| Jogo | https://raquetes-e-raquetadas.vercel.app (público, sem login) |
| Código | GitHub `wendel-git/raquetes-e-raquetadas`, branch `main` |
| Publicação | Vercel, projeto `raquetes-e-raquetadas` (time NeuraLab). Cada envio para a `main` publica sozinho |
| Banco | Supabase, projeto `raquetes-e-raquetadas` (São Paulo), separado do banco do Pong Family Champ |
| Modo | **Modo livre**: nenhum campeonato programado |

---

## 🗓 Linha do tempo

### Fase 1 · Novo nome e modo livre (30/11, ~22h)
**Pedido do autor:**
- republicar o jogo como **"Raquetes e Raquetadas"**;
- deixar o jogo **livre** até que ele programe um novo campeonato com o novo nome;
- criar outro repositório se fosse preciso;
- manter a premiação e os registros do Pong Family Champ como estavam.

**Decisões:**
- **Projeto separado em tudo:** repositório, site e banco novos. Assim o campeonato
  antigo e a página da campeã ficam intactos, e o novo começa do zero.
- **O link antigo continua no ar**, com o mesmo jogo e a página da campeã. O autor tinha
  acabado de mandá-lo para os amigos.
- **Nova regra de modo livre:** sem datas de campeonato, todas as partidas são gravadas
  e nenhuma conta para campeonato, sem limite diário. No Pong Family Champ, "sem datas"
  significava o contrário (contava todo dia), por isso a regra foi trocada aqui.
- **Nome do campeonato configurável** (`championship_name`), para o próximo campeonato
  aparecer com o nome escolhido pelo autor.

**Feito pelo autor:** criou o repositório no GitHub (as ferramentas da IA não podem
criar repositórios).

**Feito pela IA:**
- projeto Supabase `raquetes-e-raquetadas`, criado no plano gratuito;
- banco com as regras do campeonato mais o modo livre (`supabase/schema.sql`);
- jogo apontando para o banco novo, mostrando "Modo livre" na tela inicial, no placar e
  durante a partida, e escondendo os rótulos de categoria enquanto não há campeonato;
- novo projeto na Vercel (`raquetes-e-raquetadas`), ligado ao repositório e publicado a
  partir da pasta `web/`. A primeira publicação saiu como prévia; um envio para a `main`
  gerou a publicação oficial no link público.

**Verificação:**
- 36 cenários simulados, 10 deles novos para o modo livre: tela inicial, rótulos,
  ausência de limite diário, ranking sem mudar e telas de fim de partida;
- banco real, com os testes desfeitos no fim: no modo livre, 7 partidas de Médio
  seguidas foram aceitas sem contar; com campeonato programado, a partida contou e
  entrou no ranking.

**Erro da IA pego no teste:** a primeira tentativa do teste com campeonato usou a data
do servidor (UTC, já 01/12) em vez da de Manaus (30/11), e a partida "não contou". Era
erro do teste, não do jogo; refeito com a data de Manaus, passou.

### Fase 2 · Fluidez do jogo (30/11, ~22h15)
**Pedido do autor:** "melhore a fluidez do jogo".

**O que a IA achou no código:**
- a física andava no ritmo de cada quadro da tela: se um quadro atrasava, a bola dava
  um salto ou ficava em câmera lenta, e o jogo variava conforme a tela (60 Hz, 144 Hz);
- ao trocar de direção rápido (soltar ↓ ainda segurando ↑), a raquete parava;
- se a tecla fosse solta com o foco no campo de nome, ou a janela perdesse o foco, a
  raquete podia continuar andando sozinha;
- em velocidade alta a bola parecia "pular" pela tela.

**Feito pela IA:**
- **física em passo fixo**, 120 vezes por segundo, com o desenho interpolado entre dois
  passos: o movimento é igual em qualquer tela e um engasgo de até 0,25 s é recuperado
  sem câmera lenta;
- **teclas seguradas em ordem**: vale a última apertada; soltar uma não para a raquete
  se a outra continua apertada; no 2 Jogadores, cada um controla a sua sem interferir;
- **rastro discreto da bola**, que ajuda o olho a acompanhar quando ela acelera;
- **pausa automática** ao trocar de aba ou de janela, soltando as teclas;
- canvas configurado para desenhar com menos atraso (`alpha:false`, `desynchronized`).
- Regras, velocidades, dificuldades e placar **não mudaram**.

**Verificação:**
- 50 cenários simulados (os 36 anteriores e 14 novos de fluidez), todos passando. Os
  novos incluem a mesma posição da bola em 60 Hz, 144 Hz e com um engasgo de 200 ms, a
  troca rápida de direção, as duas raquetes ao mesmo tempo e a pausa automática;
- jogo aberto num navegador real (Chromium): 60 quadros por segundo, sem erros, rastro
  visível atrás da bola.

---

## ⏭ Pendências

- Programar o novo campeonato quando o autor decidir o nome e as datas.
- Ideias herdadas do teste anterior: controle por toque (celular), ajuste do Difícil e
  validação de nomes.
