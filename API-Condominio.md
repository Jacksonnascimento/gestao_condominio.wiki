# Recurso: Condomínio

Este recurso gerencia todas as informações cadastrais de um condomínio, como nome, endereço e tipologia.

**Endpoint Base:** `/api/condominios`

---

### 1. Listar Condomínios

Retorna uma lista de condomínios. O resultado é filtrado de acordo com as permissões do usuário autenticado.

-   **Endpoint:** `GET /api/condominios`
-   **Permissão:**
    -   `ROLE_GLOBAL_ADMIN`: Pode listar todos os condomínios do sistema.
    -   Outros usuários (Síndico, Morador, etc.): Listará apenas os condomínios aos quais eles estão associados.
-   **Parâmetros de Query:**
    -   `ativas` (boolean, opcional, padrão `true`): Se `false`, a lista incluirá também os condomínios inativos.
-   **Resposta de Sucesso (200 OK):** Um array com os objetos de condomínio.

---

### 2. Buscar Condomínio por ID

Recupera os dados de um condomínio específico.

-   **Endpoint:** `GET /api/condominios/{id}`
-   **Permissão:** O usuário precisa ter algum papel (`ROLE_SINDICO_...`, `ROLE_MORADOR_...`, etc.) no condomínio solicitado para poder visualizá-lo.
-   **Resposta de Sucesso (200 OK):** O objeto completo do condomínio.
-   **Resposta de Erro (404 Not Found):** Se o ID não existir.
-   **Resposta de Erro (403 Forbidden):** Se o usuário não tiver permissão para ver o condomínio.

---

### 3. Cadastrar Novo Condomínio

Cria um novo condomínio no sistema, geralmente associado a uma administradora.

-   **Endpoint:** `POST /api/condominios`
-   **Permissão:** `ROLE_GLOBAL_ADMIN` ou `ROLE_GERENTE_ADMINISTRADORA_...`.
-   **Corpo da Requisição:**
    ```json
    {
        "conNome": "Residencial Jardins",
        "conLogradouro": "Rua das Flores",
        "conNumero": "123",
        "conTipologia": "RESIDENCIAL",
        "conDtVencimentoTaxa": 10,
        "administradora": { "admCod": 1 }
    }
    ```
-   **Resposta de Sucesso (201 CREATED):** Retorna o objeto do condomínio recém-criado.

---

### 4. Atualizar Condomínio

Permite alterar os dados cadastrais de um condomínio existente.

-   **Endpoint:** `PUT /api/condominios/{id}`
-   **Permissão:** Requer permissão de gestão sobre o condomínio (`ROLE_GLOBAL_ADMIN`, `ROLE_SINDICO_...`, etc.).
-   **Corpo da Requisição:** Pode conter qualquer um dos campos do condomínio a serem atualizados.

---

### 5. Ativar / Inativar Condomínio

Altera o status de atividade de um condomínio.

-   **Ativar:** `PUT /api/condominios/{id}/ativar`
-   **Inativar:** `PUT /api/condominios/{id}/inativar`
-   **Permissão:** Requer permissão de gestão sobre o condomínio.
-   **Regra de Negócio Importante:** Um condomínio **não pode ser inativado** se existirem outras entidades ativas vinculadas a ele, como Unidades, Comunicados, Assembleias, etc. A API retornará um erro `400 Bad Request` com uma mensagem explicativa nesse caso.