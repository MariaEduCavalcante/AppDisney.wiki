# `Disney API`
Criada pela engenheira de software Manu Castrillon, para a obtenção de informações sobre os personagens da Disney.
## Links:
* [Acesso](https://api.disneyapi.dev/)
* [Documentação](https://disneyapi.dev/docs/)
## Métodos
Autenticação não é necessária e será utilizado o método GET.
## endpoints
1. getAllCharacters
> Retorna a lista de todos os personagens disponíveis

`https://api.disneyapi.dev/characters`
* Parâmetros disponíveis:

`page` : O número da página que deseja. Padrão = 1

`pageSize` : O número de itens por página. Padrão = 50

**Exemplo:**
`https://api.disneyapi.dev/characters?page=2&pageSize=1`

***

2. getOneCharacter
> Retorna informações sobre um personagem utilizando o id

`https://api.disneyapi.dev/characters/:id`
* Parâmetro disponível:

`:id` : O id do personagem desejado. 

**Exemplo:**
`https://api.disneyapi.dev/characters/308`

***

3. filterCharacter
> Filtra um personagem específico por meio dos parâmetros. 

`https://api.disneyapi.dev/character?queryParams`
* Parâmetros disponíveis:

`name` : Nome do personagem

`films` : Nome de filme

`shortFilms` : Nome do curta-metragem

`tvShows` : Nome de programa de televisão

`videoGames` : Nome de jogo

`parkAttractions` : Nome de atração nos parques temáticos

`allies` : Nome de aliados do personagem

`enemies` : Nome de inimigos do personagem

**Exemplo:**
`https://api.disneyapi.dev/character?name=Pumba`

## Dicionário de Dados

Key | Tipo | Funcionalidade
:----:|:------:|:-----:
_id|Integer|id do personagem
name|String|Nome
films|[String]|Nome dos filmes
shortFilms|[String]|Nomes dos curtas metragens
tvShows|[String]|Nomes de programas de Tv
videoGames|[String]|Nomes de jogos
parkAttractions|[String]|Nomes de atrações em parques temáticos
allies|[String]|Nome de aliados
enemies|[String]|Nome de inimigos
imageUrl|String|URL de imagem
url|String|URL do personagem `https://api.disneyapi.dev/characters/:id`