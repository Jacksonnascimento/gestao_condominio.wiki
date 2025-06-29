# Modelo de Dados

Esta seção descreve as principais entidades do banco de dados e seus relacionamentos, servindo como uma referência rápida para entender a estrutura de dados do sistema.

## Diagrama de Relacionamento (Simplificado)

(Você pode gerar um diagrama ER e adicionar a imagem aqui para uma visualização mais clara)

## Descrição das Tabelas Principais

-   **`GC_PESSOA`**: Tabela central que armazena dados de indivíduos (F) e empresas (J). É a base para usuários, moradores, síndicos, etc.
    -   *Relaciona-se com quase todas as outras tabelas que envolvem um ator.*

-   **`GC_ADMINISTRADORA`**: Representa uma empresa que administra condomínios.
    -   *Relaciona-se com `GC_PESSOA` para obter os dados da empresa e do responsável.*

-   **`GC_CONDOMINIO`**: Armazena as informações de cada condomínio.
    -   *Relaciona-se com `GC_ADMINISTRADORA` (opcional).*

-   **`GC_UNIDADE`**: Representa uma unidade individual (apartamento, sala comercial) dentro de um condomínio.
    -   *Relaciona-se com `GC_CONDOMINIO`.*

-   **`GC_MORADOR`**: Tabela de associação que vincula uma `GC_PESSOA` a uma `GC_UNIDADE`, definindo o tipo de relacionamento (ex: `PROPRIETARIO`, `INQUILINO`).

-   **`GC_USUARIO_CONDOMINIO`**: Tabela de associação que define os papéis de uma `GC_PESSOA` em um `GC_CONDOMINIO` (ex: `SINDICO`, `MORADOR`).

-   **`GC_FINANCEIRO_COBRANCA`**: Tabela principal do módulo financeiro, armazena cada taxa, multa ou outra cobrança direcionada a uma `GC_UNIDADE`.

-   **`GC_ASSEMBLEIA`**: Define as assembleias de um condomínio.
    -   *`GC_ASSEMBLEIA_TOPICO`*: As pautas a serem discutidas.
    -   *`GC_ASSEMBLEIA_PARTICIPANTE`*: Quem está habilitado a participar.
    -   *`GC_ASSEMBLEIA_VOTO`*: Os votos de cada participante em cada pauta.

-   **`GC_DOCUMENTO`**: Gerencia os metadados de arquivos (atas, regimentos) e suas permissões.
    -   *`GC_DOCUMENTO_PERMISSAO_VISUALIZAR`*: Tabela de associação para permissões específicas.

Para uma visão completa de todas as colunas, tipos e constraints, consulte o arquivo `Banco de dados PostgreSQL.sql`.