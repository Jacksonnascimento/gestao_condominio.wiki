# Recurso: Comunicações

Este recurso gerencia o envio de comunicados e avisos dentro de um condomínio. Ele permite o envio de mensagens gerais para todos ou o direcionamento para destinatários específicos.

**Endpoint Base:** `/api/comunicacoes`

---

### 1. O Fluxo de Envio de Comunicados

1.  **Criação do Comunicado:** Primeiro, um `POST` é feito para `/api/comunicacoes` para criar a mensagem principal. Aqui se define o assunto, o texto e o público-alvo (`TODOS` ou `ESPECIFICOS`).
2.  **Registro de Entregas (Opcional):** Se o destino for `ESPECIFICOS`, são feitas chamadas `POST` para o endpoint `/api/comunicados/entregas` para cada pessoa que deve receber a mensagem.

---

### 2. Cadastrar Novo Comunicado

Cria a mensagem principal de um comunicado.

-   **Endpoint:** `POST /api/comunicacoes`
-   **Permissão:** Gestores (`ROLE_SINDICO_`, `ROLE_ADMIN_`) podem enviar para todos. Moradores (`ROLE_MORADOR_`) também podem criar comunicados, mas o destino não pode ser `TODOS`.
-   **Corpo da Requisição:**
    ```json
    {
        "comAssunto": "Manutenção da Piscina",
        "comMensagem": "A piscina estará fechada para manutenção na próxima segunda-feira, das 8h às 17h.",
        "comDesTodos": "TODOS",
        "condominio": { "conCod": 1 },
        "remetente": { "pesCod": 4 }
    }
    ```
-   **`comDesTodos` (Enum):**
    -   `TODOS`: Para todos os membros do condomínio.
    -   `ESPECIFICOS`: Apenas para pessoas selecionadas no próximo passo.

---

### 3. Registrar Entrega Específica

Associa um destinatário a um comunicado. **Só é necessário se `comDesTodos` for `ESPECIFICOS`**.

-   **Endpoint:** `POST /api/comunicados/entregas`
-   **Permissão:** A mesma do usuário que criou o comunicado.
-   **Corpo da Requisição:**
    ```json
    {
        "comunicado": { "comCod": 1 },
        "destinatario": { "pesCod": 5 }
    }
    ```

---

### 4. Listar Todos os Comunicados

Retorna uma lista de comunicados visíveis para o usuário autenticado.

-   **Endpoint:** `GET /api/comunicacoes`
-   **Permissão:** Qualquer usuário autenticado.
    -   Gestores veem todos os comunicados de seus condomínios.
    -   Moradores veem os comunicados com destino `TODOS` e aqueles que foram enviados especificamente para eles.

---

### 5. Deletar Comunicado

Exclui um comunicado e todos os seus registros de entrega associados.

-   **Endpoint:** `DELETE /api/comunicacoes/{id}`
-   **Permissão:** O remetente do comunicado ou um gestor do condomínio.
-   **Regra de Negócio:** Um comunicado **não pode ser excluído** se já tiver sido enviado (`comDtEnvio` não for nulo).