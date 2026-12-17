[Mini Cabs](../../README.md) / Rodada 0035 · Fluxo

# Do texto ao próximo símbolo com um cursor nativo

**Ganho.** Na réplica isolada, o consumo médio de CPU por resposta na API caiu de 19,03 para 6,62 microssegundos. A economia média pareada foi de 65,23% nos textos originais e de 55,04% nas variações com acentos, maiúsculas e pontuação. Frente à versão nativa com separação rápida por espaços, a economia foi de 17,62% nos originais. A CPU até o primeiro evento com encerramento caiu 63,69% frente à 0034. O conteúdo dos 672.052 eventos coincidiu em 24 mil avaliações por maior pontuação e 24 mil por amostragem. O pico médio de alocações por consulta rastreadas em Python caiu 62,44% nos originais. Os arquivos de pesos e o cursor do modelo mantiveram o tamanho.

## O que testamos

Medimos a CPU desde a entrada de texto até o gerador Python entregar a resposta. Usamos vinte redes sintéticas em quatro séries de cinco inicializações, com quarenta blocos pareados por rede e réplica em processos separados. Comparamos a integração da rodada 0034 com um gerador Python otimizado, uma ponte que devolve índices e duas formas de produzir os eventos em código nativo. Conferimos cancelamentos, acentos, pontuação, amostragem e a entrega HTTP local.

## Modelo e cálculo

Mantivemos o cálculo do modelo e o treinamento da rodada anterior. A interface lê o texto normalizado palavra por palavra, consulta o mesmo vocabulário e registra os índices sem construir listas intermediárias em Python. O iterador de CPython mantém o cursor do modelo e produz apenas o evento pedido. Contadores em uma versão de teste confirmaram que cancelar a geração interrompe o cálculo das escolhas seguintes.

## Até onde vai o resultado

As entradas originais continham apenas letras minúsculas e espaços. A variação com acentos conservou os mesmos índices. A RAM total do processo não mostrou queda consistente. A seção de código da biblioteca cresceu 5.828 bytes. Em três medições com o cliente HTTP em outro processo, as economias médias até a última linha foram de 8,26%, 10,26% e 9,62%. Em duas séries das medições iniciais, o intervalo de 95% incluiu zero. Não houve confirmação uniforme de ganho no cliente. Os testes usam uma máquina, uma consulta ativa por vez e tarefas sintéticas. Não medem inteligência geral.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
