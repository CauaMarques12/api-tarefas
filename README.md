API de Tarefas

Este projeto é uma API REST desenvolvida em Java 17 com Spring Boot para gerenciamento de tarefas.
O sistema permite cadastrar, listar, atualizar e excluir tarefas em um banco de dados relacional, um CRUD básico.

📂 Estrutura do Projeto

Model: contém a entidade Tarefa com os campos id, nome, dataEntrega e responsavel.

Repository: interface responsável pela comunicação com o banco de dados utilizando JpaRepository.

Controller: camada de controle com os endpoints REST responsáveis pelas operações da API.

⚙️ Tecnologias Utilizadas

Java 17

Spring Boot

Spring Data JPA

MySQL

Maven

🚀 Como Executar o Projeto

Clonar o repositório

git clone https://github.com/CauaMarques12/api-tarefas.git


Configurar o banco de dados
No arquivo application.properties, insira suas credenciais locais nesse caso foi utilizado o MySQL.


Executar a aplicação

./mvnw spring-boot:run


A API ficará disponível em:

http://localhost:8080/tarefas

📡 Endpoints da API

POST	/tarefas	Cria uma nova tarefa
GET	/tarefas	Lista todas as tarefas
GET	/tarefas/{id}	Busca uma tarefa pelo ID
PUT	/tarefas/{id}	Atualiza uma tarefa existente
DELETE	/tarefas/{id}	Exclui uma tarefa

Exemplo de corpo para criação (POST /tarefas)

{
  "nome": "Desenvolvimento da API",
  "dataEntrega": "2025-12-12",
  "responsavel": "Caua"
}

📌 Observação

Este projeto foi desenvolvido para fins acadêmicos, como parte de um trabalho prático da faculdade que eu faço.
