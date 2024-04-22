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

### Variáveis e Funções

* Pokemon: Recebe os dados de um pokemon via apiGetPokemons [link aqui]

* isLoading: Variável de controle que tem seu valor verdadeiro depois que os dados de um pokemon é carregado. Controla quando os dados são exibidos na página

* apiError: Tem seu valor verdadeiro quando ocorre um erro de requisição da API e mostra uma imagem de Erro na página.

* totalStats() : Retorna a soma de todos os atributos base.

* urlPokemon : Armazena a url de requisição da API para um pokemon específico

*urlName: Armazena a url de requisição da API para uma especie específica de pokemon

*enviroments: Controla valoresa serem substituidos quando ocorre uma build

*playAudio(): Reproduz o audio do pokemon ao entrar

--







