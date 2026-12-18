# Mini Cabs

**Pesquisa experimental em modelos de IA que rodam em um processador local.**

**E se parte da lógica de execução do modelo ficasse nos próprios pesos?** O Mini Cabs explora essa ideia para reduzir o trabalho que o computador faz antes de produzir o primeiro símbolo de uma resposta.

Mudar três bits na linha de uma palavra pode trocar a instrução “copie esta palavra” por “escolha um dos vizinhos”. O código do motor permanece igual, mas os dados que chegam ao neurônio mudam. O motor define as operações disponíveis. Os pesos aprendidos determinam qual delas aplicar a cada palavra.

[Resultados por rodada](#resultados-por-rodada) · [O neurônio N1](#o-neurônio-n1) · [Como ler os resultados](#como-ler-os-resultados)

## O que existe dentro de um peso

Na variante experimental com filtro, cada palavra do vocabulário tem uma linha com 32 números de ponto flutuante de 32 bits. A linha ocupa 128 bytes. Reservamos os três bits menos significativos da primeira coordenada para indicar uma entre oito operações. Esses bits fazem parte do número. Escrevê-los pode alterar ligeiramente seu valor.

| Onde fica | O que faz |
| --- | --- |
| Linha de pesos | Representa a palavra e guarda o código da operação escolhida no treino. |
| Filtro de entrada | Interpreta o código e decide quais posições da frase serão usadas. |
| N1 | Combina os vetores selecionados e registra informação sobre a ordem em que chegaram. |
| Saída | Calcula as pontuações dos símbolos e emite um de cada vez, até o fim ou o limite de geração. |

Imagine duas escolhas pendentes. A primeira indica qual vizinho de uma palavra deve ser lido. A segunda será usada no ponto de escolha seguinte. Uma instrução consegue cancelar só a primeira e preservar a segunda. Para isso, o filtro usa dois bits de estado.

**A decisão aprendida fica nos pesos.** O motor em C dá significado a cada código. Em cada tarefa, o treino compara instruções candidatas, procurando evitar que entradas que exigem respostas diferentes fiquem indistinguíveis. Depois ajusta os valores numéricos do gerador. A tabela de operações é definida pelo projeto.

## O neurônio N1

Somar dois vetores produz o mesmo resultado em qualquer ordem. Para distinguir algumas sequências que têm a mesma soma, o N1 mantém também uma área orientada em cada par de coordenadas. Uma linha de 32 números fornece 16 pares.

![Atualização da área orientada e da soma do N1](equacoes/estado.svg)

Aqui, **x** é o próximo par, **A** é a soma acumulada e **D** é a área. O símbolo ∧ representa o determinante de dois vetores no plano. A área é calculada antes de atualizar a soma. Na variante sem desconto, ρ vale 1.

Por exemplo, os vetores (1, 0) e (0, 1) somam (1, 1) nas duas ordens. Partindo de zero, a área termina em +1 numa ordem e em −1 na outra. Sequências diferentes ainda podem produzir o mesmo estado.

![Como a soma e a área entram nas duas componentes da ativação](equacoes/leitura.svg)

O par local ℓ vem do símbolo anterior ou do início da geração. O contador t indica quantos vetores entraram no estado. A área entra com sinais opostos e m é o número de pares de posições, com mínimo de um. A variante de contraste usa os dois valores p e q para repartir a ativação.

![Porta de contraste testada no N1](equacoes/contraste.svg)

O ganho g fica entre zero e um. Uma componente recebe g e a outra recebe o complemento. Na geração, o símbolo emitido também participa da próxima atualização. O motor pode entregar cada trecho assim que o calcula.

## Como ler os resultados

Cada rodada tem uma pergunta, um controle, um resultado e uma limitação. Quando a regra matemática muda, a ficha traz a equação testada e sua legenda. Algumas fórmulas descrevem tentativas descartadas. As otimizações de implementação preservam a regra matemática quando indicado.

* **Ganho** indica confirmação no cenário descrito. O critério de referência é pelo menos 5% de economia em uma medida principal ou dois pontos percentuais de melhora em qualidade, sem regressão relevante nos controles definidos para aquela rodada.
* **Sem ganho** registra uma hipótese que falhou em algum critério, mesmo que uma das medidas tenha melhorado.
* **Inconclusivo** indica que a evidência ainda não permite decidir.

Os testes incluem tarefas sintéticas pequenas. O tempo de CPU do núcleo, a duração do treino e o tempo que uma pessoa espera pela resposta são medidas diferentes. Os percentuais de rodadas distintas não devem ser somados. A pesquisa avalia combinações de técnicas e não estabelece prioridade científica ou superioridade geral do modelo.

## Resultados por rodada

**54 rodadas** · 28 com ganho · 25 sem ganho · 1 com resultado inconclusivo

| Rodada | Frente | Experimento | Decisão |
| ---: | --- | --- | --- |
| [0054](rodadas/0054/README.md) | Saída | Escala de saída pelo expoente do máximo | Ganho |
| [0053](rodadas/0053/README.md) | Neurônio | Limite da pré-ativação do N1 | Sem ganho |
| [0052](rodadas/0052/README.md) | Fluxo | Primeira emissão e entrega incremental | Sem ganho |
| [0051](rodadas/0051/README.md) | Pesos | Redistribuição dos bits na leitura da entrada | Ganho |
| [0050](rodadas/0050/README.md) | Saída | Segunda triagem com o último bit adiado | Ganho |
| [0049](rodadas/0049/README.md) | Neurônio | SiLU vetorial com recálculo em decisões ambíguas | Ganho |
| [0048](rodadas/0048/README.md) | Pesos | Limites inteiros calibrados pelos pesos de saída | Ganho |
| [0047](rodadas/0047/README.md) | Saída | Seleção por blocos e cálculo vetorial das escalas | Sem ganho |
| [0046](rodadas/0046/README.md) | Neurônio | Leitura dos pesos de 15 bits durante a atualização do N1 | Ganho |
| [0045](rodadas/0045/README.md) | Pesos | Escolha do símbolo pelos bits altos dos pesos | Ganho |
| [0044](rodadas/0044/README.md) | Saída | Uma exponencial comum para os símbolos fora da máscara | Ganho |
| [0043](rodadas/0043/README.md) | Pesos | Escala de leitura recuperada pela paridade dos pesos | Sem ganho |
| [0042](rodadas/0042/README.md) | Fluxo | Entrega incremental no gerador de conversa | Ganho |
| [0041](rodadas/0041/README.md) | Saída | Escolha do próximo símbolo por fronteiras entre escores | Ganho |
| [0040](rodadas/0040/README.md) | Pesos | Quatro bytes por símbolo para comparar ordem e duração | Ganho |
| [0039](rodadas/0039/README.md) | Neurônio | Quando a duração das repetições ajuda a distinguir a ordem | Sem ganho |
| [0038](rodadas/0038/README.md) | Treino | O efeito de treinar sequências inversas no mesmo minilote | Sem ganho |
| [0037](rodadas/0037/README.md) | Memória | Estados diferentes para sequências que o N1 confundia | Sem ganho |
| [0036](rodadas/0036/README.md) | Treino | Menos memória na pilha ao calcular o gradiente do N1 | Ganho |
| [0035](rodadas/0035/README.md) | Fluxo | Do texto ao próximo símbolo com um cursor nativo | Ganho |
| [0034](rodadas/0034/README.md) | Saída | Escolher o próximo símbolo com os dois maiores escores e uma margem numérica | Ganho |
| [0033](rodadas/0033/README.md) | Fluxo | Antecipar a primeira escolha com margem de segurança numérica | Ganho |
| [0032](rodadas/0032/README.md) | Saída | Compactar a projeção de saída e medir a evolução desde o piloto | Ganho |
| [0031](rodadas/0031/README.md) | Pesos | Comprimir e reutilizar os pesos de cada símbolo gerado | Ganho |
| [0030](rodadas/0030/README.md) | Neurônio | Pesos de entrada em 16 bits e acumulação em 32 bits | Ganho |
| [0029](rodadas/0029/README.md) | Pesos | Agrupar os pesos de oito símbolos na saída | Sem ganho |
| [0028](rodadas/0028/README.md) | Saída | Projetar juntos os três últimos blocos de saída | Sem ganho |
| [0027](rodadas/0027/README.md) | Fluxo | Antecipar a leitura das posições escolhidas | Ganho |
| [0026](rodadas/0026/README.md) | Pesos | Agrupar os bytes que contêm instruções | Sem ganho |
| [0025](rodadas/0025/README.md) | Fluxo | Uma máscara de 64 bits até o primeiro símbolo | Ganho |
| [0024](rodadas/0024/README.md) | Treino | Interromper a validação de uma época | Sem ganho |
| [0023](rodadas/0023/README.md) | Treino | O efeito do marcador e da escolha da época | Ganho |
| [0022](rodadas/0022/README.md) | Pesos | Quando dispensar um marcador de ordem | Inconclusivo |
| [0021](rodadas/0021/README.md) | Neurônio | Cancelar só a decisão imediata | Ganho |
| [0020](rodadas/0020/README.md) | Memória | Duas decisões pendentes em dois bits | Sem ganho |
| [0019](rodadas/0019/README.md) | Treino | Menos memória ao preparar o treino | Ganho |
| [0018](rodadas/0018/README.md) | Treino | Menos passagens na atualização do treino | Ganho |
| [0017](rodadas/0017/README.md) | Fluxo | O custo de entregar a resposta em fluxo | Sem ganho |
| [0016](rodadas/0016/README.md) | Saída | Selecionar o próximo símbolo em dois blocos | Ganho |
| [0015](rodadas/0015/README.md) | Treino | Uma avaliação por grupo de regras equivalentes | Ganho |
| [0014](rodadas/0014/README.md) | Neurônio | Aprender a pista e sua operação em conjunto | Sem ganho |
| [0013](rodadas/0013/README.md) | Memória | Um bit que alterna ou permanece ligado | Sem ganho |
| [0012](rodadas/0012/README.md) | Treino | Menos memória temporária no treino | Ganho |
| [0011](rodadas/0011/README.md) | Pesos | Dois pesos em sete bytes | Sem ganho |
| [0010](rodadas/0010/README.md) | Neurônio | A posição da ação muda o resultado | Sem ganho |
| [0009](rodadas/0009/README.md) | Treino | Busca exata com interrupção antecipada | Ganho |
| [0008](rodadas/0008/README.md) | Neurônio | Seleção com um passo de contexto | Sem ganho |
| [0007](rodadas/0007/README.md) | Memória | Filtro de palavras pela magnitude dos vetores | Sem ganho |
| [0006](rodadas/0006/README.md) | Memória | Escala da memória de ordem em sequências longas | Sem ganho |
| [0005](rodadas/0005/README.md) | Fluxo | Soma e área em uma única passagem | Sem ganho |
| [0004](rodadas/0004/README.md) | Pesos | Compressão exata por dicionário de bytes | Sem ganho |
| [0003](rodadas/0003/README.md) | Treino | Parada do treino por perda de validação | Sem ganho |
| [0002](rodadas/0002/README.md) | Neurônio | Ativação por contraste entre duas entradas | Sem ganho |
| [0001](rodadas/0001/README.md) | Saída | Escolha do próximo símbolo por blocos | Sem ganho |
