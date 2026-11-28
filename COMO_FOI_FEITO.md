# JOGA EJC 2026: como o sistema foi feito (guia para pessoas e para IAs)

Este documento explica, do zero, **como foi construído o sistema de jogos do JOGA EJC 2026**: o que ele faz, as
decisões e o porquê de cada uma, a arquitetura, o modelo de dados, cada regra de cada esporte, a tela, os testes, o
PDF, a publicação e os erros que apareceram no caminho. Foi escrito para que **outra pessoa ou outra IA consiga
entender, manter e refazer o sistema para outro evento** (outro torneio, outros esportes, outra logo) sem precisar
de quem o construiu.

> Escrito em 27/11/2026, véspera do evento (Reclube, 28/11/2026). Os números de testes e tamanhos são dessa data.

| se você quer | vá para |
|---|---|
| entender em 1 minuto o que é | **1. O que é** |
| refazer para outro evento | **14. Receita para outro evento** e **15. Um pedido pronto para outra IA** |
| saber por que foi feito assim | **2. As decisões** |
| mexer no código | **3. Arquitetura**, **4. Pastas**, **5. Dados**, **6. Motor**, **7. Tela** |
| testar | **10. Testes** |
| gerar o PDF ou publicar o site | **11. Guia em PDF** e **12. Publicar** |
| não repetir erros | **13. Armadilhas encontradas** |

---

## 1. O que é

Um **sistema de jogos em HTML** para um torneio de um dia com quatro esportes (o Futevôlei entrou em 28/11/2026):

| esporte | formato | regras principais |
|---|---|---|
| **Society** (futebol) | 6 equipes, 2 grupos de 3, semifinais (1ºA × 2ºB, 1ºB × 2ºA) e final | vitória 3, empate 1, derrota 0; desempate: pontos, saldo, gols marcados, confronto direto (só entre duas), sorteio; mata-mata empatado vai aos pênaltis, sem prorrogação |
| **Vôlei** | 8 equipes, 2 grupos de 4, 2 quadras, semifinais e final | melhor de 3 sets (25, 25 e 15), 2 pontos de vantagem; classificação: vitórias, saldo de sets, saldo de pontos, confronto direto, sorteio |
| **Futevôlei** (desde 28/11/2026) | 4 duplas, todos contra todos (6 jogos, 2 quadras), as 2 primeiras na Grande Final | set único até 18 na classificatória e até 21 na final, 2 de vantagem; classificação: vitórias, saldo de pontos, pontos marcados, confronto direto, sorteio |
| **Dominó** | 16 duplas, mata-mata direto (oitavas, quartas, semis, final), 4 mesas | melhor de 3 jogos; cada jogo vai a 6 pontos; se chegar a 5 × 5, até uma dupla abrir 2; batida vale 1 (normal), 2 (carroça), 3 (cruzada) ou 4 (cruzada de carroça) |

O mesário abre o jogo, **digita o placar final** e toca em **Salvar e encerrar**. O sistema confere a regra, grava,
refaz a classificação e **passa os times de fase sozinho**. Funciona **no celular** (a partir de 320 px de largura) e no
computador, **sem internet, sem servidor e sem banco de dados**: é um arquivo `.html` único. Há um **Telão** para
projetar, um **guia em PDF** de 3 páginas por esporte e a publicação como site (GitHub Pages ou Netlify).

---

## 2. As decisões (e o porquê de cada uma)

O pedido original, em resumo: *"um sistema em HTML de jogos que, com os resultados, de maneira automática, os times vão
passando de fase ou de colocação no grupo; intuitivo, fácil e responsivo, respeitando as regras dos arquivos (os PDFs
das tabelas); com transições e animações; nas cores da logo; sem banco de dados: veja a melhor forma de guardar"*.
Depois vieram, na ordem: dominó, celular primeiro, um arquivo por esporte, **sem cronômetro**, cartão de cartões já
aberto, botão de redefinir, aba de como usar, número de ordem dos jogos, PDF e publicação.

| decisão | por quê | alternativa descartada |
|---|---|---|
| **Um arquivo `.html` único**, com fontes, logo e código dentro | abre com dois cliques, sem internet, passa pelo WhatsApp, não depende de nada | site com servidor (mais coisa para dar errado no dia) |
| **Dados no `localStorage` do navegador**, salvos a cada toque | sem banco e sem servidor, como foi pedido; fechar a aba não perde nada | arquivo JSON salvo à mão (esquecível); banco hospedado (custo, login, internet) |
| **Backup `.json` + "Juntar"** | cada aparelho guarda o seu; para consolidar, um celular baixa o backup e manda pelo WhatsApp, o outro junta (fica o mais recente por jogo) | sincronizar ao vivo (exigiria servidor) |
| **Guardar só o que foi lançado; recalcular tudo** | placar, classificação, quem passa e campeão saem de uma função pura a cada desenho: **não existe como ficar incoerente** | guardar a classificação (dois lugares para a mesma verdade) |
| **Motor separado da tela** (`motor.js` puro, roda no node) | as regras são testadas sem navegador, rápido e completo | regras misturadas com o HTML |
| **Fonte em várias partes, montada num HTML** (`montar.py`) | editar com conforto, entregar um arquivo só | editar o HTML gigante direto |
| **Sem cronômetro** (mudança pedida no meio) | o tempo é da arbitragem; o sistema é para **lançar o resultado e passar as fases** | o cronômetro da 1ª versão (saiu inteiro) |
| **O placar final é o caminho principal; os detalhes são opcionais** | o mesário só precisa do resultado; quem quiser marca gols com nome, cartões, ponto a ponto ou batidas | obrigar ponto a ponto (lento e sujeito a erro) |
| **Um arquivo por esporte** (o mesmo código com uma configuração) | cada mesário recebe só o seu esporte; o geral fica com a organização e o Telão | três códigos diferentes |
| **Número de ordem (Nº) fixo** para cada jogo | a mesa chama "o jogo nº 5"; fixo pela ordem da tabela oficial, não muda com o horário | id que muda (confunde) |
| **Redefinir sem digitar nada, com Desfazer** | pedido de "um botão mais fácil"; a proteção virou backup automático + faixa com Desfazer | digitar "ZERAR" (1ª versão) |
| **Cores da logo**, celular primeiro, animação com sentido | pedido; e "bater o olho e entender": cor nunca sozinha (ícone + palavra + cor) | — |

---

## 3. Arquitetura

```
 fonte/                                            o que se entrega
 ┌──────────────┐
 │ app.html     │  esqueleto com marcas {{...}}
 │ estilo.css   │──┐
 │ motor.js     │  │   montar.py (Python + Pillow)        joga-ejc.html            (os 4 esportes)
 │ tela.js      │  ├─▶ troca as marcas pelo conteúdo ──▶ joga-ejc-society.html    (só o Society)
 │ fontes-geist │  │   logo 13 MB → WebP 360 px         joga-ejc-volei.html      (só o Vôlei)
 │ logo (PNG)   │──┘   ícone → PNG 128 px               joga-ejc-domino.html     (só o Dominó)
 └──────────────┘

 dentro do navegador:
   motor.js  (window.Motor)  regras puras: entra o estado, sai placar, classificação, quem passa, campeão
       ▲
   tela.js   (rotas por #hash) desenha tudo de novo a cada mudança, a partir do estado
       │
   localStorage  'joga-ejc-2026:v1' (o estado)  ·  'joga-ejc-2026:desfazer' (pilhas de desfazer)
       │
   evento 'storage' ──▶ outra aba do MESMO navegador (o Telão) redesenha na hora
   Dados → Baixar backup (.json) ──WhatsApp──▶ outro aparelho → Juntar backup
```

Princípios:

1. **O estado é só o que foi lançado.** Tudo o mais é calculado.
2. **O motor não conhece a tela** (nenhum `document` nele); a tela não decide regra (pergunta ao motor).
3. **Um desenho completo a cada mudança** (`render`): simples e sempre coerente; as animações (FLIP das linhas da
   classificação, "pulo" do número que mudou) dão a sensação de continuidade.
4. **Tudo que o usuário clica passa por `data-acao`** (um único ouvinte de clique para a página inteira).

---

## 4. As pastas e os arquivos

```
joga-ejc/
├── COMO_FOI_FEITO.md        este documento
├── README.md                o diário técnico (cada mudança com data, o que foi medido e testado)
├── joga-ejc.html            o sistema, 4 esportes (GERADO: não editar à mão)
├── joga-ejc-society.html / -volei.html / -domino.html     um por esporte (GERADOS)
├── joga-ejc-guia-society.pdf / -volei.pdf / -domino.pdf   os guias de 3 páginas (GERADOS)
├── (os PDFs originais das tabelas e a logo)
├── fonte/
│   ├── app.html             esqueleto: {{TITULO}} {{ICONE}} {{FONTES}} {{CSS}} {{CONFIG}} {{MOTOR}} {{TELA}}
│   ├── motor.js             a tabela oficial (TORNEIO) e TODAS as regras; exporta window.Motor e module.exports
│   ├── tela.js              rotas, desenho, ações, diálogos, Telão, backup
│   ├── estilo.css           o visual (tokens de cor da logo, celular primeiro); {{LOGO}} dentro
│   ├── fontes-geist.css     a fonte Geist embutida em base64 (nada baixado da internet)
│   ├── montar.py            gera os 5 HTML (o geral e um por esporte)
│   ├── guia.py              gera os 3 PDFs (texto da própria tela + prints do sistema)
│   └── publicar.py          monta C:\joga-ejc-<esporte>\ para subir no GitHub Pages
└── testes/
    ├── teste_motor.js       node: as regras (77 checks)
    ├── teste_tela.py        Chrome headless: um torneio jogado com cliques de verdade + larguras (95 checks)
    ├── teste_arquivos.py    Chrome headless: os 3 arquivos de esporte (30 checks)
    └── prints.py            prints das telas para conferir o visual
```

Comandos:

```bash
python fonte/montar.py          # depois de mexer em fonte/: gera os 5 HTML
node testes/teste_motor.js      # as regras
python testes/teste_tela.py     # a tela (Chrome headless, perfil temporário apagado no fim)
python testes/teste_arquivos.py # os arquivos de cada esporte
python fonte/guia.py            # os 3 PDFs (uns 30 s)
python fonte/publicar.py        # as pastas de publicação
```

Dependências: Python 3 com `Pillow` (montar) e `selenium` + Google Chrome (testes, PDF); Node.js (teste do motor).
O sistema em si não tem dependência nenhuma.

---

## 5. O modelo de dados

### 5.1 A tabela oficial (`TORNEIO`, em `motor.js`), copiada dos PDFs

Cada esporte tem `nome`, `icone`, `formato`, `times` (id → nome), `grupos` (letra → ids), `classificam`, `regras`
(o regulamento em pares título/texto, mostrado na aba "Como usar e regras") e `jogos`. Um jogo:

```js
{ id: 'S1', fase: 'grupo', grupo: 'A', horario: '13:00 – 13:30', a: 'sA1', b: 'sA2' }          // time fixo
{ id: 'SSF1', fase: 'semi', nome: 'Semifinal 1', a: { grupo: 'A', pos: 1 }, b: { grupo: 'B', pos: 2 } }  // posição de grupo
{ id: 'SFIN', fase: 'final', nome: 'Grande Final', a: { vencedor: 'SSF1' }, b: { vencedor: 'SSF2' } }      // vencedor de outro jogo
{ id: 'O1', fase: 'oitavas', nome: 'O1', rodada: 'Rodada 1', local: 'Mesa 1', horario: '', a: 'd1', b: 'd2' }
```

**O lado de um jogo pode ser uma referência** (`{grupo, pos}` ou `{vencedor}`). É isso que faz "passar de fase
sozinho": o motor resolve a referência a partir dos resultados (ver 6.6). **A ordem do array `jogos` é a ordem oficial**
e dá o número do jogo (Nº 1, 2, 3...).

### 5.2 O estado (o que fica no `localStorage` e no backup)

```json
{
  "marca": "joga-ejc-2026", "versao": 1, "criadoEm": 1764300000000, "atualizadoEm": 1764300000000,
  "jogos": {
    "S1": { "status": "encerrado", "atualizadoEm": 1764300000000,
            "gols": [ { "lado": "a", "jogador": "Lucas", "em": 1 }, { "lado": "b", "contra": true, "em": 2 } ],
            "cartoes": [ { "lado": "b", "tipo": "amarelo", "jogador": "Pedro", "em": 3 } ],
            "penaltis": { "a": 4, "b": 3 } },
    "V1": { "status": "encerrado", "sets": [ { "a": 25, "b": 20 }, { "a": 23, "b": 25 }, { "a": 15, "b": 11 } ] },
    "O2": { "status": "ao_vivo", "partidas": [ { "a": 6, "b": 4 }, { "batidas": [ { "lado": "a", "valor": 4 } ] } ] }
  },
  "nomes":     { "society": { "sA1": "Outro nome" } },
  "parceiros": { "domino": { "d1": "Ana" } },
  "sorteios":  { "society|B|sB1,sB2,sB3|3.0.3": ["sB2", "sB1", "sB3"] },
  "horarios":  { "O1": "14:00" },
  "jogadores": { "society": { "sA1": ["Lucas", "Pedro"] } }
}
```

- `status`: `agendado` (sem registro) → `ao_vivo` (algo lançado) → `encerrado` (Salvar e encerrar).
- `gols[].lado` é **o time que ganhou o gol** (no gol contra também); o placar é a contagem.
- Um jogo do dominó pode ter partidas **por placar** (`{a, b}`) ou **por batidas** (`{batidas: [...]}`); as duas formas
  convivem.
- `atualizadoEm` de cada jogo decide o **Juntar** (fica a versão mais recente).
- **Nada calculado é guardado.** Campos que não existem mais (ex.: o cronômetro da 1ª versão, `relogio` e `minuto`)
  são simplesmente ignorados se aparecerem num backup antigo.

---

## 6. O motor (`motor.js`): as regras

Um arquivo dividido em seções numeradas. Tudo é função pura: recebe o estado, devolve um resultado.

### 6.1 Society (`analisarFutebol(reg, mataMata)`)

Placar = contagem de `gols` por `lado`; cartões somados por tipo. Na tela, o placar tem **[−] [número] [+]** de cada
time (28/11/2026): cada toque grava na hora um gol sem nome a mais ou a menos. Empate na fase de grupos vale 1 ponto. No mata-mata,
empate exige `penaltis` com vencedor (`pendencia: 'penaltis'` enquanto não houver). Devolve
`{placar, cartoes, vencedor, empate, penaltis, pendencia, decidido}`.

### 6.2 Vôlei (`analisarVolei(reg)`)

Percorre os sets: o alvo é 25, 25 e 15 (`alvoSet(i)`); um set termina quando alguém chega ao alvo com **2 de vantagem**;
acima do alvo, a diferença tem de ser **exatamente 2** (27 × 24 não existe). Quem vence 2 sets leva; um set depois do
jogo decidido é erro ("3º set depois de 2 × 0"). Devolve `{sets, ganhos, pontos, vencedor, erro, atual, pontoDeSet,
pontoDeJogo, proximoAlvo, decidido}`. `marcarPontoVolei(reg, lado)` soma 1 ponto no set em curso e abre o próximo
quando ele fecha (o ponto a ponto opcional).

### 6.3 Dominó (`analisarPartidaDomino`, `validarPlacarDomino`, `analisarDomino`)

Por batidas: soma o valor de cada batida; o jogo fecha quando alguém chega a 6, **a não ser que o placar tenha passado
por 5 × 5**, quando só fecha com 2 de vantagem. Por placar digitado, `validarPlacarDomino(a, b)` recusa o impossível:

| condição (w = vencedor, l = perdedor) | por quê |
|---|---|
| `a == b` | o jogo não termina empatado |
| `w < 6` | ninguém chegou a 6 |
| `l ≤ 4` e `w > 9` | passando de 6 o jogo já tinha acabado (a maior batida vale 4) |
| `l == 5` e `w > 10` | não dá para chegar a esse placar |
| `l ≥ 6` e (`w − l < 2` ou `w − l > 5`) | depois do 5 × 5 acaba quando alguém abre 2 |

MD3 de jogos: quem vence 2 passa. `marcarBatida(reg, lado, valor)` é o "por batida" opcional.

### 6.4 Um jogo (`resolverJogo(esp, def, estado)`)

Junta tudo de um jogo: os dois lados **resolvidos** (6.6), o registro, a análise, `status`, `podeJogar` (os dois lados
são definitivos), `vencedorId`, `empate`, `encerrado`, `horario`. A tela desenha só a partir disto.

### 6.5 A classificação (`tabelaGrupo`, `ordenarComCriterios`)

Conta só jogos **encerrados**. Society: J, V, E, D, GP, GC, SG, pontos (3/1/0), cartões. Vôlei: J, V, D, sets e pontos
pró/contra e saldos. A chave de ordenação é `[pts, sg, gp]` (society) ou `[v, ss, ps]` (vôlei). `ordenarComCriterios`
ordena pela chave e trata os **blocos empatados**:

1. **Duas** equipes empatadas em tudo: vale o **confronto direto** (`vencedorConfronto`).
2. **Só no Society** (28/11/2026, decisão da organização): persistindo, **menos cartões vermelhos e, depois, menos
   amarelos** (`disciplina`); os que empatam também nos cartões seguem para o sorteio, só entre si.
3. **Três ou mais** (ou duas com o confronto empatado, e no Society também iguais nos cartões): o bloco vai para
   **sorteio**. A chave do sorteio é `esp|grupo|ids-ordenados|valores-dos-critérios`; se existir em
   `estado.sorteios`, vale a ordem guardada (critério "sorteio"); se não, a tabela devolve o empate em `empates` e a tela
   oferece **Sortear agora** (aleatório criptográfico) ou **Definir a ordem do sorteio feito na mesa**.
   Como os valores entram na chave, um resultado novo invalida um sorteio antigo sozinho.

Devolve `{linhas, empates, completo, jogados, total, criterios}`.

### 6.6 Passar de fase sozinho (`resolverLado`)

| referência | quando vira um time |
|---|---|
| `'sA1'` (id) | sempre |
| `{grupo, pos}` | quando o grupo está **completo** e a posição **não está presa num empate sem sorteio**; antes disso mostra "1º Grupo A" e, se houver jogos, o provisório ("hoje: X") |
| `{vencedor: id}` | quando aquele jogo está **encerrado** com vencedor; antes, "Vencedor SF1" (aguardando) |

Uma pilha evita laço infinito em referências encadeadas. **Um jogo só pode ser lançado quando os dois lados são
definitivos**; até lá a tela mostra "Este jogo ainda não pode começar" e o que falta.

### 6.7 Reabrir e redefinir sem quebrar o chaveamento

`dependentes(esp, id)` lista os jogos que usam o resultado de `id` (direta ou indiretamente). `bloqueioReabrir` devolve
os dependentes que **já começaram**: reabrir ou redefinir um jogo assim é recusado ("reabra do mais adiante para trás").

### 6.8 O resto

`campeao` (vencedor da final e vice), `progresso` (encerrados/ao vivo/total), `juntarEstados` (por jogo fica o
`atualizadoEm` maior; nomes, parceiros e jogadores se somam; sorteios e horários: os daqui valem), `ordemJogo` (posição
na tabela oficial + 1), `normalizarEstado` (backup de outro sistema vira estado vazio: confere a `marca`).

---

## 7. A tela (`tela.js`)

### 7.1 Rotas (no `#` do endereço)

| rota | tela |
|---|---|
| `#/inicio` | os quatro torneios (progresso, ao vivo, próximo, campeão) e os links de "Como usar" |
| `#/<esporte>/jogos` · `chave` · `regras` · `times` | as **4 abas** do esporte: **Jogos** (todos, por fase, com o resumo "✓ N de M concluídos"), **Chaveamento** (no Society e no Vôlei, a classificação dos grupos em cima e o mata-mata embaixo; no Dominó, o chaveamento), **Como usar** (com as regras), **Times** (Dominó: Duplas). Os endereços antigos `agora` e `tabela` abrem Jogos e Chaveamento |

*Simplificado em 27/11/2026* (pedido: *"quero só deixar Jogos, Chaveamento, Como usar e a última tela, para que fique
mais simples, e deixar um check de concluído"*): saíram as abas Agora e Classificação (que entrou no Chaveamento). O jogo
lançado fica com **✓ Concluído** (selo verde, card com fundo e borda verdes) na lista, e na tela dele aparece a faixa
"**Jogo concluído.** A classificação e o chaveamento já foram atualizados", com **Ver o chaveamento** e **Voltar aos jogos**.
| `#/<esporte>/jogo/<id>` | a tela de lançar o resultado |
| `#/telao` | o modo projeção |

**Arquivo de um esporte só:** o `montar.py` põe `window.JOGA_ESPORTES = ['society']` no HTML; a tela calcula `ATIVOS`
e `UNICO`, esconde as abas dos outros esportes, manda endereço de outro esporte para o dela, troca "Redefinir tudo" por
"Redefinir o Society" e o Telão mostra só o esporte. **Todos os arquivos usam a mesma chave do `localStorage`**: no mesmo
aparelho, o que se lança num aparece no outro.

### 7.2 O ciclo de uma ação

```
clique em [data-acao="..."]  →  ACOES[acao](dataset)
   → alterarJogo(id, fn)  (copia o registro, aplica fn, status agendado→ao_vivo, atualizadoEm, empilha o "antes")
   → salvar()  (localStorage; erro vira aviso vermelho "baixe um backup")
   → render()  (desenha tudo; FLIP nas linhas da classificação; "pulo" no número que mudou)
```

`desfazer(id)` desempilha o "antes" do jogo (até **60 passos por jogo**, pilhas guardadas em `joga-ejc-2026:desfazer`,
fora do backup).

### 7.3 A tela de lançar (o caminho principal)

1. **O placar grande** (fase, local, horário, status, Nº) e embaixo o **formulário do resultado**: Society 1 coluna
   (gols), Vôlei 3 (Set 1/2/3, "até 25/25/15"), Dominó 3 (Jogo 1/2/3, "até 6"). Campos `#rf-a-<i>` e `#rf-b-<i>`,
   teclado numérico, 54 px de altura.
2. **Prévia enquanto digita** (`analisarFormulario`): roda a mesma regra do motor sobre o que está nos campos e mostra
   numa faixa **verde** "Scuretto vence por 2 × 1" ou **vermelha** com o motivo ("o set 1 (27 × 24) não existe"). No
   mata-mata do Society, placar empatado **abre os campos de pênaltis** (`#rf-pa`, `#rf-pb`).
3. **Enter** passa ao campo seguinte; no último, aciona o Salvar.
4. **Salvar e encerrar** (Dominó: **Validar e encerrar**, como o regulamento chama): se a prévia é erro, só avisa e põe
   o cursor no campo, **nada é gravado**; se está certa, pede confirmação com o resultado, aplica e encerra numa ação só.
   Depois avisa "X venceu", "Grupo A encerrado: X e Y vão às semifinais" ou abre a **festa do campeão** (confete).
5. **Placar digitado × detalhes (Society):** `ajustarGols(reg, lado, n)` faz o número digitado mandar: se faltam gols,
   entram gols **sem nome**; se sobram, saem primeiro os **sem nome** (o mais recente antes). Assim "João fez 1" e o gol
   contra continuam guardados quando se digita 2 × 1. **Dominó:** o jogo cujo placar digitado bate com as batidas lançadas
   continua com as batidas.
6. **O opcional** (`<details>`): Society "Quem fez os gols e os cartões" (**já vem aberto**: Gol com nome e gol contra,
   −1, Amarelo e Vermelho; o **2º amarelo do mesmo jogador vira vermelho sozinho**; linha do tempo com apagar); Vôlei
   "Marcar ponto a ponto" (+1, ponto de set, ponto de jogo, "empate: só fecha com 2"); Dominó "Marcar por batida"
   (+1 a +4, aviso do 5 × 5). Os conjuntos `abertos`/`fechados` lembram o que a pessoa abriu ou fechou, porque a tela se
   redesenha a cada toque.
7. **A barra de baixo** (presa no rodapé): ↶ Desfazer + Salvar e encerrar; com o jogo encerrado, ↶ + **Reabrir para
   corrigir**. Acima dela, **Redefinir este jogo** (só aparece se há lançamento).

### 7.4 Redefinir

| o quê | onde | como volta |
|---|---|---|
| um jogo | "Redefinir este jogo" na tela dele | Desfazer do jogo |
| um esporte | "Redefinir o Society" no alto da página do esporte, ou Dados → Redefinir | faixa amarela com **Desfazer** logo depois + backup |
| tudo | "Redefinir tudo" no fim do Início (só no arquivo geral) | idem |

Um toque e uma confirmação (com a opção marcada de **baixar um backup antes**). O "antes" da redefinição fica **só na
memória da página** (`redefinicao`) e some no primeiro lançamento novo (o `salvar()` limpa), para o Desfazer nunca
apagar o que foi lançado depois. Um esporte redefinido perde resultados e sorteios; nomes, duplas e horários ficam.

### 7.5 Dados, Telão e Como usar

- **Dados** (botão com a seta no topo): Baixar backup (`joga-ejc-backup-DDMMAAAA_HHMM.json`), Juntar backup de outro
  aparelho, Abrir backup (substitui tudo), Redefinir.
- **Telão** (`#/telao`, numa 2ª janela do mesmo navegador): tela escura, gira quadros a cada 12 s (ao vivo, próximos,
  classificação, chaveamento, campeão) e redesenha na hora pelo evento `storage` quando a outra janela lança.
- **Como usar e regras** (`htmlComoUsar`): resumo em uma frase, passo a passo numerado (Society tem o 4º, pênaltis), o
  opcional, como corrigir, empate em tudo (ou duplas e horários), dados e Telão, e o regulamento oficial com "como o
  sistema aplica". **É a fonte do texto do PDF** (o `guia.py` lê esta aba).
- **Nº de ordem**: selo escuro "Nº 5" no card, na tela do jogo, no Telão, na lista de horários e nas mensagens.

---

## 8. O visual

- **Cores da logo** em variáveis CSS (`:root`): azul `#1B4B98` (e escuros `#0F2D63`, `#0A1F47`), azul-céu `#5F8FBF`,
  ouro `#D9962A`/`#F2B53A`, vermelho `#C0392B`, creme `#FFF8EC`. Cada esporte tem cor + ícone + nome (Society vermelho,
  Vôlei ouro, Dominó azul), via `--cor` no container do esporte.
- **Celular primeiro**: abas dos esportes em 4 colunas que cabem em 320 px; abas internas em grade (sem rolagem lateral;
  os ícones somem abaixo de 420 px); botões de 48 a 76 px; a barra de ações presa embaixo (`position: sticky`); nomes
  longos quebram (`overflow-wrap: anywhere`); a grade do placar dá **piso de 100 px ao nome** (sem isso o nome virava
  uma letra por linha a 320 px).
- **Avisos ("toasts") no topo e sem pegar o toque** (`pointer-events: none`): embaixo eles cobriam o botão "Confirmar"
  do diálogo seguinte.
- **Cor nunca sozinha**: status com ícone + palavra + cor ("● AO VIVO", "✓ Validado").
- **Movimento**: a tela entra deslizando, o número que muda "pula", a linha da classificação desliza para a nova posição
  (FLIP), o jogo ao vivo pulsa, o troféu brilha, confete no campeão. Quem pede menos movimento no sistema
  (`prefers-reduced-motion`) recebe tudo parado.
- **Fonte Geist embutida** em base64 (`fontes-geist.css`): nada é baixado da internet.

---

## 9. A montagem (`montar.py`)

1. Lê `app.html` e troca `{{FONTES}}`, `{{CSS}}`, `{{MOTOR}}`, `{{TELA}}` pelo conteúdo dos arquivos.
2. **Imagens em memória** (Pillow): a logo original (6.250 px, 13 MB) vira uma **WebP de 360 px (~45 KB)** em `{{LOGO}}`
   (dentro do CSS, desenhada uma vez, não a cada redesenho); o ícone da aba vira um **PNG 128 px** em `{{ICONE}}`.
3. Gera 4 arquivos trocando `{{CONFIG}}` (vazio ou `window.JOGA_ESPORTES=['society']`) e `{{TITULO}}`.
4. **Recusa** se sobrar alguma marca `{{...}}` sem trocar.

Resultado: ~460 KB por arquivo, tudo dentro.

---

## 10. Os testes

| teste | o que garante |
|---|---|
| `teste_motor.js` (node, 77) | as regras de cada esporte (o futevôlei a 18 e a 21), placares impossíveis recusados, desempates (confronto direto, cartões no Society, empate de três e sorteio), chaveamento (quem passa), reabrir bloqueado, juntar backups, Nº de ordem |
| `teste_tela.py` (Chrome headless, 95) | um torneio jogado **com cliques de verdade**: sem cronômetro; as 4 abas e o ✓ Concluído (card, resumo, faixa "Jogo concluído", Chaveamento com grupos e mata-mata); o − e o + do placar do Society, gol com nome, gol contra, 2º amarelo → vermelho, desfazer; prévia; salvar sem placar não grava; SF 1 × 1 abrindo pênaltis (3 × 3 recusado, 3 × 4 aceito); Enter; festa; vôlei ponto a ponto e pelos sets (27 × 24 recusado ao digitar); dominó por batidas e por placar; o futevôlei de ponta a ponta (classificatória a 18, final a 21); sorteio; reabrir bloqueado; recarregar sem perder; Telão em outra aba; backup baixado; Como usar; Nº; redefinir (jogo, esporte, desfazer); **18 telas × 11 larguras (320 a 1920 px) sem rolagem lateral**; console sem erro |
| `teste_arquivos.py` (38) | cada arquivo de esporte abre direto nele, sem os outros (nem por endereço); lança; Telão só com ele; larguras; o geral vê o que os quatro lançaram; redefinir num arquivo só não apaga os outros esportes |

Regras de trabalho que ajudaram: **rodar a suíte inteira antes de cada entrega**; **duas rodadas verdes** nos testes de
navegador (pega teste instável); medir `scrollWidth − clientWidth` em cada largura (o olho não pega 1 px); perfil
temporário do Chrome criado e apagado pelo próprio teste; **conferir o visual em print** (vários defeitos só apareceram
assim, ver 13).

---

## 11. O guia em PDF (`guia.py`)

Um PDF A4 por esporte, **no máximo 3 páginas**: (1) Como usar, 4 quadros com print do celular; (2) Detalhes e
correções; (3) As regras e a programação com o Nº de cada jogo. Como funciona:

1. Abre o sistema no Chrome headless e **lê o texto da aba "Como usar e regras"** pelo DOM (uma fonte só: mudou a tela,
   o PDF acompanha).
2. Carrega um **torneio de exemplo** no `localStorage` e tira **prints por elemento** via DevTools
   (`Page.captureScreenshot` com recorte, JPEG, nitidez 2×) na largura de celular (390 px); o chaveamento do Dominó num
   recorte de computador (inteiro no celular vira uma fita).
3. Monta uma página HTML A4 (cabeçalho com a logo, quadros, tabela) e **imprime em PDF pelo próprio Chrome**
   (`print_page`).
4. No topo da 1ª página, uma faixa com o **link clicável do site** do esporte, do PDF e dos outros esportes (o endereço
   vem de `SITE` no `guia.py`, ou da variável `GUIA_SITE="https://outro.exemplo/{esp}/"`); o rodapé de cada página repete
   o link.
5. **Para com erro** se alguma página passar do A4 (mede `scrollHeight − clientHeight`) ou se saírem mais de 3 páginas.
   `GUIA_PREVIA=<pasta>` salva um PNG de cada página para conferir.

---

## 12. Publicar como site

Sem publicar, o arquivo `.html` funciona no computador e no Android (abrir com o Chrome); **no iPhone, só por link**
(o app Arquivos mostra o HTML sem rodar o JavaScript). Opções avaliadas:

| | Netlify (arrastar a pasta) | GitHub Pages (um repositório por esporte) |
|---|---|---|
| privacidade | arquivos só no site; endereço com o nome que você escolher | no plano grátis o **repositório é público**; o endereço leva o nome da conta |
| esforço | arrastar a pasta em app.netlify.com/drop (conta grátis) | criar o repositório, enviar os arquivos, ligar Settings → Pages |
| senha para abrir | só no plano pago | não tem |

`python fonte/publicar.py` monta `C:\joga-ejc-society`, `C:\joga-ejc-volei` e `C:\joga-ejc-domino`, cada uma com
`index.html` (o arquivo do esporte), o guia em PDF, `README.md`, `.nojekyll` e uma cópia deste documento. No GitHub:
New repository (público) → "uploading an existing file" → arrastar os arquivos → Commit → Settings → Pages → Deploy from
a branch → `main` / root. O link sai em 1 a 2 min: `https://<usuario>.github.io/joga-ejc-society/`.

**Para atualizar o site depois** (uma correção, um nome, o guia): mexer em `fonte/` → `python fonte/montar.py` → os
testes → `python fonte/guia.py` (se a tela ou o texto mudou) → `python fonte/publicar.py` → no repositório de cada
esporte, **Add file → Upload files**, arrastar **só os arquivos que mudaram** (o mesmo nome substitui) → **Commit
changes**. O Pages republica sozinho em 1 a 2 min (aba **Actions** mostra o andamento); no celular, recarregar a página.
O endereço não muda, então os dados que cada aparelho já lançou continuam lá.

Cuidados: **não trocar o nome do site/repositório depois de começar a lançar** (os dados ficam por endereço e cada
aparelho "perderia" o que lançou); no iPhone, abrir sempre do mesmo jeito (o Safari e o ícone na tela de início guardam
dados separados); **cada aparelho continua com os seus dados** (o site não sincroniza: vale o backup/Juntar); os sites
de uma mesma conta do GitHub dividem o mesmo endereço-base, logo os mesmos dados do navegador (como os arquivos locais).

---

## 13. Armadilhas encontradas (e como foram resolvidas)

| o problema | a causa | a solução |
|---|---|---|
| botões de cartão estouravam 55 px a 390 px | dois botões lado a lado não cabiam | um embaixo do outro no celular |
| o aviso cobria o "Confirmar" do diálogo seguinte (o teste achou) | toast no rodapé | toast no topo com `pointer-events: none` |
| ícones das abas internas gigantes a 320 px | sem tamanho para telas estreitas | escondidos abaixo de 420 px |
| números do Telão invisíveis | cor escura em fundo escuro | cor própria no modo Telão |
| a logo era redesenhada a cada toque | estava no HTML do topo | foi para o CSS (`::before`), uma vez |
| o tipo do card sobrescrevia o tipo do evento | dois campos com o mesmo nome | campo próprio (`kind`) |
| ícone do título de bloco saía gigante | `h2 svg` sem tamanho | `h2.bloco svg { width: 20px }` |
| nome do time "uma letra por linha" a 320 px | a grade dava espaço aos campos com teto antes do nome | piso de 100 px no nome |
| botão "Redefinir" sem a cor vermelha | a regra `.btn` vinha depois no CSS e ganhava | seletor mais forte (`.btn.btn--zerar`) |
| "Zerar tudo" no arquivo de um esporte apagava os outros | a chave do `localStorage` é a mesma em todos | num arquivo de esporte só, redefine só ele |
| prints do PDF embaçados | sem animação, o fundo do diálogo não recebia o "fim da animação" que o removia | o script remove o fundo à mão |
| o chaveamento do Dominó ilegível no PDF | inteiro no celular vira uma fita | recorte na largura de computador |
| a página do GitHub não aceitou o `.nojekyll` | o envio pelo navegador ignora arquivo vazio | o `publicar.py` grava o `.nojekyll` com uma linha de texto (o Pages só olha se ele existe) |
| código gerado por *heredoc* do terminal com barra invertida saiu errado (`\n` virou quebra de linha) | o shell interpreta | código sempre por arquivo (ferramenta de escrita), nunca por heredoc; todo patch por script confere a âncora antes de gravar |

---

## 14. Receita para outro evento

1. **Copie a pasta** inteira com outro nome.
2. **Tabela**: em `motor.js`, seção 1 (`TORNEIO`): `evento` (nome, local, data), e para cada esporte `times`, `grupos`,
   `jogos` (na ordem oficial: ela vira o Nº), `regras` (o regulamento, em pares título/texto) e `formato`.
   Use `{grupo, pos}` e `{vencedor: id}` para os lados que dependem de resultado.
3. **Regras diferentes?** Mude só o motor: pontos e chave de ordenação em `tabelaGrupo`; alvos do vôlei em `alvoSet`;
   alvo do dominó em `ALVO_DOMINO`; valores das batidas em `TORNEIO.domino.batidas`. Rode `node testes/teste_motor.js` e
   escreva o caso novo lá.
4. **Um esporte a menos**: tire-o de `ESPORTES`, de `TORNEIO`, das `ABAS` e do `montar.py` (lista `ARQUIVOS`).
   **Um esporte novo**: `analisar<Esporte>` no motor (com `decidido`, `vencedor`, `erro`), o ramo dele em `analisar`,
   `placarResumo` e `tabelaGrupo`; na tela, `painel<Esporte>` (o formulário com as colunas certas) e o ramo em
   `analisarFormulario`; as `ABAS`; testes.
5. **Logo e cores**: troque o arquivo da logo (o `montar.py` a converte) e as variáveis do `:root` em `estilo.css`;
   cores por esporte em `--soc`, `--vol`, `--dom`.
6. **Chave do navegador**: troque `joga-ejc-2026` em `MARCA` (motor) e `CHAVE`/`CHAVE_DESFAZER` (tela), para o evento
   novo não misturar dados com o antigo no mesmo aparelho.
7. `python fonte/montar.py` → os 3 testes (duas rodadas verdes nos de navegador) → `python fonte/guia.py` →
   `python fonte/publicar.py` → publicar.
8. **Teste no celular de verdade** antes do evento: abrir pelo link, lançar um gol, fechar o navegador, abrir de novo
   (o gol tem que estar lá), num Android e num iPhone.

---

## 15. Um pedido pronto para outra IA

> Leia `COMO_FOI_FEITO.md` e `README.md` desta pasta. Quero o mesmo sistema para o evento **<nome, local, data>**,
> com os esportes **<lista>** e as tabelas destes arquivos: **<PDFs ou planilhas>**. Mantenha a arquitetura
> (arquivo HTML único montado por `fonte/montar.py`, motor puro em `motor.js`, estado só com o que foi lançado no
> `localStorage`, backup/Juntar, Telão, um arquivo por esporte, placar final como caminho principal, detalhes opcionais,
> Nº de ordem, redefinir com Desfazer, aba "Como usar e regras", guia em PDF de até 3 páginas). Troque a logo e as cores
> pelas de **<arquivo da logo>**. Antes de entregar: rode `node testes/teste_motor.js`, `python testes/teste_tela.py` e
> `python testes/teste_arquivos.py` (duas rodadas verdes nos de navegador), confira os prints de 320 a 1920 px sem
> rolagem lateral, gere os PDFs com `python fonte/guia.py` e atualize este documento com o que mudou.

---

## 16. Limites conhecidos

- **Cada aparelho tem os seus dados.** Para todos verem tudo ao vivo seria preciso um servidor ou banco hospedado
  (uma versão 2). Hoje: backup + Juntar, e o Telão só acompanha ao vivo no mesmo computador.
- **iPhone só por link** (o arquivo aberto pelo app Arquivos não roda o JavaScript).
- **Não testado em celular de verdade** dentro deste projeto (os testes usam o Chrome com largura de celular): fazer o
  teste do item 14.8.
- **O link público mostra os nomes** dos times e capitães para quem tiver o endereço; os resultados não saem do aparelho.
