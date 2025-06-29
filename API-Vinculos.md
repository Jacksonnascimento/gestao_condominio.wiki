# Recurso: Vínculos e Papéis

Esta seção agrupa os endpoints cuja principal função é criar associações (vínculos) entre as entidades do sistema, como associar um morador a uma unidade ou conceder um papel de síndico a um usuário.

---

### 1. Vincular Morador a uma Unidade

Associa uma `Pessoa` a uma `Unidade`, definindo seu tipo de relação com o imóvel.

-   **Endpoint:** `POST /api/moradores`
-   **Permissão:** Requer permissão de gestão.
-   **Corpo da Requisição:**
    ```json
    {
        "pessoa": { "pesCod": 4 },
        "unidade": { "uniCod": 1 },
        "morTipoRelacionamento": "PROPRIETARIO"
    }
    ```
-   **`morTipoRelacionamento` (Enum):**
    -   `PROPRIETARIO`, `INQUILINO`, `CONJUGE`, `DEPENDENTE`.

---

### 2. Conceder Papel em um Condomínio

Concede a um usuário um papel específico dentro de um condomínio.

-   **Endpoint:** `POST /api/usuarios/condominios`
-   **Permissão:** Requer permissão de gestão.
-   **Corpo da Requisição:**
    ```json
    {
        "pessoa": { "pesCod": 4 },
        "condominio": { "conCod": 1 },
        "uscPapel": "SINDICO"
    }
    ```
-   **`uscPapel` (Enum):**
    -   `SINDICO`, `MORADOR`, `ADMIN`, `FUNCIONARIO_ADM`, `PORTEIRO`.

---

### 3. Conceder Papel em uma Administradora

Associa um usuário a uma empresa administradora com um papel de gestão.

-   **Endpoint:** `POST /api/administradoras/usuarios`
-   **Permissão:** Requer permissão de `ROLE_GLOBAL_ADMIN`.
-   **Corpo da Requisição:**
    ```json
    {
        "administradora": { "admCod": 1 },
        "pessoa": { "pesCod": 3 },
        "aduPapel": "GERENTE"
    }
    ```
-   **`aduPapel` (Enum):**
    -   `GERENTE`, `FINANCEIRO`, `OPERACIONAL`, `SUPORTE`.