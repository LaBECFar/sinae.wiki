<kbd><img src="/anselmobattisti/sinae/raw/master/docs/web-client/analise-detalhes.png" alt="Tela de Detalhes da Análise"></kbd>

## Detalhes
|Label|Descrição|
|---|---|
|Data Coleta|Dia em que o vídeo da análise foi gravado|
|Tempo|Momento de criação da análise relativo ao inicio do experimento|
|Placa|Identificação da placa em que a análise foi feita|
|Intervalo|Tempo em milissegundos entre um frame e o próximo|
|Total de Frames|Número de frames extraídos do vídeo|
|Frames já Processados|Número de frames que já tiveram seus poços extraídos|

## Ações
### Extrair Poços
Encaminha o usuário para iniciar a extração de poços de um quadrante, onde o usuário deve informar a localização dos poços de cada quadrante.

<kbd><img src="/anselmobattisti/sinae/raw/master/docs/web-client/analise-extrair-pocos.png" alt="Tela de Extração de poços da Análise"></kbd>

### Download de Frames
Inicia o download de todos os frames. Habilitado após upload dos frames pelo aplicativo móvel.

### Download de Poços
Inicia o download de todos os poços já extraídos. Habilitado após extração de poços de todos os quadrantes.

### Exportar CSV
Inicia o download do arquivo CSV com as informações usadas no CellProfiller. Habilitado após extração de poços de todos os quadrantes.

### Processar Motilidade
Inicia o processamento de motilidade dos poços, e quando esse processamento é concluído é possível baixar os resultados.

### Baixar resultados
Inicia o download do arquivo .zip com os resultados de motilidade da análise.

### Voltar
Encaminha o usuário para a tela de listagem de [Análises](/LaBECFar/sinae/wiki/WebClient-Análises).