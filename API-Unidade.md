# Recurso: Unidade

Este recurso gerencia as unidades individuais de um condomínio, como apartamentos, salas comerciais ou casas.

**Endpoint Base:** `/api/unidades`

---

### 1. Listar Unidades

Retorna uma lista de unidades. O resultado é filtrado de acordo com o nível de acesso do usuário autenticado.

-   **Endpoint:** `GET /api/unidades`
-   **Permissão:** Qualquer usuário autenticado.
    -   `ROLE_GLOBAL_ADMIN` pode ver todas as unidades.
    -   Síndicos e Administradores veem as unidades dos condomínios que gerenciam.
    -   Moradores veem apenas as suas próprias unidades.
-   **Parâmetros de Query:**
    -   `ativas` (boolean, opcional, padrão `true`): Se `false`, a lista incluirá também as unidades inativas.
-   **Resposta de Sucesso (200 OK):** Um array com os objetos das unidades.

---

### 2. Buscar Unidade por ID

Recupera os dados de uma unidade específica.

-   **Endpoint:** `GET /api/unidades/{id}`
-   **Permissão:** O usuário precisa ser um gestor do condomínio ou um morador associado àquela unidade.
-   **Resposta de Sucesso (200 OK):** O objeto completo da unidade.
-   **Resposta de Erro (403 Forbidden / 404 Not Found):** Caso o usuário não tenha permissão ou o ID não exista.

---

### 3. Cadastrar Nova Unidade

Cria uma nova unidade dentro de um condomínio.

-   **Endpoint:** `POST /api/unidades`
-   **Permissão:** `ROLE_GLOBAL_ADMIN`, `ROLE_SINDICO_{id}` ou `ROLE_ADMIN_{id}` do condomínio correspondente.
-   **Corpo da Requisição:**
    ```json
    {
        "uniNumero": "101-A",
        "uniStatusOcupacao": "DESOCUPADO",
        "uniValorTaxaCondominio": 750.50,
        "condominio": { "conCod": 1 },
        "uniAtiva": true
    }
    ```
-   **Regras de Negócio:**
    -   O campo `uniNumero` deve ser único por condomínio. Tentar cadastrar um número já existente no mesmo condomínio resultará em erro.
-   **Resposta de Sucesso (201 CREATED):** Retorna o objeto da unidade recém-criada.

---

### 4. Atualizar Unidade

Permite alterar os dados de uma unidade existente.

-   **Endpoint:** `PUT /api/unidades/{id}`
-   **Permissão:** Requer permissão de gestão (`ROLE_SINDICO_...` ou `ROLE_ADMIN_...`) sobre o condomínio da unidade.
-   **Corpo da Requisição:** Pode conter os campos a serem atualizados.

---

### 5. Ativar / Inativar Unidade

Altera o status de atividade de uma unidade.

-   **Ativar:** `PUT /api/unidades/{id}/ativar`
-   **Inativar:** `PUT /api/unidades/{id}/inativar`
-   **Permissão:** Requer permissão de gestão sobre o condomínio.
-   **Regra de Negócio Importante:** Uma unidade **não pode ser inativada** se tiver qualquer um dos seguintes vínculos ativos:
    -   Moradores vinculados a ela.
    -   Cobranças financeiras pendentes ou em aberto.
    -   Reservas de áreas comuns ativas ou futuras.
    -   Solicitações de manutenção pendentes.