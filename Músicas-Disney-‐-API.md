> Desenvolvida por Maria Eduarda Cavalcante

A API de Músicas da Disney é pensada para manter controle de músicas dos stúdios Disney, assim como os filmes em que elas aparecem e seus compositores. Sendo possível consultar todas as informações já presente, cadastrar novas composições e compositores, além de atualizar os filmes já vistos e as músicas favoritas.

`Resposta em formato JSON`

# Métodos Gerais
* GET : Permite a consulta de dados.
* POST : Permite cadastrar novos dados como, por exemplo, adicionar uma nova música à tabela de músicas.
* PUT : Permite atualizar algum dado como, por exemplo, atualizar a avaliação de um filme. 

# Diagrama de Classe
![MusicDisney drawio (5)](https://github.com/MariaEduCavalcante/AppDisney/assets/101808675/5afad72d-95e7-4168-82b4-9a80b9d1fe7b)

# MER
![mer drawio (1)](https://github.com/MariaEduCavalcante/AppDisney/assets/101808675/a5edbfef-384f-4beb-aab9-47fb6842ce1c)


# Banco de Dados
![db](https://github.com/MariaEduCavalcante/AppDisney/assets/101808675/ab1fe37d-f396-448a-a475-02caab9de5cf)

***
# Rotas
Rotas para interagir e fazer mudanças nas tabelas.
* ## Song
Método | Endpoint | Funcionalidade
:----:|:------:|:-----:
GET| |Consultar todas as músicas
GET| |Consultar músicas por um filme

* ## Film
Método | Endpoint | Funcionalidade
:----:|:------:|:-----:
GET| |Consultar todos os filmes
GET| |Consultar filmes pela categoria
PUT| |Atualizar a avaliação de um filme específico

* ## Composer
Método | Endpoint | Funcionalidade
:----:|:------:|:-----:
GET| |Consultar todos com compositores
GET| |Consultar um compositor específico por nome
POST| |Adiciona um novo compositor

* ## Favorites
Método | Endpoint | Funcionalidade
:----:|:------:|:-----:
GET| |Consultar todos os favoritos
PUT| |Atualizar a música de determinada posição

* ## MusicVideo
Método | Endpoint | Funcionalidade
:----:|:------:|:-----:
GET| |Consultar os Videos Clipes por nome 



