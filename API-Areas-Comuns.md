# Recurso: Áreas Comuns e Reservas

Este guia cobre dois recursos interligados: o gerenciamento das **Áreas Comuns** (o espaço físico) e a gestão das **Reservas** para essas áreas.

---

## Parte 1: Recurso Área Comum

Gerencia os espaços físicos do condomínio que podem ser utilizados pelos moradores, como salões de festa, churrasqueiras, etc.

**Endpoint Base:** `/api/areascomuns`

### 1.1. Cadastrar Área Comum

Cria uma nova área comum vinculada a um condomínio.

-   **Endpoint:** `POST /api/areascomuns`
-   **Permissão:** Requer permissão de gestão sobre o condomínio (`ROLE_SINDICO_...` ou `ROLE_ADMIN_...`).
-   **Corpo da Requisição:**
    ```json
    {
        "arcNome": "Churrasqueira Gourmet",
        "arcDescricao": "Churrasqueira próxima à piscina, equipada com freezer e mesas.",
        "arcCapacidadeMaxima": 25,
        "arcPermiteReserva": true,
        "condominio": { "conCod": 1 }
    }
    ```
-   **Resposta de Sucesso (201 CREATED):** Retorna o objeto da área comum recém-criada.

### 1.2. Listar Áreas Comuns

Retorna a lista de áreas comuns que o usuário autenticado pode ver.

-   **Endpoint:** `GET /api/areascomuns`
-   **Permissão:** Qualquer usuário com um papel no condomínio (`ROLE_MORADOR_...`, `ROLE_SINDICO_...`, etc.). A lista é filtrada para mostrar apenas as áreas do(s) condomínio(s) aos quais o usuário pertence.

---

## Parte 2: Recurso Reserva de Área Comum

Gerencia as solicitações de reserva para as áreas comuns.

**Endpoint Base:** `/api/reservas`

### 2.1. O Ciclo de Vida da Reserva

-   **`SOLICITADA`**: Estado inicial de uma reserva feita por um morador.
-   **`CONFIRMADA`**: Um gestor (síndico/admin) aprovou a solicitação.
-   **`CANCELADA`**: A reserva foi cancelada pelo morador ou por um gestor.
-   **`REALIZADA`**: A data da reserva já passou, e ela foi concluída com sucesso.

### 2.2. Cadastrar (Solicitar) Reserva

Cria uma nova solicitação de reserva para uma área comum.

-   **Endpoint:** `POST /api/reservas`
-   **Permissão:** Qualquer usuário autenticado pode criar uma reserva para si mesmo.
-   **Corpo da Requisição:**
    ```json
    {
        "dataHoraInicio": "2025-12-24T18:00:00",
        "dataHoraFim": "2025-12-24T23:00:00",
        "observacoes": "Reserva para ceia de Natal.",
        "areaComum": { "arcCod": 1 },
        "unidade": { "uniCod": 1 },
        "solicitante": { "pesCod": 4 }
    }
    ```
-   **Regras de Negócio:** A API retornará um erro `400 Bad Request` se:
    -   A área comum selecionada não permitir reservas (`arcPermiteReserva` for `false`).
    -   Já existir outra reserva confirmada para o mesmo local e horário.

### 2.3. Listar Reservas

Retorna uma lista de reservas visíveis para o usuário.

-   **Endpoint:** `GET /api/reservas`
-   **Permissão:**
    -   Gestores veem todas as reservas de seus condomínios.
    -   Moradores veem apenas as reservas que eles mesmos solicitaram.

### 2.4. Atualizar Reserva (Aprovar/Cancelar)

Permite que um gestor atualize o status de uma reserva.

-   **Endpoint:** `PUT /api/reservas/{id}`
-   **Permissão:** Requer permissão de gestão sobre o condomínio.
-   **Corpo da Requisição:**
    ```json
    {
        "status": "CONFIRMADA",
        "observacoes": "Reserva aprovada pelo síndico."
    }
    ```