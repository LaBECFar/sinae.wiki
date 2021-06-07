|Campos|Descrição|
|---|---|
|id|ID usado como chave para identificação da placa|
|label|Título para identificar placa|
|experimentoCodigo|Código do experimento vinculado a placa|
|pocos|Array de poços, cada poço é um objeto que possúi metadados próprios|

## Listagem de placas
<pre><b>GET /placa</b>
Authorization: Bearer Token</pre>


## Detalhes da placa
<pre><b>GET /placa/{id}</b>
Authorization: Bearer Token</pre>


## Nova placa
<pre><b>POST /placa</b>
Authorization: Bearer Token
Body: label, experimentoCodigo, pocos (opcional)</pre>


## Atualizar placa
<pre><b>PUT /placa/{id}</b>
Authorization: Bearer Token
Body: label, experimentoCodigo, pocos (opcional)</pre>


## Remover placa
<pre><b>DELETE /placa/{id}</b>
Authorization: Bearer Token</pre>


## Exportar metadados da placa
<pre><b>PUT /placa/{id}/export-metadados</b>
Authorization: Bearer Token</pre>