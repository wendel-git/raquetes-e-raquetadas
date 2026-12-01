# 🏓 Raquetes e Raquetadas

Jogo de Pong no navegador, para jogar sozinho contra o computador ou com um amigo no
mesmo teclado, com placar compartilhado.

🔗 **Jogue aqui:** https://raquetes-e-raquetadas.vercel.app

Funciona em qualquer navegador de computador, sem instalar nada.

> Este projeto continua o **Pong Family Champ**
> ([wendel-git/pong-family-champ](https://github.com/wendel-git/pong-family-champ)), cujo
> período de teste teve a Fabiana como campeã
> ([página da campeã](https://pong-family-champ.vercel.app/campea.html)). Aquele projeto
> fica guardado como estava, com a premiação e os registros dele.

---

## 🎮 Como jogar

Vence quem fizer **10 pontos** primeiro. A cada ponto a bola volta à velocidade inicial
e acelera aos poucos.

- **1 Jogador:** você contra o computador, em Fácil, Médio ou Difícil.
- **2 Jogadores:** dois no mesmo teclado, um com `W`/`S` e o outro com as setas.

Antes de cada partida aparece uma tela para digitar o nome; é esse nome que vai para o
placar.

| Tecla | Ação |
|---|---|
| `W` / `S` | Raquete da esquerda |
| `↑` / `↓` | Raquete da direita (2 jogadores) ou a sua (1 jogador) |
| `Enter` | Confirmar no menu |
| `L` | Ver o placar completo (no menu principal) |
| `P` | Pausar |
| `R` | Reiniciar a partida |
| `M` | Ligar/desligar o som |
| `Q` | Voltar ao menu |

---

## 🟦 Modo livre e 🏆 campeonato

**Agora o jogo está em modo livre:** dá para jogar à vontade, sem limite de partidas.
Todas as partidas ficam registradas, mas nenhuma conta para campeonato. A tela inicial
mostra "Modo livre", e o ranking de 2 Jogadores continua funcionando.

**Quando um campeonato for programado**, o jogo passa a aplicar as regras abaixo durante
o período, sem precisar mudar o código:

| Dificuldade | No campeonato |
|---|---|
| **Fácil** | Treino. Não conta. |
| **Médio** | **Categoria 1**, com ranking e campeão próprios. |
| **Difícil** | **Categoria 2**, com ranking e campeão próprios. |
| **2 Jogadores** | Ranking à parte, sempre ativo. |

- Até **5 partidas por dia em cada categoria**, contando vitórias e derrotas. A 6ª fica
  bloqueada até o dia seguinte (horário de Manaus).
- As vitórias se somam entre os dias pelo nome. Maiúsculas não importam.
- Desempate: fica na frente quem jogou menos partidas.
- A tela inicial mostra o nome do campeonato, o período e o top 3 de cada categoria.

**Programar um campeonato** (no SQL Editor do Supabase):

```sql
update public.pong_settings
   set championship_name = '1º Campeonato Raquetes e Raquetadas',
       start_date = '2026-12-07', end_date = '2026-12-11';
```

**Voltar ao modo livre:**

```sql
update public.pong_settings set championship_name = null, start_date = null, end_date = null;
```

---

## 🗂 O que tem neste repositório

```
raquetes-e-raquetadas/
├── web/index.html      # o jogo no navegador (é o que está publicado na Vercel)
├── pong.js             # versão para terminal (Node.js, sem dependências)
├── package.json        # atalho: npm start roda a versão de terminal
├── supabase/schema.sql # banco: partidas, rankings, regras e modo livre
├── docs/TERMINAL.md    # explicação técnica da versão de terminal
└── HISTORICO.md        # o que foi feito, decidido e testado, em ordem
```

## ⚙️ Como está montado

| Peça | Onde fica |
|---|---|
| Código | GitHub: `wendel-git/raquetes-e-raquetadas` |
| Site | Vercel: projeto `raquetes-e-raquetadas` (time NeuraLab), publicado a partir da pasta `web/` |
| Banco | Supabase: projeto `raquetes-e-raquetadas` (região São Paulo), separado do banco do Pong Family Champ |

**Atualizar o jogo:** qualquer alteração enviada (`git push`) para a branch `main`
publica uma nova versão no mesmo link, automaticamente.

**Segurança do placar:** o navegador só consegue *ler* as partidas e gravar uma partida
nova pela função `record_pong_match`, que confere os nomes, o placar (quem venceu
precisa ter feito 10 pontos), o período e o limite diário. Ninguém consegue apagar ou
editar partidas pelo site. A chave que aparece no código (`SUPABASE_ANON_KEY`) é pública
por design; quem protege os dados são as regras do banco, em
[`supabase/schema.sql`](supabase/schema.sql).

**Ver todas as partidas:** no painel do Supabase, Table Editor → `pong_matches`.

**Zerar o placar:** `truncate public.pong_matches restart identity;` no SQL Editor.

---

## 🖥️ Versão de terminal

```bash
node pong.js
```

Precisa do [Node.js](https://nodejs.org/). Esta versão é mais antiga que a web: é só
contra o computador, vai até 5 pontos e não grava placar. Detalhes em
[`docs/TERMINAL.md`](docs/TERMINAL.md).
