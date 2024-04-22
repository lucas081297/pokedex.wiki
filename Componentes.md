Os componentes são divididos em:

* DetailsCompareComponent
* HeaderComponent
* PokeListComponent
* PokeListCompareComponent
* PokeSearchComponent

# DetailsComponent

## Variáveis, Funções e Métodos

* urlPokemon : Armazena a url de requisição da API para um pokemon específico

* urlName: Armazena a url de requisição da API para uma especie específica de pokemon

* compareSection: Armazena o elemento HTML da section

* playAudio(): Reproduz o audio do pokemon ao entrar

* pokemon: Recebe os dados de um pokemon via apiGetPokemons

* isLoading: Variável de controle que tem seu valor falso depois que os dados de um pokemon é carregado. Controla quando os dados são exibidos na página

* apiError: Tem seu valor verdadeiro quando ocorre um erro de requisição da API e mostra uma imagem de Erro na página.

* enviroments: Controla valoresa serem substituidos quando ocorre uma build

* totalStats() : Retorna a soma de todos os atributos base.

* pokestats: Armazena o uma lista do elemento 'pokestats'

* id: Armazena o id do pokemon

* startBattle: Controla a animação e sons da batalha.

* winner: Armazena o id do pokemon vencedor

* detailsEvent: Envia a soma dos atributos base de cada pokemon

* endBattle: Controla quando a batalha acaba. Tem seu valor verdadeiro após o termino da batalha.


# PokeHeader

## Variáveis, Funções e Métodos

--


# PokeListComponent

## Variáveis, Funções e Métodos

* getAllPokemons: Recebe um Array com todos os pokemons

* setAllPokemons: Recebe um Array com todos os pokemons

* apiError: Tem seu valor verdadeiro quando ocorre um erro de requisição da API e mostra uma imagem de Erro na página.

* enviroments: Controla valoresa serem substituidos quando ocorre uma build

* getSearch(): Filtra o Array de pokemons conforme o valor do input


# PokeListCompareComponent

## Variáveis, Funções e Métodos

* choiseEvent: Emite um evento de escolha do componente para o CompareComponent.

* pokeChoise: Recebe o id do pokemon escolhido

* getAllPokemons: Recebe um Array com todos os pokemons

* setAllPokemons: Recebe um Array com todos os pokemons

* pokeTarget: Armazena um Elemento HTML do Pokemon selecionado.

* getSearch(): Filtra o Array de pokemons conforme o valor do input.

* pokeSelect(): Estiliza, define o pokeTarget e emite um choiseEvent.


# PokeSearchComponent

## Variáveis, Funções e Métodos

* emmitSearch(): Emite uma string para os componentes Pai


