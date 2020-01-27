Nessa Activity o usuário deve definir o tempo de vídeo de cada um dos quadrantes da placa usada na análise do experimento. Após definidos os quadrantes o usuário poderá salvar a nova análise, o que iniciará a extração dos frames do vídeo.

<img src="/anselmobattisti/sinae/blob/master/docs/app/analise-video.png" width="340" alt="Tela de vídeo de nova análise"> 
 <img src="/anselmobattisti/sinae/blob/master/docs/app/extracao-frames.png" width="340" alt="Tela de vídeo de nova análise">


## Campos / Inputs
### Q1 - Início e Fim
Início: Tempo inicial em que o quadrante 1 da placa é exibido no vídeo.

Fim: Tempo final que o quadrante 1 da placa é exibido no vídeo.
### Q2 - Início e Fim
Início: Tempo inicial em que o quadrante 2 da placa é exibido no vídeo.

Fim: Tempo final que o quadrante 2 da placa é exibido no vídeo.
### Q3 - Início e Fim
Início: Tempo inicial em que o quadrante 3 da placa é exibido no vídeo.

Fim: Tempo final que o quadrante 3 da placa é exibido no vídeo.
### Q4 - Início e Fim
Início: Tempo inicial em que o quadrante 4 da placa é exibido no vídeo.

Fim: Tempo final que o quadrante 4 da placa é exibido no vídeo.


## Ações
### Controles de vídeo
O player onde o vídeo pode ser visualizado possui alguns botões que permitem ao usuário iniciar o vídeo, pausar, ir ao final e etc.
### Selecionar Tempo
Ao clicar nesse botão o primeiro campo vazio de definição de tempo de quadrante encontrado terá automaticamente seu valor atribuído com a duração atual do vídeo.
### Salvar Análise
O botão primeiramente faz a validação dos campos e se validados como corretos sera iniciada a extração dos frames do vídeo, que serão salvos no dispositivo como imagens e no banco de dados. 

Após a extração sera feito o registro da nova análise localmente e então no servidor, feito o registro o usuário sera encaminhado para a Activity de [Detalhes](https://github.com/LaBECFar/sinae/wiki/Detalhes-da-An%C3%A1lise) dessa nova análise onde poderá ser feito o upload dos frames para o servidor.
