# Guia de Início Rápido

Este guia descreve os passos para configurar e executar a API do Sistema de Gestão de Condomínios em um ambiente de desenvolvimento local.

## 1. Pré-requisitos

Para rodar este projeto localmente, você precisará ter instalado:
* [**JDK 21**](https://www.oracle.com/java/technologies/downloads/#jdk21-windows) ou superior.
* [**Apache Maven 3.9**](https://maven.apache.org/download.cgi) ou superior.
* [**Docker**](https://www.docker.com/products/docker-desktop/) e Docker Compose.
* Uma ferramenta de teste de API, como [**Postman**](https://www.postman.com/downloads/) ou Insomnia.

## 2. Configuração do Banco de Dados

O projeto está configurado para usar o PostgreSQL. A maneira mais fácil de subir um banco de dados localmente é usando o Docker.

1.  **Crie um arquivo `docker-compose.yml`** na raiz do projeto com o seguinte conteúdo:

    ```yml
    version: '3.8'
    services:
      postgres:
        image: postgres:15
        container_name: gestao_condominio_db
        environment:
          POSTGRES_USER: seu_usuario
          POSTGRES_PASSWORD: sua_senha
          POSTGRES_DB: gestao_condominio
        ports:
          - "5432:5432"
        volumes:
          - postgres_data:/var/lib/postgresql/data

    volumes:
      postgres_data:
    ```

2.  **Inicie o container** com o comando:
    ```bash
    docker-compose up -d
    ```

## 3. Configuração da Aplicação

1.  **Clone o repositório** para a sua máquina.

2.  **Configure as variáveis de ambiente** no arquivo `api/src/main/resources/application.properties`. Para o ambiente local, você pode comentar as variáveis de produção e adicionar as seguintes linhas:

    ```properties
    # --- DADOS LOCAIS ---
    spring.datasource.url=jdbc:postgresql://localhost:5432/gestao_condominio
    spring.datasource.username=seu_usuario
    spring.datasource.password=sua_senha
    api.security.jwt.secret-key=SUA_CHAVE_SECRETA_PARA_TESTES_COM_PELO_MENOS_256_BITS
    ```

3.  **Execute o Script do Banco:** Utilize um cliente de banco de dados (como DBeaver) para se conectar ao container PostgreSQL e execute o script `Banco de dados PostgreSQL.sql` para criar todas as tabelas e estruturas necessárias.

## 4. Executando a API

1.  Navegue até a pasta `api` do projeto via terminal.
2.  Compile e execute o projeto com o Maven:
    ```bash
    mvn spring-boot:run
    ```
3.  Se tudo ocorrer bem, a API estará rodando em `https://gestao-condominio-api.onrender.com/`.

Você pode verificar se a aplicação está no ar acessando a documentação da API gerada automaticamente pelo Swagger em: `http://localhost:8080/swagger-ui.html`