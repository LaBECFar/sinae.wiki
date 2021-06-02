|Campos|Descrição|
|---|---|
|id|ID usado para identificação do tipo de metadado|
|nome|Nome do tipo de metadado |
|descricao|Observações relacionadas ao tipo de metadado|

## Listagem de tipos
<pre><b>GET /tipo-metadado</b>
Authorization: Bearer Token</pre>


## Detalhes do tipo
<pre><b>GET /tipo-metadado/{id}</b>
Authorization: Bearer Token</pre>


## Novo tipo de metadado
<pre><b>POST /tipo-metadado</b>
Authorization: Bearer Token
Body: nome, descricao</pre>


## Atualizar tipo de metadado
<pre><b>PUT /tipo-metadado/{id}</b>
Authorization: Bearer Token
Body: nome, descricao</pre>


## Remover tipo de metadado
<pre><b>DELETE /tipo-metadado/{id}</b>
Authorization: Bearer Token</pre>