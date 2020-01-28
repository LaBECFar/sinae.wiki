|Campos|Descrição|
|---|---|
|name|Nome do usuário|
|email|E-mail do usuário|
|password|Senha do usuário|
|isAdmin|Se o usuário é um administrador|

## Login
<pre><b>POST /user/login</b>
Authorization: Bearer Token</pre>

## Informações com Token
<pre><b>GET /user/info</b>
Authorization: Bearer Token</pre>

## Listagem de Usuários
<pre><b>GET /user</b>
Authorization: Bearer Token</pre>


## Novo Usuário
<pre><b>POST /user</b>
Authorization: Bearer Token
Body: name, email, password, isAdmin</pre>


## Detalhes do Usuários
<pre><b>GET /user/{id}</b>
Authorization: Bearer Token</pre>
Detalhes por e-mail:
<pre><b>GET /user/email/{email}</b>
Authorization: Bearer Token</pre>

## Atualizar Usuário
<pre><b>PUT /user/{id}</b>
Authorization: Bearer Token
Body: name, email, password, isAdmin</pre>


## Remover Usuário
<pre><b>DELETE /user/{id}</b>
Authorization: Bearer Token</pre>