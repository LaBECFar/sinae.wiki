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

Listagem de todas as analises do experimento que possuem vídeo:
<pre><b>GET /analise/all-with-video?experimentoCodigo={codigoExperimento}</b>
Authorization: Bearer Token</pre>


## Nova Análise
<pre><b>POST /analise</b>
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


## Informações dos poços
Arquivo .csv com as informações extraídas dos poços
<pre><b>GET /analise/{id}/download-csv</b></pre>


## Informações de motilidade
Arquivo .zip com as informações de motilidade após processamento
<pre><b>GET /analise/{id}/download-motility-results</b></pre>


## Upload de vídeo
Limitado em 5GB por arquivo
<pre><b>POST/analise/{id}/upload-video</b>
Authorization: Bearer Token</pre>


## Stream de Vídeo
<pre><b>GET /analise/{id}/video</b></pre>


## Extrair frames do vídeo
<pre><b>POST/analise/{id}/extract-frames</b>
Authorization: Bearer Token</pre>


## Extrair poços
Passa os poços extraídos do vídeo por uma inteligência artificial que identifica os parasitas
<pre><b>POST/analise/{id}/extract-pocos</b>
Authorization: Bearer Token</pre>


## Download de Frames
Arquivo .zip com todos os frames extraídos do vídeo de uma análise
<pre><b>GET /analise/{id}/download-frames</b></pre>


## Download dos Poços
Arquivo .zip com todas as imagens de poços extraídos dos frames de uma análise
<pre><b>GET /analise/{id}/download-pocos</b></pre>


## Processar motilidade
Utiliza o CellProfiler para processar a motilidade utilizando os poços de uma análise
<pre><b>POST /analise/{id}/start-motility-processor</b>
Authorization: Bearer Token</pre>


## Resetar motilidade da análise
<pre><b>POST /analise/{id}/reset-motility</b>
Authorization: Bearer Token</pre>
