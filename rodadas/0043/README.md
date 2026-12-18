[Mini Cabs](../../README.md) / Rodada 0043 · Pesos

# Escala de leitura recuperada pela paridade dos pesos

**Sem ganho.** O arquivo de 101.558 bytes caiu para 50.558 com o mesmo espaço de cabeçalho ou 47.212 com vocabulário comprimido. Guardar os índices em separado usaria mais 469 bytes. No gerador, a versão de 15 bits mudou 11 de 16.384 sequências na prova principal e 8 de 16.384 no suplemento. Em FP16 mudaram 52 e 57. O leitor em painéis economizou 31,20% de CPU sobre o leitor inicial de 15 bits na réplica, mas ainda usou 30,73% a mais que o FP32 especializado em cinco redes.

## O que testamos

Em cópias do gerador N1 com 24 mil pesos e cinco outras redes, comparamos FP32, FP16 e inteiros com escalas explícitas ou indicadas pelos pesos. Testamos a escolha do maior escore e a amostragem com sementes pareadas. Duas séries principais e duas suplementares. Medimos o tempo do núcleo por consulta em lote e verificamos as sequências até o fim ou limite.

## Modelo e cálculo

O leitor combina por XOR os índices dos inteiros ímpares de cada grupo de 32. O resultado escolhe a escala comum. Na conversão, cada escala é testada. Quando necessário, ajustamos em uma unidade um único inteiro para que a leitura recupere o índice pretendido. Conservamos a opção de menor erro quadrático. O neurônio N1 permanece igual.

![Equação testada na rodada 0043](equacao.svg)

Cada inteiro q usa b bits com sinal. O operador ⊕ representa o XOR bit a bit. Os índices vão de zero a 31. O valor k seleciona um entre 32 fatores. O peso reconstruído é uma aproximação.

<details>
<summary>Expressão em LaTeX</summary>

```tex
k(q)=\bigoplus_{j=0}^{31}j\,(q_j\bmod 2),\qquad \widehat w_i=q_i\,\frac{0.6+2.4\,k(q)/31}{2^{b-1}-1}
```

</details>

## Até onde vai o resultado

O tamanho ficou abaixo da metade. A substituição falhou nos critérios de equivalência e custo. Em uma rede, um coeficiente ultrapassou a faixa escolhida. Ampliar a faixa reduziu as divergências nessa rede em prova exploratória. O pico de memória do processo inclui várias versões. Os testes com entradas sintéticas medem fidelidade à rede original, sem avaliar conhecimento ou qualidade das respostas. A técnica de paridade tem antecedentes em códigos de Hamming e codificação matricial. Sem alegação de ineditismo ou implantação.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
