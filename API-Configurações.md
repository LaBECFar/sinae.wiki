|Campos|Descrição|
|---|---|
|settings|Objeto JSON com todas as configurações de interesse como atributos|


## Configurações
<pre><b>GET /settings</b>
Authorization: Bearer Token</pre>


## Atualizar configurações
<pre><b>PUT /settings</b>
Authorization: Bearer Token
Body: settings</pre>


## Upload de Modelo de inteligência artificial (.pkl)
<pre><b>POST /settings/upload-model-pkl</b>
Authorization: Bearer Token</pre>


## Upload de Configurações/Pipeline do CellProfiller (.cpproj)
<pre><b>POST /settings/upload-cellprofiler-config</b>
Authorization: Bearer Token</pre>



## Verificar arquivos de configuração
Faz a checagem se os arquivos .pkl e .cpproj existem nas configurações
<pre><b>GET /settings/check-config-files</b>
Authorization: Bearer Token</pre>