# Guia de Autenticação e Segurança

A API utiliza um sistema de autenticação robusto baseado em **JSON Web Tokens (JWT)** para garantir que apenas usuários autorizados possam acessar os recursos protegidos.

## Fluxo de Autenticação

1.  **Obtenção do Token**: O usuário se autentica enviando suas credenciais (e-mail e senha) para o endpoint de login.
    * **Endpoint**: `POST /api/auth/login`
    * **Corpo da Requisição**:
        ```json
        {
          "email": "usuario@exemplo.com",
          "senha": "senha_do_usuario"
        }
        ```
    * **Resposta de Sucesso (200 OK)**: A API retorna um token de acesso.
        ```json
        {
          "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqYWNrc29ubmFzY2ltZW50bz..."
        }
        ```

2.  **Utilização do Token**: O frontend deve **armazenar este token** de forma segura (por exemplo, em memória ou `sessionStorage`) e enviá-lo em todas as requisições subsequentes para endpoints protegidos.

3.  **Envio do Token**: O token deve ser incluído no cabeçalho `Authorization` de cada requisição, precedido pela palavra `Bearer` e um espaço.
    * **Exemplo de Cabeçalho**: `Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqYWNrc29ubmFzY2ltZW50bz...`

## Níveis de Permissão (Papéis)

O sistema possui um controle de acesso baseado em papéis (RBAC - Role-Based Access Control). As permissões de um usuário são uma combinação dos papéis que ele possui. Os principais papéis são:

- **`ROLE_GLOBAL_ADMIN`**: Acesso total ao sistema.
- **`ROLE_GERENTE_ADMINISTRADORA_{id}`**: Acesso de gerenciamento a todos os condomínios ligados a uma administradora específica.
- **`ROLE_SINDICO_{id}`**: Acesso de gerenciamento a um condomínio específico.
- **`ROLE_ADMIN_{id}`**: Acesso administrativo a um condomínio específico (similar ao síndico, mas pode ser delegado).
- **`ROLE_MORADOR_{id}`**: Acesso de visualização às áreas comuns, seus dados, suas unidades e comunicados de um condomínio específico.
- **`ROLE_FUNCIONARIO_ADM_{id}`**: Papel operacional com permissões limitadas dentro de um condomínio.
- **`ROLE_PORTEIRO_{id}`**: Papel operacional com permissões limitadas dentro de um condomínio.

A proteção de endpoints é feita no backend usando a anotação `@PreAuthorize`, que avalia esses papéis antes de permitir a execução de uma ação.