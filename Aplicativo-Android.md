Aplicativo com o intuito de agilizar e facilitar o processo de experimentações de substancias para o combate contra parasitas utilizando um dispositivo móvel como ferramenta de obtenção de dados.

Para o desenvolvimento do aplicativo foi utilizanda a linguagem de programação Kotlin na plataforma Android Studio.

## Banco de Dados
Para a persistência de dados local foi utilizada a biblioteca **Room**, que fornece uma abstração para o uso do banco de dados SQlite do Android.

## Conexão com a API
A troca de informações que ocorre entre o servidor via API e o aplicativo são feitas utilizando a biblioteca **Retrofit 2**.

## Extração de Frames
Com o intuito de diminuir as possibilidades de problemas ao enviar um vídeo diretamente ao servidor, a extração dos frames dos vídeos é feita no aplicativo, após a extração os frames são enviados separadamente para o servidor.

Para extrair imagens dos vídeos foi utilizada no aplicativo as bibliotecas **ExoPlayer2** para o controle do player e a biblioteca **MediaMetadataRetriever** para converter um momento do vídeo em imagem.


## Telas
Mais informações de como o aplicativo funciona podem ser encontradas nas páginas especificas de cada tela.
* [Configurações](/LaBECFar/sinae/wiki/Configura%C3%A7%C3%B5es)<br>
* [Experimentos](/LaBECFar/sinae/wiki/Experimentos)<br>
* [Novo Experimento](/LaBECFar/sinae/wiki/Novo-Experimento)<br>
* [Detalhes do Experimento](/LaBECFar/sinae/wiki/Detalhes-do-Experimento)<br>
* [Nova Análise](/LaBECFar/sinae/wiki/Nova-Análise)<br>
* [Detalhes da Análise](/LaBECFar/sinae/wiki/Detalhes-da-Análise)<br>
* [Vídeo de Nova Análise](/LaBECFar/sinae/wiki/V%C3%ADdeo-de-Nova-An%C3%A1lise)<br>
* [Frame](/LaBECFar/sinae/wiki/Frame)<br>