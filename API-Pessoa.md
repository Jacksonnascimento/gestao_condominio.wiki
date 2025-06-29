# Recurso: Pessoa

O recurso `Pessoa` é central para o sistema, representando qualquer indivíduo ou empresa que interage com o ecossistema. Isso inclui administradores, síndicos, moradores, funcionários e empresas.

**Endpoint Base:** `/api/pessoas`

---

### Listar Pessoas

Retorna uma lista de pessoas que o usuário autenticado tem permissão para visualizar. A lógica de permissão é complexa e leva em conta os papéis do usuário.

-   **Endpoint:** `GET /api/pessoas`
-   **Permissão:** Qualquer usuário autenticado.
-   **Resposta de Sucesso (200 OK):**
    ```json
    [
        {
            "pesCod": 1,
            "pesNome": "Administrador Global",
            "pesCpfCnpj": "00000000000",
            "pesTipo": "F",
            "pesEmail": "admin@email.com",
            "pesDtCadastro": "2025-06-28T10:00:00",
            "pesDtAtualizacao": "2025-06-28T10:00:00",
            "pesAtivo": true,
            "pesIsGlobalAdmin": true
        }
    ]
    ```

---

### Buscar Pessoa por ID

Busca os dados de uma única pessoa pelo seu código.

-   **Endpoint:** `GET /api/pessoas/{id}`
-   **Permissão:** `ROLE_GLOBAL_ADMIN` ou se o usuário tiver permissão para ver a pessoa (ex: síndico do mesmo condomínio).
-   **Resposta de Sucesso (200 OK):**
    ```json
    {
        "pesCod": 2,
        "pesNome": "Jackson Nascimento",
        "pesCpfCnpj": "12345678901",
        // ...demais campos
    }
    ```

---

### Cadastrar Nova Pessoa

Cria uma nova pessoa no sistema.

-   **Endpoint:** `POST /api/pessoas`
-   **Permissão:** `ROLE_GLOBAL_ADMIN` ou outros papéis de gestão.
-   **Corpo da Requisição:**
    ```json
    {
        "pesNome": "Nova Pessoa de Teste",
        "pesCpfCnpj": "11122233301",
        "pesTipo": "F", // 'F' para Física, 'J' para Jurídica
        "pesEmail": "nova.pessoa@email.com",
        "pesTelefone": "71999998888",
        "pesSenhaLogin": "senhaForte#123"
    }
    ```
-   **Regras de Negócio:**
    -   O `pesCpfCnpj` deve ser único e matematicamente válido. Se inválido, a API retornará um erro **400** com a mensagem `"O CPF/CNPJ informado é inválido."`.
    -   O `pesEmail` deve ser único.

---

### Atualizar Pessoa

Atualiza dados parciais de uma pessoa existente.

-   **Endpoint:** `PATCH /api/pessoas/{id}`
-   **Permissão:** `ROLE_GLOBAL_ADMIN` ou permissão de gestão sobre a pessoa.
-   **Corpo da Requisição (DTO `PessoaUpdateRequest`):**
    ```json
    {
        "pesNome": "Nome Atualizado da Pessoa",
        "pesTelefone": "71988887777"
    }
    ```

---

### Ativar / Inativar Pessoa

Muda o status de atividade de uma pessoa. Uma pessoa inativa não pode fazer login.

-   **Ativar:** `PATCH /api/pessoas/{id}/ativar`
-   **Inativar:** `PATCH /api/pessoas/{id}/inativar`
-   **Permissão:** Papéis de gestão (`ROLE_GLOBAL_ADMIN`, `ROLE_SINDICO_...`, etc.)