
# ELEVADOR

## Página web
[elevador](https://rpvitrine.github.io/elevador/)

---

O Elevador é um jogo de cartas para **2 a 6 jogadores**. Em cada ronda, cada pessoa prevê quantas mãos vai ganhar. No fim, compara-se a previsão com o resultado e somam-se os pontos. Vence quem tiver mais pontos no final da partida.

## Material e preparação

- Um baralho normal de 52 cartas, sem jokers.
- Escolham a ordem dos jogadores à mesa.
- O máximo de cartas por jogador é 52 dividido pelo número de jogadores, arredondado para baixo.

| Jogadores | Máximo de cartas por jogador |
| ---: | ---: |
| 2 | 26 |
| 3 | 17 |
| 4 | 13 |
| 5 | 10 |
| 6 | 8 |

## Rondas

A primeira ronda é jogada com **1 carta por jogador**. Em cada ronda seguinte, distribui-se mais uma carta, até chegar ao máximo possível. Depois, o número de cartas diminui uma a uma, até voltar a 1. A partida termina após essa última ronda.

Exemplo com quatro jogadores: `1, 2, 3, …, 13, …, 3, 2, 1` cartas por jogador.

## Previsões

Antes de cada ronda, cada jogador anuncia quantas mãos pensa ganhar.

- A previsão pode ser zero ou qualquer número superior.
- Não tem de ser igual ou inferior ao número de cartas recebido.
- A soma das previsões não tem de corresponder ao total de mãos da ronda.

## Trunfo

Cada ronda tem um naipe de trunfo: **♦ Ouros, ♣ Paus, ♥ Copas ou ♠ Espadas**. O trunfo vence cartas de qualquer outro naipe. Se forem jogados vários trunfos, vence o de maior valor.

## Como se joga uma mão

1. Na primeira mão da ronda, começa o primeiro jogador pela ordem da mesa.
2. Os restantes jogam um de cada vez, pela mesma ordem.
3. É obrigatório jogar uma carta do naipe que abriu a mão, sempre que possível.
4. Se não tiver uma carta desse naipe, o jogador pode jogar qualquer carta, incluindo trunfo.
5. Ganha a carta mais alta do naipe inicial, a menos que seja jogado trunfo. Nesse caso, ganha o trunfo mais alto.
6. Quem ganha a mão começa a mão seguinte.

O processo repete-se até todas as cartas distribuídas terem sido jogadas.

### Hierarquia das cartas

Da mais forte para a mais fraca, dentro de cada naipe:

**Ás > 7 > Rei (K) > Dama (Q) > Valete (J) > 10 > 9 > 8 > 6 > 5 > 4 > 3 > 2**

O trunfo mantém prioridade sobre os outros naipes.

## Pontuação

Compara-se o número de mãos previstas com o número de mãos ganhas:

- **Previsão certa:** recebe a previsão + 1 ponto.
- **Previsão errada:** perde a diferença absoluta entre a previsão e o resultado.

| Previsão | Mãos ganhas | Pontos |
| ---: | ---: | ---: |
| 0 | 0 | +1 |
| 1 | 1 | +2 |
| 2 | 2 | +3 |
| 2 | 1 | −1 |
| 3 | 1 | −2 |
| 5 | 2 | −3 |

A pontuação é individual e acumula ao longo das rondas.

## Fim da partida

Depois da última ronda, somam-se os pontos de cada jogador. Ganha quem tiver a pontuação total mais alta. Se houver empate, há vários vencedores.

## Utilização do gestor digital

O gestor ajuda a organizar as rondas, mostrar o trunfo, guardar previsões e resultados e calcular a classificação. A partida é jogada presencialmente com cartas físicas: o gestor não distribui cartas nem acompanha as mãos.
