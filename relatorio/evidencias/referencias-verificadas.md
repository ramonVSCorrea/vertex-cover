# Fontes bibliográficas verificadas

As datas bibliográficas de acesso foram informadas pelo grupo e não
auditadas independentemente. A bibliografia do artigo usa **cinco páginas
didáticas em português do IME-USP e duas fontes primárias em inglês**.
Não há entradas `@book` no arquivo `references.bib`; Karp (1972) é um
**capítulo de livro**, e Gilbert (1959), um artigo científico.
O ano das páginas do IME-USP é o ano da última atualização informado nelas,
não uma data de publicação originalmente atribuída ao conteúdo.

## Páginas acadêmicas em português (Paulo Feofiloff, IME-USP)

| Fonte, ano de atualização | Endereço e conteúdo usado no relatório |
| --- | --- |
| **Coberturas por vértices** (2020) | https://users.ime.usp.br/~pf/analise_de_algoritmos/aulas/v-cover.html — definição, mínimo versus minimal, força bruta, relação com conjuntos independentes e exemplos. |
| **Complexidade e problemas NP-completos** (2021) | https://users.ime.usp.br/~pf/analise_de_algoritmos/aulas/NPcompleto.html — classes P e NP, verificação, reduções e classificação de problemas de decisão. |
| **Coberturas pequenas e a classe FPT** (2023) | https://users.ime.usp.br/~pf/analise_de_algoritmos/aulas/v-cover-fpt.html — ramificação pelos extremos de uma aresta, árvore de busca e limites exponenciais. O texto não é apresentado como descrição da implementação específica de Branch and Bound deste projeto. |
| **Coberturas aproximadamente mínimas** (2023) | https://users.ime.usp.br/~pf/analise_de_algoritmos/aulas/v-cover-apx.html — construção de cobertura pelos extremos de arestas disjuntas, prova do fator 2 e referência conceitual à abordagem primal-dual no caso ponderado. O tempo do código Java é analisado diretamente a partir da implementação, não transferido da implementação didática dessa página. |
| **Emparelhamentos em grafos bipartidos** (2019) | https://users.ime.usp.br/~pf/algoritmos_para_grafos/aulas/matching-bipartite.html — distinção entre emparelhamentos máximo e maximal, limites via matching e relação entre cobertura mínima e matching máximo em grafos bipartidos. |

As datas de atualização exibidas pelas cinco páginas são,
respectivamente, **02/12/2020**,
**17/01/2021**, **03/03/2023**, **23/03/2023** e **30/09/2019**.
São materiais acadêmicos hospedados no domínio da USP, não postagens
anônimas ou afirmações apresentadas como resultados experimentais próprios.

## Fontes primárias históricas

- **Richard M. Karp** (1972), “Reducibility among Combinatorial Problems”,
  capítulo em *Complexity of Computer Computations*, pp. 85–103.
  DOI: https://doi.org/10.1007/978-1-4684-2001-2_9.
  Fonte editorial: https://link.springer.com/chapter/10.1007/978-1-4684-2001-2_9.
  O copyright original identifica Plenum Press, New York; o catálogo
  eletrônico atual pode apresentar Springer/Boston.
- **E. N. Gilbert** (1959), “Random Graphs”, *The Annals of Mathematical
  Statistics*, 30(4), pp. 1141–1144.
  DOI: https://doi.org/10.1214/aoms/1177706098.
  Fonte: https://projecteuclid.org/journals/annals-of-mathematical-statistics/volume-30/issue-4/Random-Graphs/10.1214/aoms/1177706098.full.
  Mantido para distinguir a geração binomial `G(n,p)` de `G(n,m)`.

As páginas em português fornecem o apoio didático principal; as fontes
primárias preservam a atribuição histórica de NP-completude e do modelo
aleatório. O relatório demonstra por conta própria a redução usada e a
garantia do algoritmo implementado. Não se alega acesso integral a
conteúdo restrito nem se inventam DOI, ISBN ou páginas para sites.
O estilo SBC (`sbc.bst`) não imprime `url`/`doi`; por isso os links
consultáveis constam também em `note` no BibTeX.
