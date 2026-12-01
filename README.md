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
| `--source` | Arte de origem: `animated` (Black/White animado, padrão, 2 quadros), `static` (o mesmo parado), `emerald` (GBA), `diamond` (DS), `default`. |
| `--ms` | Duração de cada quadro da caminhada em ms (padrão 200). |
| `--assign AGENTE=ID` | Fixa o personagem de um agente pelo nome, direto no `pack.json`. |
| `--out` | Pasta do pacote (padrão `./skins`; no Habblaud é `client/public/skins`). |
| `--cache` | Pasta do cache dos downloads (padrão `./.cache`). |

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

As imagens são da Nintendo e da Game Freak, baixadas do repositório público da PokeAPI. Este projeto não distribui
arte de jogo: ele baixa na sua máquina e monta o pacote para uso local. Se você publicar um pacote pronto, está
publicando obra de terceiros — o caminho seguro é publicar apenas o script, como aqui.
