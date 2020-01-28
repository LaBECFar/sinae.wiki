|Campos|Descrição|
|---|---|
|codigo|Código de um experimento|
|label|Título para identificar experimento|

## Listagem de Experimentos
<pre><b>GET /experimento</b>
Authorization: Bearer Token</pre>


## Novo Experimento
<pre><b>POST /experimento</b>
Authorization: Bearer Token
Body: codigo, label</pre>


## Detalhes do Experimento
<pre><b>GET /experimento/{id}</b>
Authorization: Bearer Token</pre>
<pre><b>GET /experimento/codigo/{codigo}</b></pre>


## Atualizar Experimento
<pre><b>PUT /experimento/{id}</b>
Authorization: Bearer Token
Body: codigo, label
</pre>


## Remover Experimento
<pre><b>DELETE /experimento/{id}</b>
Authorization: Bearer Token</pre>