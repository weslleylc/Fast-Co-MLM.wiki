# TOOLBOX SSL-MLM
Com o intuito de avaliar empiricamente a eficiência dos métodos propostos, Co-MLM
e Fast Co-MLM, foi desenvolvida uma toolbox utilizando a linguagem MATLAB/OCTAVE
contendo as principais funcionalidades descritas na seção 3, ver [Dissertação](http://www.mdcc.ufc.br/teses-e-dissertacoes/doc_view/333-252-weslley-lioba-caldas).
## A.1 Estrutura da toolbox

A toolbox pode ser divida em três grandes blocos: objeto parametrizado,funções base
e funções utilitárias. O objeto parametrizado serve como forma de padronização aos usuários,
oferecendo um escopo de como utilizar todos os parâmetros e funções oferecidas pela toolbox de
forma simples e efetiva. As funções bases correspondem ao principal foco da toolbox, referindose
às funções FastCoMLM e CoMLM, responsáveis pela fase de treino e teste dos métodos
propostos, enquanto que as funções utilitárias trazem facilidades aos usuários da toolbox.

## A.2 Objeto parametrizado

A toolbox conta com uma gama de opções disponíveis aos usuários, de forma a
personalizar tanto o classificador MLM quanto os parâmetros do Co-Training. A seguir pode ser
vista uma lista das opções disponibilizadas, divididas em duas subseções.
### A.2.1 Opções para MLM

As opções de modelagem do algoritmo MLM são as mesmas disponibilizadas pela
ferramenta computacional do autor original, uma vez que para a implementação desta toolbox
utilizamos parte das funções fornecidas originalmente. O número de pontos de referência é o
único hiper parâmetro do MLM, porém, como disponibilizado na versão original, é possível
escolher o termo constante da matriz coeficientes de regressão B das matrizes de distâncias e o
seu fator λ de regularização. Em adicional, permiti-se também o tipo de seleção dos pontos de
referência. Fora isso, para o método Co-MLM, ainda são oferecidas duas funções de otimização
para o cálculo do problema de multilateração. Assim, são listados os seguintes parâmetros:
57
a) Parâmetro K: número de pontos de referência para o MLM. Por padrão, o valor
é de 10% do conjunto de dados total;
b) Parâmetro bias: valor constante de B. Por padrão o valor é igual a 0, ou seja, sem
constante;
c) Parâmetro λ: valor de regularização. Por padrão o valor do parâmetro é 0, ou
seja, sem regularização;
d) Parâmetro selectMethod: Método de seleção dos pontos de referência. Atribua
1, para usar o método de seleção aleatório, e 0, para o método k-medoids. Por
padrão usa-se 0;
e) Parâmetro type: tipo de método de otimização: usa-se fsolve para aplicar
Levenberg-Marquardt e lsq para aplicar o método de aproximação jacobiano. Por
padrão o método LM é preferido;

### A.2.2 Opções para Co-Training

O framework Co-Training opera com um número Q de iterações preestabelecido
pelo usuário. Outra opção relevante é o número de exemplos a serem rotulados, podendo este
ser especificado para ambos os métodos Fast Co-MLM e Co-MLM. Em adicional, a construção
das visões pode ser feita repetidas vezes utilizando-se o conjunto de validação para selecionar o
melhor conjunto de visões possível. Nesse caso, um número v de iterações será estabelecido,
representando o número de vezes em que o modelo construirá essas visões aleatoriamente.
Apesar de adotar-se o método de separação aleatória dos atributos, é possível, através de um
vetor, ordenar a posição dos atributos da forma que o usuário desejar, a única restrição é o fato
das visões terem tamanhos iguais. Como Co-Training recebe tanto dados rotulados quando dados
não rotulados, o parâmetro paramLabel definirá a porcentagem dos dados contendo rótulos.
Assim, são listados os seguintes parâmetros:

a) Parâmetro Q: número de iterações na fase Co-Training. Por padrão o valor é de
5 iterações;

b) Parâmetro n: número de exemplos por classe a serem rotulados por cada iteração.
Por padrão o valor é 1;

c) Parâmetro v: número de vezes em que o algoritmo dividirá aleatoriamente o
conjunto original de atributos em dois subconjuntos para formar as visões. Por
padrão o valor é 1;

d) Parâmetro permutationVector: vetor contendo a ordem dos atributos para cada
visão, de tal forma que a primeira metade corresponderá a primeira visão, e o
restante à segunda. Caso o vetor esteja vazio, a divisão será aleatória. Além disso
caso este vetor não seja nulo, o parâmetro v obviamente será definido como 1;

e) Parâmetro paramLabel: define a porcentagem de dados rotulados, podendo
ser um valor unitário ou um vetor contendo a quantidade de dados para cada
experimento. Por padrão a porcentagem é de 60%;

## A.3 Funções base

Nesta seção será descrito o uso das principais funções desenvolvidas nesta toolbox,
responsáveis por construir e avaliar os modelos propostos. Inicialmente tem-se a função FastCoMLM,
que recebe um objeto parametrizado e retorna um modelo avaliado. Nesta função
ambas as etapas, treino e teste são efetuadas e o modelo retornado contém todas as informações
necessárias, como taxa de acerto, matriz de confusão, tempo de execução dentre outras. Caso o
usuário deseje separar as fases de treino e teste, a função TrainFastCoMLM pode ser utilizada
para construir o modelo, enquanto que a função testnnMLM para avaliá-lo. É importante notar
que testnnMLM é também a função que avalia um modelo NN-MLM qualquer, não necessitando
de nenhuma função extra para avaliar FastCoMLM, uma vez que Co-Training em nada altera
o método NN-MLM. Apenas aumenta o número de dados rotulados disponíveis. As funções
CoMLM,TrainCoMLM e testMLM cumprem respectivamente as mesmas atribuições das
funções FastCoMLM,TrainFastCoMLM e testnnMLM, com a mudança de que o fazem para
Co-MLM. 

## A.4Funções utilitárias
Algumas funções, que normalmente não serão vistas pelo usuários, estarão disponí-
veis, como por exemplo, as funções de treino e teste dos algoritmos MLM e NN-MLM, bem
como a função que calcula o método de mínimos quadrados recursivamente. Porém, algumas
outras funções, como constructData, que serve para adequar o conjunto de dados aos termos
necessários (ver subseção A.6), serão de extrema utilidade. Além desta função, remap, que
calcula a distância entre uma matriz e os pontos de referência, e Sencoding, que transforma um
vetor unidimensional no sistema de codificação 1-por-S, estão disponíveis na toolbox. 

## A.5Base de dados de entrada

A base de dados utilizadas na toolbox tem uma estrutura a ser seguida, e para tal, é
fornecida uma função que adéque um conjunto de dados as especificações. A função constructData
retorna um conjunto de dados contendo 3 sub conjuntos: treino, teste e validação. Além
disso, cada sub conjunto conterá ao menos uma instância de cada classe, podendo opcionalmente
construir aleatoriamente quantos folds o usuário quiser, ou seja, caso o usuário escolha obter
10 folds, a função retornará um objeto contendo 10 conjuntos de dados de treino, teste e validação,
cujas instâncias foram escolhidas de forma aleatória. Para tal, a função constructData
transforma uma matriz lxc (l linhas por c colunas) de dados em que as primeiras c−1 colunas
representam os atributos, e a última coluna representa a variável resposta, no conjunto de dados
com as especificações/formatações necessárias. A Figura 8 apresenta um objeto com 10 folds
aleatoriamente divididos, com cada um deles contendo os conjuntos de treino, teste, e validação.
Outra importante observação é que a base de dados não rotulada U deve estar em conjunto com a
base de dados rotulada L. Neste caso, considera-se apenas os l primeiros exemplos como sendo
rotulados. Para simplificar o uso da toolbox, os exemplos não rotulados terão seu valor resposta
igual a zero.
