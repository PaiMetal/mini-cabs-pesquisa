# Mini Cabs

**Pesquisa experimental sobre geração de texto em processadores locais.** Quanto podemos reduzir o tamanho dos pesos sem prejudicar as respostas ou aumentar o trabalho do processador?

O Mini Cabs combina um cálculo de ordem chamado N1 com uma rede recorrente e atenção ao histórico. As fichas públicas registram os resultados, os controles usados em cada comparação, as equações testadas e os limites das conclusões.

[Modelo de português](#modelo-de-português) · [Pesos compactos](#pesos-compactos) · [Resultados por rodada](#resultados-por-rodada)

## Mini Cabs Leve

O pacote de português reúne os pesos e os vocabulários em **266.736 bytes**. O leitor local calcula as projeções diretamente com códigos compactos e mantém três matrizes do contexto em precisão maior. Uma camada opcional guarda correções confirmadas em pesos separados por perfil.

| Medida | PT01 calibrada | Leitor leve |
| --- | ---: | ---: |
| Pacote em disco | 294.486 bytes | 266.736 bytes |
| Bits por parâmetro incluindo o pacote | 2,241 | 2,030 |
| Pesos residentes | 4.205.188 bytes | 392.889 bytes |
| CPU por resposta sem histórico | 1,074 ms | 0,469 ms |
| CPU por resposta com 205 trocas | 12,083 ms | 9,178 ms |

As medianas são de um Apple M1 e excluem a camada opcional. O leitor reproduziu os eventos da versão anterior em 628 casos, inclusive seus erros de linguagem. A compactação reversível explica a economia no arquivo. A implementação nativa explica a maior parte da redução de tempo e de memória. No mesmo leitor nativo, abrir o arquivo menor custou 6,15 ms de CPU, contra 0,93 ms para o anterior.

[Compactação reversível](rodadas/PT03/README.md) · [Leitor e controle de tempo](rodadas/PT04/README.md) · [Validação ampliada](rodadas/PT05/README.md) · [Treino por perfil](rodadas/PT06/README.md)

## Última rodada em português

[**PT12 · Recuperação de definições em pesos persistentes por perfil**](rodadas/PT12/README.md) · Ganho

O modelo recuperou dez palavras e as oito definições extraídas após a reabertura. Não houve ativações nos vinte controles. As 45 revisões passaram. O acervo ocupou 94.208 bytes, dos quais 86.282 foram pacotes de pesos e 7.926 foram índice e estrutura. As medianas de CPU foram 23,13 ms por ajuste e 1,43 ms por leitura positiva.

## Modelo de português

A série PT-BR começa com uma rede de **1.051.297 parâmetros** treinada do zero para diálogos curtos em português brasileiro. A entrada combina palavras e trechos de três caracteres. O motor emite um símbolo por vez, com 1.666 códigos de saída e um mecanismo que permite copiar palavras da pergunta ou de mensagens anteriores.

### Como o N1 registra a ordem

Cada vetor de 96 coordenadas forma 48 pares. O N1 mantém uma soma **A** e uma área orientada **D** em cada par. O símbolo ∧ representa o determinante dos dois vetores no plano. A cada posição, o cálculo de área usa a soma anterior e o novo par **x**. Nesta versão, o fator de desconto **ρ** vale ½.

![Atualização da área orientada e da soma do N1](equacoes/estado.svg)

Partindo de zero, os pares (1, 0) e (0, 1) produzem a soma (1, 1) em qualquer ordem. A área final vale +1 numa ordem e −1 na outra. Esse cálculo distingue algumas sequências com a mesma soma. Sequências distintas ainda podem chegar ao mesmo estado.

![Leitura da soma e da área com sinais opostos nas duas coordenadas](equacoes/leitura.svg)

Na geração, **ℓ** representa o sinal local do início da resposta ou do símbolo anterior. **t** conta os vetores acumulados e **m** conta os pares de posições, com mínimo de um. A ativação SiLU atua sobre as duas componentes da leitura. A partir do segundo passo, o retorno do símbolo anterior também alimenta a soma e a área depois de um giro de 90 graus.

### Como uma resposta é gerada

| Componente | Função |
| --- | --- |
| Atenção | Compara a representação da pergunta com as chaves das palavras do histórico e calcula uma média ponderada. Uma porta aprendida regula a contribuição dessa média. |
| Unidade recorrente com portas (GRU) | Começa com o contexto da pergunta e do histórico. A cada passo, combina seu estado anterior com o sinal local e a ativação do N1. |
| Saída | Compara as pontuações dos códigos do vocabulário e das posições que podem ser copiadas. A geração termina no código de fim ou no limite de 48 símbolos. |

O modelo recebe as trocas anteriores, mas agrupa na mesma faixa de idade todas as mensagens de sete ou mais trocas atrás. Isso dificulta distinguir qual informação veio por último. Uma palavra copiada retorna ao gerador com um código genérico. A conversa não atualiza os pesos automaticamente.

## Pesos compactos

Na [rodada PT01](rodadas/PT01/README.md), dois bits selecionam um dos níveis −3, −1, +1 e +3. Um segundo código de dois bits escolhe a escala compartilhada por um bloco de oito ou 16 coeficientes. O arquivo completo ocupa **2,24 bits por parâmetro**, em média, incluindo escalas, vetores auxiliares em 16 bits, vocabulários e metadados.

![Grade de quatro níveis, escolha da escala e perda de calibração do N1 PT-BR](rodadas/PT01/equacao.svg)

Na fórmula, **k** seleciona a escala e **q** seleciona o nível de cada coeficiente. A calibração combina o erro em relação aos alvos de treino e a divergência em relação às previsões da rede original. A ficha PT01 apresenta as constantes e as condições do ensaio.

| Versão na PT01 | Pessoa verbal | Posse | Correção | Respostas idênticas à referência |
| --- | ---: | ---: | ---: | ---: |
| Referência de 32 bits | 15/16 | 5/8 | 5/8 | 48/48 |
| Compacta direta | 15/16 | 5/8 | 6/8 | 29/48 |
| Compacta calibrada | 15/16 | 4/8 | 4/8 | 31/48 |

As três primeiras colunas medem a presença do termo esperado, inclusive a acentuação. A última compara o texto inteiro e inclui 16 perguntas adicionais de conversa livre. Reproduzir uma resposta errada da referência também conta como igualdade. A abertura do pacote PT01 restaura os pesos em 32 bits na memória. O tamanho do arquivo, a memória em uso e o tempo de processamento são medidas distintas.

## Variantes históricas

Os **filtros de três bits** pertencem a experimentos anteriores. Nessas variantes, os três bits menos significativos de uma coordenada selecionavam uma entre oito operações sobre a entrada. A série PT-BR começou sem esse filtro. A [porta de contraste da rodada 0002](rodadas/0002/README.md) também é uma variante histórica.

## Como ler os resultados

As rodadas numéricas e a série PT-BR têm numeração independente. A tabela segue a ordem de publicação, da mais recente para a mais antiga. Cada ficha registra seu escopo. Algumas descrevem hipóteses descartadas.

* **Ganho** indica confirmação no ensaio descrito. Na série numérica, o critério de referência é economia de pelo menos 5% em uma medida principal ou melhora de dois pontos percentuais em qualidade, sem regressão relevante nos controles da rodada.
* **Sem ganho** indica que a hipótese falhou em um critério, mesmo quando outra medida melhorou.
* **Inconclusivo** indica que a evidência disponível não permite decidir.

Os conjuntos de teste e modelos variam entre rodadas. Os percentuais de rodadas diferentes não se somam. Os resultados locais ainda não demonstram capacidade geral de diálogo nem superioridade sobre outras arquiteturas.

## Resultados por rodada

**66 rodadas** · 34 com ganho · 26 sem ganho · 6 com resultado inconclusivo

| Rodada | Frente | Experimento | Decisão |
| ---: | --- | --- | --- |
| [PT12](rodadas/PT12/README.md) | Memória | Recuperação de definições em pesos persistentes por perfil | Ganho |
| [PT11](rodadas/PT11/README.md) | Saída | Separação entre perguntas de estudo e iniciativas na conversa | Inconclusivo |
| [PT10](rodadas/PT10/README.md) | Treino | Intenção de resposta com oito classes e contexto de diálogo | Inconclusivo |
| [PT09](rodadas/PT09/README.md) | Memória | Recuperação de palavras após leitura e ajuste local | Ganho |
| [PT08](rodadas/PT08/README.md) | Treino | Escolha adaptativa de temas com recompensas simuladas | Ganho |
| [PT07](rodadas/PT07/README.md) | Treino | Perguntas e intenções de estudo com um segundo N1 | Inconclusivo |
| [PT06](rodadas/PT06/README.md) | Treino | Correções supervisionadas em pesos separados por perfil | Inconclusivo |
| [PT05](rodadas/PT05/README.md) | Saída | Desempate consistente para nomes repetidos em históricos longos | Ganho |
| [PT04](rodadas/PT04/README.md) | Saída | Leitura nativa de blocos compactos na geração em português | Ganho |
| [PT03](rodadas/PT03/README.md) | Pesos | Compactação reversível por bloco e por coluna | Ganho |
| [PT02](rodadas/PT02/README.md) | Pesos | Onze tentativas de reduzir níveis e escalas sem retreinar | Sem ganho |
| [PT01](rodadas/PT01/README.md) | Pesos | Pesos de dois bits e calibração do N1 para português | Inconclusivo |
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
