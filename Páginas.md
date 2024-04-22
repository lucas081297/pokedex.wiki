# Páginas

As páginas existentes são:

* Home
* Details
* Compare
* Analytics

## Home

Aqui é onde podem ser visualizados todos os pokemons: seus tipos, sua 'sprite' e seu nome.
Selecionando um pokemon ocorre um redirecionamento para Details

### Componentes

* Header
* Poke-List

### Variáveis e Funções

--

## Details

Aqui é onde podem ser visualizados todas as estatísticas de um pokemon

### Componentes

* Header

### Variáveis, Funções e Metodos

* Pokemon: Recebe os dados de um pokemon via apiGetPokemons [link aqui]

* isLoading: Variável de controle que tem seu valor falso depois que os dados de um pokemon é carregado. Controla quando os dados são exibidos na página

* apiError: Tem seu valor verdadeiro quando ocorre um erro de requisição da API e mostra uma imagem de Erro na página.

* totalStats() : Retorna a soma de todos os atributos base.

* urlPokemon : Armazena a url de requisição da API para um pokemon específico

* urlName: Armazena a url de requisição da API para uma especie específica de pokemon

* enviroments: Controla valoresa serem substituidos quando ocorre uma build

* playAudio(): Reproduz o audio do pokemon ao entrar

* getPokemon(): Executa a obtenção dos dados do pokemon e o audio

--

## Compare

Aqui é onde dois pokemons podem ser comparados. O vencedor é o que possui o maior soma dos status base

### Componentes

* Header
* PokeListCompare
* DetailsCompare

### Variáveis, Funções e Metodos

* firstChosen: Recebe o id do pokemon selecionado na primeira coluna

* secondChosen: Recebe o id do pokemon selecionado na segunda coluna

* firstChosenSum: Recebe a soma total dos atributos do pokemon 1

* secondChosenSum: Recebe a soma total dos atributos do pokemon 2

* vs: Controla a exibição do botão que inicia a comparação

* setAllPokemons: Recebe um Array com todos os pokemons

* apiError: Tem seu valor verdadeiro quando ocorre um erro de requisição da API e mostra uma imagem de Erro na página.

* enviroments: Controla valoresa serem substituidos quando ocorre uma build

* battleStart: Controla a exibição da animação de batalha.

* blinkScreen: Controla a animação de piscar a tela apos pressionar o botão de comparação

* winner: Armazena o id do pokemon vencedor

* audio: Armazena um elemento de audio

* refresh(): Recarrega os componentes da página

* handleChoises():  Recebe um evento de escolha do componente PokeListCompare , armazena os dados e libera o botão de comparação caso os pokemons sejam diferentes.

* handleBattle(): Inicia o audio e  animação de batalha e define battleStart como verdadeiro

* finishBattle(): Verifica quem é o vencedor, reproduz o audio de vitória, ajusta a quantidade de vitórias do pokemon vencedor

--

## Analytics

Aqui são mostrados os top campeões de batalhas

### Componentes

* Header

### Variáveis, Funções e Metodos

* isLoaded: Variável de controle que tem seu valor verdadeiro depois que os dados de um pokemon é carregado. Controla quando os dados são exibidos na página

* apiError: Tem seu valor verdadeiro quando ocorre um erro de requisição da API e mostra uma imagem de Erro na página.

* getAllPokemons: Recebe um Array com todos os pokemons

* setTopPokemons: Recebe um Array com os 8 maiores pokemons vencedores de batalhas

* setChampionsPokemon: Recebe um Array com os 3 maiores pokemons vencedores de batalhas

* url: Armazena a url de requisição para a API

* handleImages(): Obtem os dados dos pokemons vencedores juntando os objetos das duas API's

--





