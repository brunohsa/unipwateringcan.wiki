1. Instalar o banco de dados mysql: https://dev.mysql.com/downloads/windows/installer/5.7.html.

2. Após a instalação, abrir o mysql e fazer a criação do banco de dados: 
   
   _**CREATE DATABASE waterincan**._

3. Fazer as [CONFIGURAÇÕES DO SERVIDOR](https://github.com/brunohsa/unipwateringcan/wiki/Configura%C3%A7%C3%A3o-Servidor)

4. Após fazer a criação do banco de dados é necessário iniciar o servidor do waterincan para que as tabelas sejam geradas.

5. Após o servidor ter iniciado, executar os seguintes selects no banco de dados para verificar se as tabelas necessárias foram criadas :
   
    _**SELECT * FROM config;**_

   **_SELECT * FROM report;_**

6. Se as tabelas foram geradas, executar os seguintes selects para fazer a inserções das configurações que será enviada para o arduino.

   _**INSERT INTO CONFIG(description, value) values("TIME_TO_GENERATE_REPORT", 60);**_

   _**INSERT INTO CONFIG(description, value) values("MIN_HUMIDITY", 10);**_
 
   _**INSERT INTO CONFIG(description, value) values("MAX_HUMIDITY", 30);**_