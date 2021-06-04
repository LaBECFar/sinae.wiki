# Permissão de Pasta

Caso ocorra erro de permissão de arquivos, como por exemplo o erro abaixo:

```
rest-api-sinae    |   handleErrorFromBinding(ctx);
rest-api-sinae    |   ^
rest-api-sinae    |
rest-api-sinae    | Error: EACCES: permission denied, mkdir '/usr/uploads/experimentos/DQnqDI9TG/Placa_1_Int_3s/24h/cellprofiler/D02'
rest-api-sinae    |     at Object.mkdirSync (node:fs:1325:3)
rest-api-sinae    |     at Object.saveFile (/usr/app/src/helpers/fileHelper.js:48:7)
rest-api-sinae    |     at /usr/app/src/helpers/analiseHelper.js:27:15
rest-api-sinae    |     at Array.forEach (<anonymous>)
rest-api-sinae    |     at Object.generateFilelists (/usr/app/src/helpers/analiseHelper.js:24:9)
rest-api-sinae    |     at processTicksAndRejections (node:internal/process/task_queues:96:5)
rest-api-sinae    |     at async startMotilityProcessor (/usr/app/src/controllers/analiseController.js:739:4) {
rest-api-sinae    |   errno: -13,
rest-api-sinae    |   syscall: 'mkdir',
rest-api-sinae    |   code: 'EACCES',
rest-api-sinae    |   path: '/usr/uploads/experimentos/DQnqDI9TG/Placa_1_Int_3s/24h/cellprofiler/D02'
rest-api-sinae    | }
```

Isso significa que a pasta onde as imagens estão sendo geradas está sem premissão para gravação de arquivos. Para corrigir o problema basta executar o comando:

```
sudo chown -R nome_do_usuario_linux:nome_do_usuario_linux caminho_do_arquivo
```

No caso do erro acima o comando ficaria:

```
sudo chown -R lab1:lab1 /usr/uploads/experimentos/DQnqDI9TG/Placa_1_Int_3s/
```
