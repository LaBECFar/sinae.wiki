|Campos|Descrição|
|---|---|
|fps|Frames por segundo|
|codigoExperimento|O código do experimento que a análise deve ser vinculada|
|tempo|Momento em que a análise foi feita relativo ao inicio do experimento|
|dataColeta|Data em que o vídeo da análise foi feito|

## Listagem de Análises
<pre><b>GET /analise</b>
Authorization: Bearer Token</pre>
Listagem por código do experimento:
<pre><b>GET /analise?codigoExperimento={codigoExperimento}</b>
Authorization: Bearer Token</pre>


## Nova Análise
<pre><b>POST /analise</b>
Authorization: Bearer Token
Body: fps, codigoExperimento, tempo, dataColeta</pre>


## Detalhes da Análise
<pre><b>GET /analise/{id}</b>
Authorization: Bearer Token</pre>


## Atualizar Análise
<pre><b>PUT /analise/{id}</b>
Authorization: Bearer Token
Body: fps, codigoExperimento, tempo, dataColeta
</pre>


## Remover Análise
<pre><b>DELETE /analise/{id}</b>
Authorization: Bearer Token</pre>