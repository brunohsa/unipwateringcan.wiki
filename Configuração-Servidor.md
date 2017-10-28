Procurar no projeto um arquivo chamado _**application.properties**_, dentro desse arquivo possui as seguintes configurações :

## Servidor

**server.port=8080 ->** Porta que o servidor será publicado.

## Conexão Banco de dados

**spring.datasource.driver-class-name=com.mysql.jdbc.Driver ->** Driver de conexão do banco de dados(nesse caso mysql).

**spring.datasource.username=root ->** Nome do usuário no banco de dados.

**spring.datasource.password=123456 ->** Senha para conectar no banco de dados.

**spring.datasource.url=jdbc:mysql://localhost:3306/{nome_bd} ->** URL de conexão com o banco de dados

**spring.jpa.hibernate.ddl-auto=update ->** Configuração que diz para o hibernate se ele irá fazer a atualização e criação de tabelas e colunas automaticamente.

**spring.jpa.show-sql=true ->** Configuração para printar as queries que o hibernate irá fazer.