|Campos|Descrição|
|---|---|
|experimentoCodigo|Código do experimento vinculado|
|analiseId|ID da análise que o frame é vinculado|
|tempoMilis|Momento do vídeo em milissegundos que o frame aparece|
|quadrante|Número do quadrante do qual esse frame pertence|
|frame|Arquivo de imagem do frame|

## Listagem de Frames
<pre><b>GET /frame</b>
Authorization: Bearer Token</pre>


## Novo Frame
<pre><b>POST /frame</b>
Body: experimentoCodigo, analiseId, tempoMilis, quadrante, frame</pre>


## Detalhes do Frame
<pre><b>GET /frame/{id}</b>
Authorization: Bearer Token</pre>


## Atualizar Frame
<pre><b>PUT /frame/{id}</b>
Authorization: Bearer Token
Body: experimentoCodigo, analiseId, tempoMilis, quadrante, frame
</pre>


## Remover Frame
<pre><b>DELETE /frame/{id}</b>
Authorization: Bearer Token</pre>


## Imagem em base64
Retorna a imagem do frame como string base64
<pre><b>GET /frame/image/:id</b></pre>