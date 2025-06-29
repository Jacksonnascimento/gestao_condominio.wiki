# Recurso: Manutenção

Este guia cobre os endpoints relacionados à gestão de solicitações de manutenção. O módulo é dividido em duas partes: o cadastro dos **Tipos de Solicitação** (categorias) e a abertura dos **Chamados de Manutenção**.

---

## Parte 1: Recurso Tipo de Solicitação de Manutenção

Gerencia as categorias para os chamados, como "Elétrica", "Hidráulica", "Jardinagem", etc.

**Endpoint Base:** `/api/manutencoes/tipos`

### 1.1. Cadastrar Tipo de Solicitação

Cria uma nova categoria de manutenção.

-   **Endpoint:** `POST /api/manutencoes/tipos`
-   **Permissão:** Acesso administrativo (`ROLE_GLOBAL_ADMIN`, etc.).
-   **Corpo da Requisição:**
    ```json
    {
        "tsmDescricao": "Elétrica"
    }
    ```
-   **Regra de Negócio:** A descrição (`tsmDescricao`) deve ser única.

### 1.2. Listar Tipos de Solicitação

Retorna uma lista de todas as categorias de manutenção.

-   **Endpoint:** `GET /api/manutencoes/tipos`
-   **Parâmetros de Query:**
    -   `ativos` (boolean, opcional, padrão `true`): Se `false`, a lista incluirá também os tipos inativos.

### 1.3. Ativar / Inativar Tipo de Solicitação

-   **Ativar:** `PUT /api/manutencoes/tipos/{id}/ativar`
-   **Inativar:** `PUT /api/manutencoes/tipos/{id}/inativar`
-   **Regra de Negócio:** Um tipo de solicitação não pode ser inativado se houver chamados de manutenção vinculados a ele.

---

## Parte 2: Recurso Solicitação de Manutenção

Gerencia os chamados de manutenção abertos pelos moradores ou gestores.

**Endpoint Base:** `/api/manutencoes`

### 2.1. O Ciclo de Vida da Solicitação

-   **`ABERTA`**: Estado inicial de um novo chamado.
-   **`EM_ANALISE`**: Um gestor está avaliando a solicitação.
-   **`EM_EXECUCAO`**: A manutenção está em andamento.
-   **`CONCLUIDA`**: O serviço foi finalizado.
-   **`CANCELADA`**: O chamado foi cancelado.

### 2.2. Cadastrar (Abrir Chamado)

Cria uma nova solicitação de manutenção.

-   **Endpoint:** `POST /api/manutencoes`
-   **Permissão:** Qualquer usuário autenticado pode criar uma solicitação em seu próprio nome.
-   **Corpo da Requisição:**
    ```json
    {
        "localDescricao": "Luz do corredor do 10º andar piscando.",
        "descricaoProblema": "A lâmpada está piscando sem parar e fazendo um barulho estranho.",
        "condominio": { "conCod": 1 },
        "solicitante": { "pesCod": 4 },
        "tipoSolicitacao": { "tsmCod": 1 }
    }
    ```

### 2.3. Listar Solicitações

Retorna uma lista de solicitações de manutenção.

-   **Endpoint:** `GET /api/manutencoes`
-   **Permissão:**
    -   Gestores veem todas as solicitações de seus condomínios.
    -   Moradores veem apenas as solicitações que eles mesmos abriram.

### 2.4. Atualizar Solicitação

Permite que um gestor atualize o status, atribua um responsável ou defina a data de conclusão de um chamado.

-   **Endpoint:** `PUT /api/manutencoes/{id}`
-   **Permissão:** Requer permissão de gestão sobre o condomínio (`ROLE_SINDICO_...` ou `ROLE_ADMIN_...`).
-   **Corpo da Requisição:**
    ```json
    {
        "status": "EM_EXECUCAO",
        "responsavel": { "pesCod": 10 }
    }
    ```

### 2.5. Deletar Solicitação

Exclui um chamado de manutenção.

-   **Endpoint:** `DELETE /api/manutencoes/{id}`
-   **Permissão:** Requer permissão de gestão.
-   **Regra de Negócio:** Não é possível excluir uma solicitação que esteja com status `EM_EXECUCAO` ou `CONCLUIDA`.