Os serviços são dividos em:

* PokeApiService
* PokeDataApiService

# PokeApiService

Essa classe é referente a [PokeApi](https://pokeapi.co/)

## Variáveis, Funções e Métodos

* url: Armazena o url de requisição para a PokeAPI
* apiListAllPokemon(): Faz duas requisições e junta os resultados do mesmo Pokemon em um Array de Objeto com 151 Pokemons.
* apiGetPokemons(): Faz uma requisição listando os pokemons, cada um com sua url, id e nome.

# PokeDataApiService

## Variáveis, Funções e Métodos

* url: Armazena o url de requisição para a PokedexAPI
* apiGetPokemons(): Faz uma requisições e retona uma Array de objeto com todos os pokemons.
* apiGetPokemon(): Faz uma requisição retornando um pokemon específico, com sua id, nome e quantidade de vitórias.
* apiEditPokemon(): Faz um requisição editando um atributo de um pokemon.