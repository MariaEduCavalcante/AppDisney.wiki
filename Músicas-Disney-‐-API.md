> Desenvolvida por Maria Eduarda Cavalcante

A API de Músicas da Disney é pensada para manter controle de músicas dos stúdios Disney, assim como os filmes em que elas aparecem e seus compositores. Sendo possível consultar todas as informações já presente, cadastrar novas composições e compositores, além de atualizar os filmes já vistos e as músicas favoritas.

`Resposta em formato JSON`

# Métodos Gerais
* GET : Permite a consulta de dados.
* POST : Permite cadastrar novos dados como, por exemplo, adicionar uma nova música à tabela de músicas.
* PUT : Permite atualizar algum dado como, por exemplo, atualizar a avaliação de um filme. 

# Diagrama de Classe
![MusicDisney drawio (2)](https://github.com/MariaEduCavalcante/AppDisney/assets/101808675/b14d98ae-967c-483d-b23b-7580b230762e)

# MER
![mer drawio](https://github.com/MariaEduCavalcante/AppDisney/assets/101808675/14bb42e3-756c-44ca-beb2-aac617ee78ee)

# Banco de Dados
![db](https://github.com/MariaEduCavalcante/AppDisney/assets/101808675/ab1fe37d-f396-448a-a475-02caab9de5cf)

***
# Rotas
Rotas para interagir e fazer mudanças nas tabelas.
* ## Song
Método | Endpoint | Funcionalidade
:----:|:------:|:-----:
GET| |Consultar um música específica 
GET| |Consultar músicas por um filme
POST| |Adicionar uma nova música
PUT| |Atualizar a posição de uma música específica

* ## Film
Método | Endpoint | Funcionalidade
:----:|:------:|:-----:
GET| |Consultar um filme específica 
GET| |Consultar filmes pelo estilo
PUT| |Atualizar a avaliação de um filme específico

* ## Composer
Método | Endpoint | Funcionalidade
:----:|:------:|:-----:
GET| |Consultar um compositor específico
POST| |Adicionar um novo compositor



