<h1 align="center">Bem Vindo ao Paradigmas das Linguagens da Programação wiki!</h1>
<br>

<h1 align="center">Conteúdo Apresentado</h1>
<br>
<p align="center">Essa wiki é uma resenha da palestra da Anjana Vakil, que aconteceu JSUnconf.</p>
<br>
<p align="center">Nessa Wiki são apresentados os conceitos de programação funcional em JavaScript e tópicos que irão lhe ajudar a entender melhor sobre cada caso e coisas que você deve observar ao começar a utilizar para ter mais fluidez ao usar programação funcional.</p>
<br>
<h3 align="center">O que é Programação Funcional?</h3>
<p align="center">Programação funcional é um paradigma de programação, mindset o qual você pode adotar para ter um melhor desempenho na hora da construção de seus códigos.</p>
<br>
<p align="center">Está englobado dentro de programação funcional os seguintes tópicos:</p>

* Estilo de Código
* Organização do código
* Escritura do código
* Abordagem de Projetos

<h2 align="center">Conceitos Apresentados</h2>
<h3 align="center">Por que programação funcional em JavaScript?</h3>
<br>
> JavaScript orientado a objetos é algo que pode ser muito confuso para a maioria das pessoas e ai que acaba entrando o JavaScript funcional, que acaba sendo menos complicado e fácil de entender. Existem diversos programadores já utilizando js funcional, e também existem diversas bibliotecas as quais acabam facilitando muito o seu entendimento sobre o assunto.<br>
> A primeira coisa que devemos observar é sobre fazer tudo no nosso programa em funções, e quando falamos em funções devemos pensar como algo que é recebido na entrada e retornado na saída.<br>
> Uma das coisas mais importante sobre programação funcional é evitar efeitos colaterais. 

***

<h3 align="center">O que é um efeito colateral?</h3>
<br>
> Um efeito colateral nesse caso, é basicamente alguma coisa que a função possa fazer que não seja computar a saída a partir das entradas as quais foram fornecidas, ou seja, fazer alguma coisa que não esteja relacionado a retornar uma saída. Também temos o caso de em sua função você utilizar uma variável a qual foi definida globalmente para computar a sua saída. Desta forma não estamos dependendo apenas da entrada da função, mas também da variável global, o que acaba não sendo uma função pura.<br>
> Então devemos pensar que você quer apenas que a função pegue a entrada e retorne a saída sem envolver outras coisas.

***

<h3 align="center">Funções de Ordem Superior</h3>
</br>
> Basicamente é a utilização de funções que podem usar outras funções como entrada, ou então uma função que pode retornar outra como saída. Desta forma, as funções estão sendo tratadas como objetos, e isso é uma coisa que aparece bastante na programação funcional. 

***

<h3 align="center">Coisas que devemos evitar</h3>
<br>
> Nós devemos evitar usar for, while dentre outras. Ao invés de utilizar elas nós podemos usar funções de ordem superior, que seriam, Map, Reduce e Filter. Elas recebem como entrada não apenas a lista que você quis fazer, mas a função a qual você irá aplicar a ela.
<br>
Exemplo:
<br>
> Quando vamos fazer um jantar, nós compramos todos os ingredientes e temos que corta-los para o jantar, normalmente nós iriamos ter uma função fatiar ou cortar, que iria ser aplicada para cada item da lista de ingredientes a qual devem ser cortados. No estilo funcional podemos utilizar o Map, que a gente daria a lista de ingredientes e a função picar, desta forma ela nos retornaria uma lista onde tudo foi picado. Após isso nós temos a função Reduce, a qual iria combinar todos os itens de uma lista em camadas, ou seja combinar os ingredientes de forma certa para criar um ótimo jantar. Por fim nós temos o Filter, digamos que alguém da sua família é alérgico a cebola, então podemos usar Filter para garantir que a cebola não passe pelo filtro e não esteja no jantar dessa pessoa.

***

<h3 align="center">Mutação de Dados</h3>
<br>
> Devemos evitar a alteração de objetos e ter mais coisas imutáveis. Com a alteração de dados podemos ter mais bugs no código devido a alteração em certa parte do código, trocando algum dado de uma lista ou outras coisas, e acabar tendo dificuldade para encontrar a origem, pois em um lugar o dado está correto no outro ele já está alterado e acaba atrapalhando o resultado.<br>
> Então é sempre recomendável pensar que todos os dados são imutáveis.

***

<h3 align="center">Estrutura de Dados Persistentes</h3>
<br>
> Quando tratamos matrizes e coisas como imutáveis, vamos chegar a um ponto que teremos varias cópias de tudo como vimos na mutação de dados.<br> 
> Então se temos uma matriz com 3 valores e desejamos trocar o ultimo valor, normalmente a gente apenas se livraria do ultimo valor e substitui-lo pelo valor novo que desejamos naquele local. Ao invés disso nós podemos apenas copiar a matriz anterior com os seus primeiros dois dados e substituir o ultimo dado, mas se observamos agora temos duas matrizes para armazenar o que acaba levando mais tempo.<br>
> Utilizando a estrutura de dados persistente, ao invés de criar uma nova lista, nós podemos manter a lista e criar um nó no final dela com o novo dado que desejamos, e quando queremos colocar o novo dado no lugar de algum da matriz original, nós devemos chamar os valores da matriz normal que queremos mais o dado que está armazenado no nó. Assim, não necessitamos criar uma lista totalmente nova que acaba, e isso se denomina compartilhamento estrutural.

***

<h3 align="center">Utilidade Prática dos Conceitos Apresentados</h3>
<p align="center">Esses conceitos são de bastante importância para que você possa começar na programação funcional e ter uma boa evolução, tendo em vista que a programação funcional é algo que vem aumentando a cada dia que passa, devido a sua organização, construção e forma de pensar a qual colabora para o seu código tanto em quesitos de bugs, como na estruturação para ume melhor visualização e rapidez.</p>

***

<h3 align="center">Bibliotecas</h3>
<p align="center">Algumas bibliotecas que irão te ajudar em programação funcional.</p>

* Mori<br>
link: http://swannodette.github.io/mori/
<br>

* Immutable.js<br>
link: https://facebook.github.io.immutable-js/
<br>

* Underscore<br>
link: http://underscorejs.org/
<br>

* Ramda<br>
link: https://ramdajs.com
<br>

* Lodash<br>
link: http://ramdsajs.com/
<br>
<p align="center">Feito por: <a href="https://github.com/felipecal">Felipe Caldas</a></p>