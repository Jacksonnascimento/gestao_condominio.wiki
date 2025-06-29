# Recurso: Cobranças

Este recurso gerencia todo o ciclo de vida das cobranças financeiras, desde a sua criação até o pagamento ou cancelamento. É o coração do módulo financeiro do sistema.

**Endpoint Base:** `/api/cobrancas`

---

### O Ciclo de Vida do Status da Cobrança

É fundamental entender os status de uma cobrança, pois eles podem mudar tanto por ações do usuário quanto por processos automáticos do sistema. Os status possíveis são:

-   **`A_VENCER`**: Estado inicial de uma cobrança recém-criada.
-   **`VENCIDA`**: **(Automático)** Uma cobrança se torna `VENCIDA` quando a data atual ultrapassa a `ficDtVencimento`. Esse processo é executado pelo sistema todo dia à meia-noite e na inicialização da API.
-   **`PAGA`**: Ocorre quando um gestor registra o pagamento de uma cobrança.
-   **`CANCELADA`**: Ocorre quando um gestor cancela uma cobrança que não é mais válida.

---

### 1. Listar Cobranças

Retorna uma lista de cobranças financeiras, filtrada pelas permissões do usuário.

-   **Endpoint:** `GET /api/cobrancas`
-   **Permissão:**
    -   Gestores (`ROLE_SINDICO_...`, `ROLE_ADMIN_...`) veem todas as cobranças de seus condomínios.
    -   Moradores veem apenas as cobranças associadas às suas unidades.
-   **Resposta de Sucesso (200 OK):** Um array com os objetos de cobrança.

---

### 2. Buscar Cobrança por ID

Recupera os dados de uma cobrança específica.

-   **Endpoint:** `GET /api/cobrancas/{id}`
-   **Permissão:** O usuário precisa ser gestor do condomínio ou morador da unidade correspondente.

---

### 3. Cadastrar Cobrança Individual

Cria uma nova cobrança para uma unidade específica.

-   **Endpoint:** `POST /api/cobrancas`
-   **Permissão:** Requer permissão de gestão sobre o condomínio (`ROLE_SINDICO_...` ou `ROLE_ADMIN_...`).
-   **Corpo da Requisição:**
    ```json
    {
        "ficValorTaxa": 850.00,
        "ficDtVencimento": "2025-07-10",
        "unidade": { "uniCod": 1 },
        "tipoCobranca": { "ticCod": 1 }
    }
    ```

---

### 4. Gerar Cobranças em Lote

Endpoint poderoso para criar cobranças para todas as unidades de um condomínio de uma só vez. Ideal para gerar a taxa condominial mensal.

-   **Endpoint:** `POST /api/cobrancas/gerar-lote`
-   **Permissão:** `ROLE_GLOBAL_ADMIN`, `ROLE_SINDICO_{id}` ou `ROLE_ADMIN_{id}`.
-   **Parâmetros de Query:**
    -   `condominioId` (Integer, obrigatório): ID do condomínio.
    -   `dataVencimento` (LocalDate, obrigatório): Data no formato `YYYY-MM-DD`.
    -   `tipoCobrancaId` (Integer, obrigatório): ID do tipo de cobrança (ex: Taxa Condominial).
    -   `valor` (BigDecimal, opcional): Se informado, sobrepõe o valor padrão da taxa da unidade.
-   **Regra de Negócio:** O sistema automaticamente impede a criação de cobranças duplicadas para o mesmo tipo e mês para uma unidade.

---

### 5. Atualizar Cobrança (Registrar Pagamento)

Atualiza uma cobrança. O principal uso é para registrar um pagamento.

-   **Endpoint:** `PUT /api/cobrancas/{id}`
-   **Permissão:** Requer permissão de gestão.
-   **Corpo da Requisição (exemplo de registro de pagamento):**
    ```json
    {
        "ficDtPagamento": "2025-07-05",
        "ficValorPago": 850.00,
        "ficStatusPagamento": "PAGA"
    }
    ```

---

### 6. Cancelar Cobrança

Muda o status de uma cobrança para `CANCELADA`.

-   **Endpoint:** `PUT /api/cobrancas/{id}/cancelar`
-   **Permissão:** Requer permissão de gestão.
-   **Regra de Negócio:** Não é possível cancelar uma cobrança que já está com o status `PAGA`.