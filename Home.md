Welcome to the ControleCombustivel wiki!

O portfólio em questão é capaz de realizar a leitura de um arquivo de entrada que descreve um relatório de automóveis e rotas agendadas e devolve um relatório com a média de consumo de combustível de cada automóvel para cada dia.

Layout do arquivo de entrada:
1.    A primeira linha possui um número inteiro "S" com a quantidade de veículos
2.    A partir da segunda linha do arquivo, o seguinte padrão se repetirá "S" vezes:
2.1   Haverá uma linha com um número inteiro "C", um espaço e um número inteiro com o consumo médio do carro (km/l)
3     Uma linha em branco para determinar o fim do bloco
4     Uma  nova linha com um número inteiro "D" com a quantidade de dias do relatorio
5.    A partir da proxima linha do arquivo, o seguinte padrão se repetirá "D" vezes:
5.1   Uma linha com um inteiro "C" referente ao código do veículo do item 2.1
5.2   Uma linha com um número inteiro "N" com o número de rotas 
5.3   Um padrão se repetirá "N" vezes
5.3.1 Um número inteiro com o código da cidade, seguido de um espaço em branco e um número inteiro com a kilometragem a partir do ponto anterior
5.4   Uma linha em branco para determinar o fim do bloco

Layout do arquivo de saída:
1.    A primeira linha possui um número inteiro "D" com a quantidade de dias do relatorio
2.    A partir da segunda linha do arquivo, o seguinte padrão se repetirá "D" vezes:
2.1   Um número inteiro com o código do veículo (do arquivo de entrada), seguido de um espaço em branco e um número
      fracionário, com 2 casas decimais, com a média do consumo total do veículo no dia.
2.3   Uma linha em branco para determinar o fim do bloco
