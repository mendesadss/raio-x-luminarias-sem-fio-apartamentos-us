# GUIA VISUAL DE IMAGENS, HALORA HOME

## Direção executiva

A Halora deve parecer uma marca de design acessível com uma PDP que vende como direct response. A assinatura visual é o par coordenado dentro de apartamentos reais: luz quente, ambiente pequeno, ausência de fios e dois pontos de luz equilibrando o cômodo.

Referências por competência:

- CRO e especificidade de uso: Vykker.
- Acabamento, packshots e cards: Wooj Design.
- Prova, descrição e ritmo editorial: Luceko.
- Packs e arquitetura comercial: Lights Stockholm.
- Escala humana e compra em par: Popular Lighting.
- Atmosfera: Restaurant Lighting.
- Biblioteca de variantes: Creative Lighting.

## 1. Regras de ouro

1. Toda geração recebe uma foto real do produto. A geometria do fornecedor manda.
2. Não alterar cúpula, haste, base, proporção, touch ou posição da porta de carga.
3. Zero review, selo, certificação, autonomia, impermeabilidade ou prazo inventado.
4. Texto comercial entra por HTML, nunca dentro da imagem.
5. Uma cena humana não se repete em outra posição. O mesmo rosto não aparece na home, PDP e banner final.
6. A luminária acesa é o ponto de maior luminância, mas o difusor preserva textura e não estoura em branco.
7. Packshot de todo produto usa o mesmo fundo, ângulo, escala e luz.
8. Ambientes precisam parecer apartamentos reais, não hotéis ou renders arquitetônicos impossíveis.

## 2. Especificação técnica global

| Item | Regra |
|---|---|
| Galeria | 1:1, 2048 x 2048 px |
| Banner desktop | 16:9, 2400 x 1350 px |
| Banner mobile | 4:5, 1638 x 2048 px, composição própria |
| Formato final | WebP, qualidade 82 a 88 |
| Peso alvo | 180 a 450 KB por imagem de galeria |
| Fundo de packshot | `#F2EBDD`, tolerância máxima de 3 pontos RGB |
| Produto no packshot | 68% a 76% da altura do quadro |
| Centro geométrico | desvio máximo de 5% |
| Luz de estúdio | key difusa superior esquerda, fill frontal suave |
| Sombra | uma sombra de contato difusa, coerente com a key |
| Lente | 50 mm para produto e interiores, 85 mm para macro |
| Naming | `halo-duo-01-packshot.webp`, em ordem de galeria |
| Alt text | produto, acabamento, ambiente e função, sem keyword stuffing |

Checklist anti-IA: cinco dedos corretos, pele com poros, reflexos coerentes, base totalmente apoiada, cabo e conector com geometria real, objetos sem texto falso, móveis sem interseções, nenhuma luminária flutuando, nenhum halo impossível, sem pele plástica.

## 3. Quantidade por oferta

A contagem bruta dos sete concorrentes foi 10, 13, 11, 22, 44, 16 e 12 imagens. Creative e Popular foram infladas por variantes e amplitude de catálogo. A régua comparável usa cinco operações de luminária portátil: mediana 12, p75 13, p90 16.

| Oferta | Papel | Meta | Motivo |
|---|---|---:|---|
| Halo Duo | herói e oferta principal | 16 | p90, recebe tráfego de Search e Shopping |
| Halo Cordless Lamp | downsell | 12 | mediana, não recebe aquisição como oferta principal |
| Halo Outdoor Pair | adjacente | 12 | mediana, uso condicionado à validação da amostra |

## 4. Sequência padrão da galeria

| Pos. | Papel | O que mostra | Referência real | Regra crítica |
|---:|---|---|---|---|
| 1 | packshot | par, uma acesa e outra apagada | `wooj.design/01.jpg` | fundo marfim e forma fiel |
| 2 | uso | dois pontos de luz equilibrando apartamento | `popular.lighting/01.webp` | sem pessoa, sem cabo |
| 3 | ganho | uma versus duas, câmera travada | `luceko.com/03.png` | exposição idêntica |
| 4 | prova | mão operando touch | `vykker.com/05.png` | mão parcial, sem rosto |
| 5 | ganho | três temperaturas na mesma cena | `luceko.com/05.png` | nenhum Kelvin inventado |
| 6 | uso | bedside simétrico | `popular.lighting/10.webp` | sem pessoa |
| 7 | uso | jantar com casal único | `lightsstockholm.com/07.jpg` | pessoas não reaparecem |
| 8 | escala | produto sustentado pelas mãos | `vykker.com/10.png` | base apoiada por uma mão |
| 9 | macro | metal, difusor e touch | `restaurant.lighting/08.webp` | microtextura visível |
| 10 | conteúdo da caixa | duas peças, dois cabos, manual | `luceko.com/07.webp` | só itens confirmados |
| 11 | comparativo | com fio, recarregável barata e Halo | `wooj.design/09.jpg` | categorias, sem marcas |
| 12 | uso | desk com iluminação em camadas | `lightsstockholm.com/09.png` | sem títulos falsos em livros |
| 13 | uso | varanda coberta | `creative.lighting/04.webp` | sem chuva ou claim IP |
| 14 | prova | estabilidade da base | `vykker.com/05.png` | física real, sem força dramática |
| 15 | variante | acabamentos confirmados | `creative.lighting/02.webp` | não inventar cores |
| 16 | macro | porta USB-C e cabo | diferenciação | posição idêntica à amostra |

Slots acima do mercado: macro técnico da porta de carga e estabilidade da base. Nenhum concorrente cobriu ambos com clareza.

## 5. Casting sem repetição

- Hero da home: sem pessoa.
- Galeria 4: uma mão adulta, sem rosto.
- Galeria 7: casal de 30 a 45 anos em três quartos de costas, usado uma única vez.
- Galeria 8: outro adulto, somente torso e mãos.
- Bedside, desk e varanda: sem pessoa.
- UGC futuro: clientes reais, nunca os personagens da campanha.

## 6. Home e banners

Ordem da home:

1. Barra curta: `The Halo Duo: two cordless lamps for US$149`.
2. Header enxuto.
3. Hero com duas luminárias e copy no terço esquerdo.
4. Três benefícios confirmados.
5. `Why a pair`, uma versus duas.
6. Seletor de pack com duas pré-selecionadas.
7. `One pair. Four places to use it.`
8. Comparação por categoria.
9. UGC e reviews reais, quando existirem.
10. Especificações confirmadas.
11. Garantia e entrega.
12. FAQ.
13. CTA final.
14. Rodapé completo.

Hero desktop:

- cena 16:9 dedicada;
- duas luminárias no lado direito;
- 38% esquerdo livre para HTML;
- nenhum rosto;
- headline: `Warm, balanced light. No outlet required.`;
- subheadline: `Two touch-dimmable lamps that move from bedside to dinner table, desk or balcony in seconds.`;
- CTA: `Shop the Halo Duo`.

Hero mobile:

- 4:5 dedicado, nunca recorte do desktop;
- produtos inteiros na zona central inferior;
- 32% superior calmo para copy;
- CTA com 48 px de altura mínima.

Cards:

- grid desktop em três colunas;
- mobile com 1,25 cards visíveis em carrossel;
- fundo marfim uniforme;
- produto em 68% a 76% da altura;
- título e preço abaixo;
- um badge máximo;
- não misturar packshot, UGC e criativo promocional no mesmo grid.

## 7. PDP e copy

Título para Search e Shopping: `Halo Cordless Table Lamp Set of 2`.

Nome secundário: `Halo Duo by Halora Home`.

Promessa: `A coordinated pair of cordless light, made for smaller spaces.`

Ordem da PDP:

1. Breadcrumb.
2. Galeria 1:1 com miniaturas abaixo no desktop e swipe no mobile.
3. Estrelas reais, quando existirem.
4. Título, promessa e preço.
5. Acabamento.
6. Cards de quantidade, duas unidades pré-selecionadas.
7. Economia absoluta e preço por unidade.
8. CTA com preço.
9. Linha de confiança.
10. Três respostas rápidas, somente depois do teste da amostra.
11. `Why two`.
12. Quatro ocasiões de uso.
13. Touch e temperaturas.
14. Comparativo.
15. Reviews com foto.
16. Garantia.
17. FAQ de Search.
18. CTA final.
19. Relacionados.

Pack cards:

- 1 lamp, US$89.95, `For one focused spot`.
- 2 lamps, US$149, `Most Popular`, `US$74.50 each`, `Save US$30.90`.
- 3 lamps, US$199, `Best value`, `US$66.33 each`.

## 8. Imagens dentro da descrição

A galeria já carrega o argumento. Usar apenas dois blocos adicionais:

1. `Why two lamps balance the room`, comparação larga 16:9.
2. `Technical details before purchase`, macro vertical de touch, porta, difusor e base.

Não repetir bedroom, dining ou packshot dentro da descrição.

## 9. QA numérico

| Critério | Alvo |
|---|---|
| Fundo de packshot | `#F2EBDD`, variação RGB menor ou igual a 3 |
| Ocupação do produto | 68% a 76% no packshot, 85% a 100% no macro |
| Legibilidade em thumbnail | produto reconhecível a 200 px |
| Pessoas distintas | exatamente duas cenas identificáveis, sem rosto repetido |
| Imagens sem pessoa | pelo menos 10 de 16 no herói |
| Texto baked-in | zero |
| Tells de IA | zero mãos deformadas, reflexos incoerentes ou pele plástica |
| Claims | todos ligados à ficha de amostra aprovada |
| Peso | 180 a 450 KB |
| Alt text | presente e específico |

Três reprovações consecutivas no mesmo critério significam parar e revisar referência ou prompt, não gerar a quarta tentativa.

## 10. Ordem de produção

1. Fotografar e aprovar a amostra real.
2. Produzir slots 1, 2, 3, 4, 9 e 10 do Halo Duo.
3. Produzir hero desktop e mobile.
4. Completar os 16 slots do Halo Duo.
5. Derivar 12 slots da unidade avulsa.
6. Produzir o outdoor apenas depois de confirmar certificação e política de uso.
7. Gerar cards e imagens de coleção por último, sempre a partir dos packshots aprovados.

