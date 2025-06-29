# Recurso: Administradora

Este recurso é utilizado para gerenciar as empresas administradoras de condomínios. Apenas usuários com o papel de `ROLE_GLOBAL_ADMIN` têm permissão para criar, alterar ou inativar estas entidades, garantindo um controle centralizado.

**Endpoint Base:** `/api/administradoras`

---

### 1. Cadastrar Nova Administradora

Cria o registro de uma nova empresa administradora no sistema. Exige que a `Pessoa` jurídica (com os dados da empresa) e a `Pessoa` física (como responsável) já existam no banco.

-   **Endpoint:** `POST /api/administradoras`
-   **Permissão:** `ROLE_GLOBAL_ADMIN`
-   **Corpo da Requisição:**
    ```json
    {
        "dadosEmpresa": { "pesCod": 2 },
        "responsavel": { "pesCod": 3 },
        "admAtivo": true
    }
    ```
-   **Resposta de Sucesso (201 CREATED):** Retorna a entidade `Administradora` recém-criada, com o `admCod` gerado.

---

### 2. Buscar Administradora por ID

Recupera os dados de uma administradora específica.

-   **Endpoint:** `GET /api/administradoras/{id}`
-   **Permissão:**
    -   `ROLE_GLOBAL_ADMIN`
    -   Usuários com o papel `ROLE_GERENTE_ADMINISTRADORA_{id}` correspondente.
    -   Síndicos de condomínios gerenciados pela administradora em questão.
-   **Resposta de Sucesso (200 OK):** O objeto completo da administradora.
-   **Resposta de Erro (404 Not Found):** Se nenhuma administradora com o ID fornecido for encontrada.

---

### 3. Listar Todas as Administradoras

Retorna uma lista de todas as administradoras cadastradas.

-   **Endpoint:** `GET /api/administradoras`
-   **Permissão:** `ROLE_GLOBAL_ADMIN`
-   **Parâmetros de Query:**
    -   `ativas` (boolean, opcional, padrão `true`): Se `false`, a lista incluirá também as administradoras inativas.
-   **Resposta de Sucesso (200 OK):** Um array com os objetos das administradoras.

---

### 4. Atualizar Administradora

Permite alterar o responsável, os dados da empresa e o status de uma administradora.

-   **Endpoint:** `PUT /api/administradoras/{id}`
-   **Permissão:** `ROLE_GLOBAL_ADMIN`
-   **Corpo da Requisição:**
    ```json
    {
        "responsavel": { "pesCod": 5 },
        "admAtivo": true
    }
    ```
-   **Regras de Negócio:**
    -   Não é permitido alterar o campo `dadosEmpresa` (a pessoa jurídica) de uma administradora existente. A tentativa resultará em erro.

---

### 5. Ativar / Inativar Administradora

Altera o status de atividade de uma administradora.

-   **Ativar:** `PUT /api/administradoras/{id}/ativar`
-   **Inativar:** `PUT /api/administradoras/{id}/inativar`
-   **Permissão:** `ROLE_GLOBAL_ADMIN`