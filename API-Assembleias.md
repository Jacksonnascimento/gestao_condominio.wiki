# Recurso: Assembleias

Este é um módulo completo para a gestão de assembleias de condomínio. Ele é composto por quatro recursos interligados que cobrem todo o ciclo de vida de uma assembleia.

### O Fluxo de uma Assembleia

Para um correto funcionamento, o frontend deve seguir a seguinte ordem lógica:

1.  **Criar a Assembleia:** Primeiro, cadastra-se o evento principal (data, hora, descrição) usando o recurso `/api/assembleias`.
2.  **Adicionar Tópicos (Pautas):** Em seguida, adicionam-se as pautas que serão discutidas e votadas usando `/api/assembleias/topicos`.
3.  **Adicionar Participantes:** Registram-se as pessoas que estão habilitadas a participar e votar na assembleia via `/api/assembleias/participantes`.
4.  **Registrar Votos:** Por fim, os votos de cada participante para cada tópico são registrados em `/api/assembleias/votos`.

---

## Parte 1: Gestão da Assembleia

**Endpoint Base:** `/api/assembleias`

-   **`POST /api/assembleias`**: Cria um novo registro de assembleia.
    -   **Permissão:** Requer papel de gestão no condomínio (`ROLE_SINDICO_...`, `ROLE_ADMIN_...`).
    -   **Corpo da Requisição:**
        ```json
        {
            "assDescricao": "Assembleia Geral Ordinária de Fim de Ano",
            "assDataHora": "2025-12-10T20:00:00",
            "condominio": { "conCod": 1 }
        }
        ```

-   **`GET /api/assembleias`**: Lista as assembleias de acordo com a permissão do usuário.
    -   **Parâmetro de Query:** `ativas=false` para incluir as inativas.

-   **`PUT /api/assembleias/{id}/inativar`**: Inativa uma assembleia.
    -   **Regra de Negócio:** Não é possível inativar se a assembleia possuir tópicos, participantes ou documentos vinculados.

---

## Parte 2: Gestão dos Tópicos (Pautas)

**Endpoint Base:** `/api/assembleias/topicos`

-   **`POST /api/assembleias/topicos`**: Adiciona um tópico (pauta) a uma assembleia existente.
    -   **Permissão:** Gestor do condomínio.
    -   **Corpo da Requisição:**
        ```json
        {
            "aspDescricao": "Votação para aprovação das contas do ano",
            "assembleia": { "assCod": 1 }
        }
        ```

-   **`GET /api/assembleias/topicos/por-assembleia/{assembleiaId}`**: Lista todos os tópicos de uma assembleia específica.

-   **`DELETE /api/assembleias/topicos/{id}`**: Exclui um tópico.
    -   **Regra de Negócio:** Um tópico não pode ser excluído se já existirem votos registrados para ele.

---

## Parte 3: Gestão dos Participantes

**Endpoint Base:** `/api/assembleias/participantes`

-   **`POST /api/assembleias/participantes`**: Adiciona uma pessoa como participante de uma assembleia.
    -   **Permissão:** Gestor do condomínio.
    -   **Corpo da Requisição:**
        ```json
        {
            "assembleia": { "assCod": 1 },
            "pessoa": { "pesCod": 4 }
        }
        ```
    -   **Regra de Negócio:** Uma pessoa só pode ser adicionada uma vez à mesma assembleia.

-   **`GET /api/assembleias/participantes/por-assembleia/{assembleiaId}`**: Lista todos os participantes de uma assembleia.

-   **`PUT /api/assembleias/participantes/{assCod}/{pesCod}`**: Atualiza um participante, usado principalmente para registrar a presença (`"participacao": true`).

-   **`DELETE /api/assembleias/participantes/{assCod}/{pesCod}`**: Remove um participante de uma assembleia.

---

## Parte 4: Gestão dos Votos

**Endpoint Base:** `/api/assembleias/votos`

-   **`POST /api/assembleias/votos`**: Registra o voto de um participante em um tópico.
    -   **Permissão:** O usuário autenticado só pode registrar o voto para si mesmo.
    -   **Corpo da Requisição:**
        ```json
        {
            "topico": { "aspCod": 1 },
            "pessoa": { "pesCod": 4 },
            "voto": "SIM"
        }
        ```
    -   **Valores para `voto` (Enum):** `SIM`, `NAO`, `ABSTENCAO`.
    -   **Regras de Negócio:** A API retornará erro se:
        -   O usuário não for um participante registrado na assembleia.
        -   O usuário já tiver votado neste tópico.

-   **`GET /api/assembleias/votos/por-topico/{topicoId}`**: Endpoint especial que retorna o resultado da votação de um tópico.
    -   **Se o usuário for Gestor (`ROLE_SINDICO_`, `ROLE_ADMIN_`):** Retorna a lista completa de votos, mostrando quem votou e qual foi o voto.
    -   **Se o usuário for Morador:** Retorna um resultado consolidado e anônimo, sem expor os votos individuais:
        ```json
        {
            "votosSim": 15,
            "votosNao": 5,
            "votosAbstencao": 2,
            "totalDeVotos": 22
        }
        ```