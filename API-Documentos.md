# Recurso: Documentos

Este recurso permite o upload e a gestão de documentos importantes do condomínio, como atas de assembleia, regimento interno, balancetes, etc. O sistema oferece um controle de acesso granular para cada documento.

**Endpoint Base:** `/api/documentos`

### 1. O Fluxo de um Documento

1.  **Upload do Arquivo:** O frontend primeiro deve fazer o upload do arquivo para um serviço de storage (como Amazon S3, Google Cloud Storage, etc.). A API **não** recebe o arquivo diretamente, apenas os seus metadados.
2.  **Criação do Registro:** Com o caminho (URL) do arquivo no storage, um `POST` é feito para `/api/documentos` para criar o registro no banco de dados.
3.  **Definição de Permissões (Opcional):** Se o documento for de acesso restrito (`permissaoVisualizar: 'S'`), são feitas chamadas para `/api/documentos/permissoes` para liberar o acesso a pessoas específicas.

---

### 2. Cadastrar Documento

Cria o registro de um novo documento.

-   **Endpoint:** `POST /api/documentos`
-   **Permissão:** Requer permissão de gestão sobre o condomínio.
-   **Corpo da Requisição:**
    ```json
    {
        "nome": "Ata da Assembleia de Agosto 2025",
        "tipo": "application/pdf",
        "caminhoArquivo": "/caminho/no/storage/ata_agosto_2025.pdf",
        "permissaoVisualizar": "S",
        "condominio": { "conCod": 1 },
        "uploader": { "pesCod": 4 }
    }
    ```
-   **`permissaoVisualizar` (Char):**
    -   `'T'`: Todos no condomínio.
    -   `'M'`: Apenas Moradores.
    -   `'A'`: Apenas Administração (Síndico/Admin).
    -   `'S'`: Apenas pessoas Selecionadas.

---

### 3. Conceder Permissão Específica

Libera o acesso de um documento para uma pessoa específica. Só é relevante quando `permissaoVisualizar` é `'S'`.

-   **Endpoint:** `POST /api/documentos/permissoes`
-   **Permissão:** Requer permissão de gestão sobre o condomínio.
-   **Corpo da Requisição:**
    ```json
    {
        "documento": { "docCod": 1 },
        "pessoa": { "pesCod": 5 }
    }
    ```

### 4. Listar Documentos

Retorna uma lista de documentos que o usuário autenticado tem permissão para visualizar.

-   **Endpoint:** `GET /api/documentos`
-   **Permissão:** Qualquer usuário autenticado. O serviço filtra a lista baseado nas regras de `permissaoVisualizar` e nos papéis do usuário.

---

### 5. Deletar Documento

Exclui um registro de documento e todas as suas permissões associadas.

-   **Endpoint:** `DELETE /api/documentos/{id}`
-   **Permissão:** Requer permissão de gestão sobre o condomínio.