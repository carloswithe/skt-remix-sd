# Storm King's Thunder: Remix em Shadowdark

Módulo de mesa para Foundry VTT: a aventura *Storm King's Thunder* reorganizada com a estrutura do *Alexandrian Remix*, a pirâmide dos gigantes do deserto, seis arcos de dragão e cem mapas para a Fronteira Selvagem, adaptada para o **Shadowdark RPG**, em português do Brasil.

> **Uso privado.** O pacote contém mapas e tokens oficiais. Não torne este repositório público, não adicione colaboradores e não compartilhe o zip.

| Item | Valor |
|---|---|
| ID do módulo | `skt-remix-sd` |
| Foundry VTT | v14 (referência 14.371) |
| Sistema | Shadowdark RPG (`shadowdark`, de Muttley) 4.1.2 |
| Mesa | 4 jogadores, níveis 1 a 10 |
| Estado atual | Versão 0.8.0: módulo completo, compêndio de 200 itens mágicos, Sessão 0 de Sir Isteval, a emissária do Culto do Dragão, os Laços da Estrada, 606 NPCs de Faerûn, 217 vistas dos lugares e 800 dádivas, validado, aguardando teste na mesa |

Este repositório guarda só o manifesto e as releases. O módulo D&D da mesma aventura é o `skt-remix-ptbr`.

## Instalação

No Foundry, em **Módulos de complemento > Instalar módulo**, cole no campo *URL do manifesto*:

```
https://github.com/carloswithe/skt-remix-sd/releases/latest/download/module.json
```

O manifesto aponta o download para o `module.zip` da mesma release. Atenção: este repositório está público no GitHub e o zip contém mapas e tokens oficiais, que não devem ser redistribuídos.

**Alternativa manual (The Forge):** baixe o `module.zip` na [página de releases](https://github.com/carloswithe/skt-remix-sd/releases) e envie em **My Foundry > Summon Import Wizard**.

Depois, num mundo **Shadowdark**, ative o módulo em **Manage Modules**.

## O que muda em relação ao módulo D&D

Mesmas cenas, mapas, tokens e journals, com fichas e itens do Shadowdark (314 atores e 34 itens), CDs convertidas, tabelas de ação de covil (T-11), teste de encontro (T-12 e macro M-06), journals `JSD` com as regras do Shadowdark e uma página "Shadowdark" no topo dos journals que mudam. Os compêndios ficam na pasta **Storm King's Thunder (Shadowdark)** e só o Mestre os vê.

**Compêndio de itens mágicos (0.2.0).** 200 itens novos (50 de gigantes, 50 de dragões e 100 de Faerûn) no pacote *SKT: Itens Mágicos (200)*, cada um com arte própria, efeitos ativos de bônus (armas, escudos, armaduras e conjuração), pergaminhos e varinhas ligados às magias do sistema e rolagens e testes clicáveis na descrição. Vêm junto 24 tabelas de sorteio no pacote *SKT: Tabelas de Itens Mágicos* (raridade por nível, por raridade e por tema) e o journal `JSD.I` (regras de equilíbrio, uso na campanha e índice por ato).

**Sessão 0 e a emissária (0.3.0).** No Ato 0: o journal `JSD.S0` (o chamado de Sir Isteval, com quatro artes), a ficha de Sir Isteval, o Medalhão do sol e o handout `H-S1`. No Ato 1: a emissária do Culto do Dragão substitui os orcs Ear Seekers (página nova no `J1.3`, cena S1-01 atualizada, fichas de Ysolde, Fuligem e da Cria de Pedra Dracônica).

**Só o Mestre vê (0.3.1).** Nenhum journal, item, nota de mapa ou outro material tem permissão para jogadores. Para entregar uma carta ou imagem na mesa, use **Mostrar aos Jogadores**.

**Laços da Estrada (0.4.0).** No Ato 0: o journal `JSD.L` (regra de criação de vínculos entre os personagens), as tabelas `T-13` a `T-15` (1d20: a relação, a peculiaridade e o momento que marcou) e um aviso na Parte 4 do `JSD.S0`. Reimportar o Ato 0 num mundo que já o usa sobrescreve o que veio dele, inclusive o Painel de Relógios: anote os relógios antes.

**NPCs de Faerûn (0.5.2).** Pacote *SKT: NPCs de Faerûn* com 206 atores do Shadowdark em 15 pastas (por região e papel na campanha). Cada ficha tem notas com quem é, aparência, tramas, região e uso na mesa, ajuste de nível onde o NPC difere da ficha base e token ligado ao ator. Os 6 NPCs autorais ficam na pasta "Personagens autorais". Todos têm retrato e token redondo: 198 com arte nova e os 8 icônicos (Bruenor, Jarlaxle, Volo, Xanathar, Elminster, Drizzt, Jaheira e Minsc) com arte fornecida por mim. O que ficou em dúvida está marcado `(conferir)`.

**Vistas dos lugares (0.6.0).** Pacote *SKT: Vistas dos Lugares* com 217 vistas em 4:3, cada uma com a página de imagem e a página "Para ler" (só do Mestre), mais o índice `JSD.V` e a macro M-09 "Mostrar vista", que mostra só a imagem aos jogadores.

**NPCs de Faerûn, pacotes 2 e 3 (0.8.0).** O pacote *SKT: NPCs de Faerûn* passa para 606 atores, com 400 NPCs novos em 17 pastas novas (e mais 2 em Daggerford). Mesmo formato dos anteriores: ficha em Shadowdark, notas de mesa, ajuste de nível e token redondo ligado ao ator. 376 têm retrato e token pintados; os outros 24 (personagens icônicos) usam ícone até eu colocar a arte. Ajustes de ficha: Catti-brie com arco longo, Wulfgar com martelo de guerra, Hlam e Rosie Beestinger desarmados, todos `(conferir)`. A descrição do módulo ganhou o aviso de conteúdo de fãs não oficial da Wizards of the Coast.

**Dádivas (0.7.0).** Pacote *SKT: Dádivas (800)*, com 800 dádivas de dragões (10 subgrupos), gigantes (6) e Faerûn (4), todas com arte própria, em 83 pastas (grupo, subgrupo e Tier). São itens do tipo Dádiva (Boon) do sistema: bênçãos, juramentos e segredos aparecem cada um na seção certa da ficha quando você arrasta a dádiva para o personagem. O pacote *SKT: Tabelas de Dádivas* traz 60 tabelas (d20 no Tier 1, d12 no Tier 2, d8 no Tier 3) que ligam à dádiva e à arte. O journal `JSD.D`, no Ato 0, traz as regras de uso, o equilíbrio por Tier, os doadores e os links das tabelas. Os efeitos ficam só na descrição (nenhum efeito ativo). Em 120 dádivas as magias citadas são links para o compêndio do sistema.

**Configurações do mundo.** Em **Configurações > Shadowdark**, ligue o rastreio de fontes de luz, o tempo real e a pausa com o jogo (journal `JSD.0`, página "Configurações do mundo").

**Macros.** M-01 relógios, M-02 viagem com teste de encontro, M-03 pista entregue, M-04 versão do lorde (n6, n8, n10), M-05 retirada do dragão, M-06 teste de encontro, M-07 Coração de Ammet, M-08 Dentes semeados.

## Estado

Nada foi aberto no Foundry ainda: trate a primeira abertura de cada ato como teste. O que foi escolha do módulo ou ficou em dúvida está marcado `(conferir)`.

## Créditos e licença

*Storm King's Thunder* e *Dungeons & Dragons* são da Wizards of the Coast. *Shadowdark RPG* é da The Arcane Library. *The Desert Giant's Plan* é de James Introcaso. A estrutura de pistas se inspira em *The Alexandrian Remix*, de Justin Alexander. Este projeto não é oficial, não tem licença de distribuição e existe só para a mesa do autor.
