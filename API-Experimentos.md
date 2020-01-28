## Listagem de Experimentos
`GET /experimento`<br>
Authorization: Bearer Token

***

## Novo Experimento
`POST /experimento`<br>
Authorization: Bearer Token

|Body|Descrição|
|---|---|
|codigo|Código de um experimento|
|label|Título para identificar experimento|

***

## Detalhes do Experimento
`GET /experimento/{id}`<br>
Authorization: Bearer Token<br>

`GET /experimento/codigo/{codigo}`


***

## Atualizar Experimento
`PUT /experimento/{id}`<br>
Authorization: Bearer Token<br>

|Body|Descrição|
|---|---|
|codigo|Código de um experimento|
|label|Título para identificar experimento|

***


## Remover Experimento
`DELETE /experimento/{id}`<br>
Authorization: Bearer Token