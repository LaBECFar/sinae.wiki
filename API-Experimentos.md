## Listagem de Experimentos
<pre>GET /experimento</pre>
Authorization: Bearer Token

## Novo Experimento
<pre>POST /experimento</pre>
Authorization: Bearer Token<br>
Body: codigo, label

## Detalhes do Experimento
<pre>GET /experimento/{id}</pre>
Authorization: Bearer Token

## Atualizar Experimento
<pre>PUT /experimento/{id}</pre>
Authorization: Bearer Token<br>
Body: codigo, label

## Remover Experimento
<pre>DELETE /experimento/{id}</pre>
Authorization: Bearer Token