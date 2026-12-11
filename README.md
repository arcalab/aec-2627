# Introdução e objectivos

Esta unidade curricular visa tornar os estudantes aptos a analisar algoritmos
do ponto de vista da sua correcção e tempo de execução. Visa também tornar os
estudantes proficientes na utilização de estruturas de dados avançadas, por
exemplo grafos. A UC introduz ainda conceitos elementares de complexidade
algorítmica, tais como a noção de problema NP-completo.

1. Introdução à análise de correção de algoritmos: pré e pós-condições;
   invariantes de ciclo; anotação de programas.
2. Análise de tempo de execução de algoritmos: modelo de complexidade
   assimptótica; estratégias algorítmicas; recorrências; análise de melhor
caso, pior caso, e caso médio; análise amortizada; casos de estudo.
3. Estruturas de dados eficientes: árvores AVL, tabelas de dispersão, heaps.
   Implementação eficiente de buffers e dicionários.
4. Algoritmos fundamentais sobre grafos; estratégia algorítmica greedy e
   programação dinâmica.
5. Introdução às classes de problemas de decisão P, NP, e NP-completo.



# Programa

| Datas            | TPs                                   | Ts                                                                 |
|------------------|---------------------------------------|--------------------------------------------------------------------|
| 14.Set a 18.Set  |                                        | Apresentação. Introdução à correcção de Programas Imperativos. Especificações e triplos de Hoare |
| 21.Set a 24.Set  | [Ficha 1 (Especificação)](./pdfs/ficha1tp.pdf)          | Validade de um Triplo de Hoare. Regras de prova: Sequência, atribuição e condicionais |
| 28.Set a 02.Out   |  [Ficha 1 (Correcção)](./pdfs/ficha1tp.pdf)                  | Correcção de ciclos: variantes e invariantes.                      |
| 05.Out a 09.Out   |  [Ficha 1 (Correcção)](./pdfs/ficha1tp.pdf)               | Introdução à análise de complexidade. Tamanho do input. Melhor e pior casos. Caso médio. |
| 12.Out a 16.Out  | [Ficha 2 (Contagem)](./pdfs/ficha2tp.pdf)                  | Análise de definições recursivas. Relações de recorrência. Complexidade de algoritmos de ordenação. |
| 19.Out a 23.Out  | [Ficha 2 (Recorrências)](./pdfs/ficha2tp.pdf)              | Análise amortizada                                                 |
| 26.Out a 29.Out  | [Ficha 2 (Caso médio)](./pdfs/ficha2tp.pdf)              | Revisões |
| 02.Nov a 06.Nov  | [Ficha 2 (análise amortizada)](./pdfs/ficha2tp.pdf)  | Árvores AVL: motivação e algoritmo de inserção balanceada  |
| 09.Nov a 13.Nov    |  [Ficha 3 (Heaps)](./pdfs/ficha3tp.pdf)                 | Estruturas de dados para representar dicionários: tabelas de Hash  |
| 16.Nov a 20.Nov  | [Ficha 3 (Hash)](./pdfs/ficha3tp.pdf)                      | Grafos: representações e funções de consulta                       |
| 23.Nov a 27.Nov  | [Ficha 4 (Grafos)](./pdfs/Ficha4.pdf)   | Grafos: travessias                                                 |
| 30.Nov a 04.Dez    | [Ficha 4 (Grafos)](./pdfs/Ficha4.pdf)       | Grafos pesados: algoritmo de Dijkstra, Prim e Floyd Warshal        |
| 8.Dez a 12.Dez   | [Ficha 4 (Grafos)](./pdfs/Ficha4.pdf)   | Revisões                                                                   |

# Avaliação

Será constituída por dois testes nas seguintes datas:
* 14 Nov
* 07 Jan 

O exame de recurso será no dia 28 Jan.
 
# Testes e exames anteriores

* [Teste 1 26-27](./pdfs/teste1_2627.pdf) e [resolução não validada do chatGPT](./pdfs/resolucao_gpt.pdf)
* [Exame 25-26](./pdfs/exame2526.pdf)
* [Teste 2 25-26](./pdfs/teste2_2526.pdf)
* [Teste 1 25-26](./pdfs/teste1_2526.pdf)
* [Exame 24-25](./pdfs/exame2425.pdf)
* [Teste 2 24-25](./pdfs/teste2_2425.pdf)
* [Teste 1 24-25](./pdfs/teste1_2425.pdf)
* [Exame 23-24](./pdfs/exame2324.pdf)
* [Teste 2 23-24](./pdfs/teste2_2324.pdf)
* [Teste 1 23-24](./pdfs/teste1_2324.pdf)
* [Exame 22-23](./pdfs/exame2223.pdf)
* [Teste 2 22-23](./pdfs/teste2_2223.pdf)
* [Teste 1 22-23](./pdfs/teste1_2223.pdf)

# Material

### Notas/slides JSP

* [C1. Especificação e Correcção de Algoritmos](https://www.dropbox.com/scl/fi/si8rl0wnpramf3k140jp3/C1.-Especifica-o-e-Correc-o-de-Algoritmos.pdf?rlkey=c8gwl9aiax8j5xsowtv4f96o4&dl=0)
* [C2. Correção de Algoritmos com Ciclos](https://www.dropbox.com/scl/fi/9ggkdd9cz79olsgdz9enr/C2.-Correc-o-de-Algoritmos-com-Ciclos.pdf?rlkey=2ilvstmmtyxpgij6v6inttbs5&dl=0)
* [T1. Tempo de Execução de Algoritmos Iterativos](https://www.dropbox.com/scl/fi/argncz6lpdxaiaqjhfgjy/T1.-Tempo-de-Execu-o-de-Algoritmos-Iterativos.pdf?rlkey=khrabx7fvoi0qddpuqch29cpz&dl=0)
* [T2. Análise de Pior Caso, Melhor Caso, e Caso Médio](https://www.dropbox.com/scl/fi/591mxg2l7oqa2kss18gnf/T2.-An-lise-de-Pior-Caso-Melhor-Caso-e-Caso-M-dio.pdf?rlkey=5tg2lbtp1s6i47o6lr9i8gq2p&dl=0)
* [T3. Análise do Tempo de Execução de Algoritmos Recursivos](https://www.dropbox.com/scl/fi/y87bwutsgugvfxlfkqtla/T3.-An-lise-do-Tempo-de-Execu-o-de-Algoritmos-Recursivos.pdf?rlkey=ex346xkdfb6rn9o50uclvs12w&dl=0)
* [T4. Tópicos sobre Algoritmos de Ordenação](https://www.dropbox.com/scl/fi/ykk6oth6h8yyxlai8pdvf/T4.-T-picos-sobre-Algoritmos-de-Ordena-o.pdf?rlkey=8cmq1f9voiyximwzx5slyugue&dl=0)
* [T5. Análise Amortizada de Algoritmos](https://www.dropbox.com/scl/fi/qsh8pm4p6jwfs2vug649z/T5.-An-lise-Amortizada-de-Algoritmos.pdf?rlkey=ufnz5djb13jepxn19hugjrh80&dl=0)
* [ED3. Árvores AVL](https://www.dropbox.com/scl/fi/8ajurvpkso5yg968dyzia/ED3.-rvores-AVL.pdf?rlkey=uqodvka76kvkx3nf1l4gbp3tg&dl=0)
* [ED4. Tabelas de “hash”](https://www.dropbox.com/scl/fi/rcrbfjvl15pcexiwke80v/ED4.-Tabelas-de-hash.pdf?rlkey=hxxekhsai5z9hom7r1n6cjmh6&dl=0)
* [G1. Representação de Grafos em Computador](https://www.dropbox.com/scl/fi/3g63i9nq7946bkuoqok2l/G1.-Representa-o-de-Grafos-em-Computador.pdf?rlkey=elppb2lc9wzmi7xcod30813eg&dl=0)
* [G2. Algoritmos de Travessia de Grafos](https://www.dropbox.com/scl/fi/jmhiar4wgo9aqhglbjuug/G2.-Algoritmos-de-Travessia-de-Grafos.pdf?rlkey=e8hfkjcqbq1oa7g7l7x2n0w6r&dl=0)
* [G3. Algoritmos sobre Grafos Pesados: Estratégia Greedy](https://www.dropbox.com/scl/fi/wdvqtxo5a9zet21a5d7t9/G3.-Algoritmos-sobre-Grafos-Pesados-Estrat-gia-Greedy.pdf?rlkey=f3qbs0ckmgl8pfrvsg64l7xdy&dl=0)
* [G4. Algoritmos sobre Grafos Pesados: Programação Dinâmica](https://www.dropbox.com/scl/fi/srj01vj0r8iii93jc843a/G4.-Algoritmos-sobre-Grafos-Pesados-Programa-o-Din-mica.pdf?rlkey=8rm9si26pb712axaqjrq6quhy&dl=0)

### Animações

* [Insertion Sort e a sua árvore de decisão](./anims/insertion-sort.html)
* [Merge Sort e a sua árvore de decisão](./anims/merge-sort.html)
* [Counting Sort — passo a passo](./anims/counting-sort.html)
* [Torres de Hanói — 4 discos, solução óptima em 15 movimentos](./anims/towers-of-hanoi.html)
* [Heapsort — passo a passo (min-heap)](./anims/heapsort.html)
* [AVLs](./anims/avl-tree-interactive.html)
* [Hash tables - Chaining](./anims/chaining-interactive.html)
* [Hash tables - Open addressing](./anims/open-addressing-flexible.html)
* [Algoritmo de Prim — passo a passo](./anims/prims-algorithm.html)
* [Ordenação topológica — algoritmo de Kahn](./anims/kahns-topsort.html)
* [Ordenação topológica — algoritmo de Tarjan](./anims/tarjans-topsort.html)
* [Floyd-Warshall — caminhos mínimos entre todos os pares](./anims/floyd-warshall.html)

### Notas JBB

* [Correcção de Algoritmos](./pdfs/Correccao.pdf)
* [Análise de Complexidade](./pdfs/Complexidade.pdf)
* [Estruturas](./pdfs/Estruturas.pdf)
* [Grafos](./pdfs/Grafos.pdf)

# Contactos 

  | Docente         | Horário Atendimento |
  | ----------      |------------ |
  | [José Bernardo Barros](mailto:jbb@di.uminho.pt)  | 3a-f tarde (enviar e-mail antes) |
  | [Renato Neves](mailto:nevrenato@di.uminho.pt)    | 3a-f tarde (enviar e-mail antes) |
  | [Jorge Sousa Pinto](mailto:jsp@di.uminho.pt)     | 4a-f, 9h00-11h00 (enviar e-mail antes) |
  | [Alcino Cunha](mailto:alcino@di.uminho.pt)  | 4a-f tarde (enviar e-mail antes) |




# Bibliografia

Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, and Clifford Stein. Introduction to Algorithms, Fourth Edition. The MIT Press, 2022. 

Donald E. Knuth. The Art of Computer Programming, Volume I: Fundamental Algorithms, 2nd Edition. Addison- Wesley, 1973. 

Donald E. Knuth. The Art of Computer Programming, Volume III: Sorting and Searching. Addison-Wesley, 1973. 

Donald E. Knuth. The Art of Computer Programming, Volume II: Seminumerical Algorithms, 2nd Edition. Addison- Wesley, 1981. 

Robert Sedgewick, Kevin Wayne. Algorithms. Addison-Wesley, 4th edition (March 24, 2011).
