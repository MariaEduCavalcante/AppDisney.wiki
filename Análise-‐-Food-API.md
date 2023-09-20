# `spoonacular API`
Criada para a obtenção de informações sobre diferentes receitas e restaurantes.
## Links
* [Acesso](https://spoonacular.com/food-api)
* [Documentação](https://spoonacular.com/food-api/docs)
## Métodos
Autenticação é necessária e a chave de acesso é gerada após o cadastrado. Será utilizado o método GET.
## endpoints
1. Search Recipes
> Retorna uma lista de receitas filtradas por diferentes parâmetros

`https://api.spoonacular.com/recipes/complexSearch`
* Parâmetro que será utilizado:

`titleMatch` : O texto que deverá conter no nome da receita

**Exemplo:**
`https://api.spoonacular.com/recipes/complexSearch?titleMatch=pasta`

***

## Dicionário de Dados

Key | Tipo | Funcionalidade
:----:|:------:|:-----:
id|Integer|id da receita
title|String|Nome da receita
image|String|URL de imagem
imageType|String|Tipo de Imagem