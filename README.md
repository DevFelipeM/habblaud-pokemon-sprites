# Pacote de sprites de Pokémon para o Habblaud

Gera o pacote de skins do [Habblaud](https://github.com/marmottajr/habblaud) com sprites de Pokémon animados: os
agentes do seu escritório passam a ser desenhados com eles, andando nas quatro direções.

O repositório traz o gerador. As imagens são baixadas da [PokeAPI/sprites](https://github.com/PokeAPI/sprites) quando
você roda o script, e ficam só na sua máquina.

## Instalar no Habblaud

```bash
# dentro da pasta do Habblaud
python3 ~/habblaud-pokemon-sprites/pokemon-sprites.py 1 4 7 25 133 \
  --only --scale 0.9 --out client/public/skins
npm run docker:up     # ou npm run build, sem Docker
```

Recarregue a página com Ctrl+Shift+R. No console do navegador aparece `[skins] pacote carregado: 16 personagem(ns)`.

Para escolher o Pokémon de cada agente: lápis ao lado do nome, na gaveta do agente, seção **Sprite do personagem**.

## Gerar o pacote

```bash
python3 pokemon-sprites.py 1 4 7 25 133 255 158 328 280 610 374 656 390 371 443 636 --only --scale 0.9
```

Os números são da Pokédex: 1 Bulbasaur, 4 Charmander, 7 Squirtle, 25 Pikachu, 133 Eevee, 255 Torchic, 158 Totodile,
328 Trapinch, 280 Ralts, 610 Axew, 374 Beldum, 656 Froakie, 390 Chimchar, 371 Bagon, 443 Gible, 636 Larvesta.

### Opções

| Opção | Para que serve |
|---|---|
| `ids...` | Números da Pokédex a gerar. |
| `--only` | Descarta os personagens que já estavam no `pack.json` (todo agente vira Pokémon). Sem ele, os novos entram somados aos antigos. |
| `--scale` | Reduz a arte já no arquivo (0.5 a 1). Padrão 1. Use 0.9 para ficar 10% menor que o original. |
| `--filter` | Filtro da redução: `box` (padrão, encaixa cada pixel na paleta original), `nearest` ou `lanczos`. |
| `--source` | Arte de origem: `pmd` (PMD Collab, quatro direções), `animated` (Black/White animado, padrão, 2 quadros), `static` (o mesmo parado), `emerald` (GBA), `diamond` (DS), `default`. |
| `--street` | Lista de ids que também andam na rua em frente ao prédio (`78,998,59,38.1,128,18,405`); entram ocultos no seletor do agente. |
| `--mega` | Moedinhas do degrau final das espécies que têm Mega com sprite de overworld (ex.: `250`). |
| `--evolve-pick` | Corta uma ramificação de evolução (`PAI=FILHO`, repetível): `--evolve-pick 281=475` deixa a Kirlia indo só para o Gallade. |
| `--evolve` | Moedinhas de cada degrau de evolução, separadas por vírgula (ex.: `125,150`). Baixa a cadeia da PokéAPI, gera as formas evoluídas e grava o mapa `evolve` no `pack.json`, que o Habblaud usa para evoluir o agente conforme a carteira de moedinhas. |
| `--ms` | Duração de cada quadro da caminhada em ms (padrão 200). |
| `--assign AGENTE=ID` | Fixa o personagem de um agente pelo nome, direto no `pack.json`. |
| `--out` | Pasta do pacote (padrão `./skins`; no Habblaud é `client/public/skins`). |
| `--cache` | Pasta do cache dos downloads (padrão `./.cache`). |

### PMD Collab: quatro direções, escala inteira

`--source pmd` usa o [PMD Sprite Collab](https://github.com/PMDCollab/SpriteCollab), arte da comunidade no estilo
Mystery Dungeon que cobre até a nona geração. O script baixa `Walk-Anim.png` e `AnimData.xml` de cada espécie (o
repositório deles tem 2 GB, não precisa clonar) e monta a folha com as linhas frente, esquerda, costas e direita,
3 a 8 quadros por direção, no tamanho de quadro próprio de cada espécie e em escala 1 — que já dá o porte do boneco do
Habblaud (24x34), sem reamostragem nenhuma.

A licença é **CC BY-NC 4.0**: atribuição obrigatória (nomes em
[credit_names.txt](https://github.com/PMDCollab/SpriteCollab/blob/master/credit_names.txt)) e uso não comercial.
Os personagens seguem sendo marca da Nintendo, da Creatures e da Game Freak.

### Formas e Mega

O id aceita forma: `38.1` gera a Ninetales de Alola (os nomes vêm do `resources/pokemons.json` do SpriteViewer).
`--mega 250` acrescenta, depois da forma final, o degrau da Mega **para as espécies que têm sprite de overworld**: as Megas vêm do
[pokeemerald-expansion](https://github.com/rh-hideout/pokeemerald-expansion), que tem overworld de Mega para cada
espécie: folha de 192x32 com seis quadros de 32x32 (dois de frente, dois de costas, dois de lado), que vira as linhas
frente, costas e esquerda do pacote (o Habblaud espelha a esquerda para andar à direita) — a ordem é a do
`dev_scripts/followers/extract_sprites.py` do próprio repositório deles. Se a expansão não tiver a Mega, o script cai no PMD
Collab. Mega Venusaur, Blastoise, Metagross, Salamence, Garchomp, Pidgeot e Charizard Y
existem na configuração do Collab mas sem animação de caminhada — o script avisa e segue.

### Evolução

`--evolve 125,150` gera as formas evoluídas de cada espécie pedida e grava no `pack.json` quanto custa cada degrau
(125 moedinhas para a primeira evolução, 150 para a segunda). O Habblaud aplica isso com o saldo da carteira da vida
social de cada agente, e a troca acontece na hora. Espécie com mais de uma evolução (Eevee) tem uma lista de
destinos, e a semente do agente escolhe qual; `--evolve-pick PAI=FILHO` corta as opções (a Kirlia, por exemplo, vai só
para o Gallade com `--evolve-pick 281=475`). As formas evoluídas entram com `hidden: true`, então o seletor da
interface mostra só as bases.

### O que sai na pasta

Um `pack.json` e um PNG por Pokémon. A folha tem duas linhas (0 = de frente, 1 = de costas) e os quadros do ciclo de
caminhada lado a lado; a esquerda espelhada serve de direita. O formato completo está em
[client/public/skins/README.md](https://github.com/marmottajr/habblaud/blob/main/client/public/skins/README.md).

## Sobre o tamanho

Pixel art só fica perfeita em múltiplo inteiro do original: 1 (tamanho cheio) ou 2 (o dobro). Em 0.9 o desenho é
reduzido e cada pixel volta para a paleta da arte original, com alfa só em 0 ou 255 — fica bem melhor que o
vizinho-mais-próximo, mas ainda é reamostragem.

Se quiser pixel 1:1 e menor, use `--source static` (ou `emerald`/`diamond`): essas artes são desenhadas nativamente
menores e entram sem redução nenhuma. O preço é o andar parado, porque elas têm um quadro só.

## Créditos e uso

As imagens das fontes `animated`, `static`, `emerald` e `diamond` são da Nintendo e da Game Freak, baixadas do
repositório público da PokeAPI. As da fonte `pmd` são arte de fã do PMD Sprite Collab, sob CC BY-NC 4.0. Este projeto não distribui
arte de jogo: ele baixa na sua máquina e monta o pacote para uso local. Se você publicar um pacote pronto, está
publicando obra de terceiros — o caminho seguro é publicar apenas o script, como aqui.
