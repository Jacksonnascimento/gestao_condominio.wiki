# Guia para o Frontend

Esta página serve como um checklist e guia de alto nível para a equipe de desenvolvimento da interface do usuário (UI). O conteúdo é baseado no documento "Lista de Telas Essenciais para o Frontend" e deve ser usado para orientar a criação das telas e fluxos de navegação.

---

### Módulo 1: Acesso e Perfil (Comum a todos)

-   **Tela de Login**: Onde o usuário insere e-mail e senha para obter o token JWT.
-   **Tela "Meu Perfil"**: Permite que o usuário visualize e edite suas próprias informações cadastrais.
-   **Tela "Alterar Senha"**: Formulário para alteração da senha de login.
-   **Dashboard / Tela Inicial**: A primeira tela após o login. O conteúdo desta tela deve ser dinâmico, variando de acordo com o papel do usuário logado (ex: morador vê suas cobranças, síndico vê métricas do condomínio).

### Módulo 2: Visão do Morador (Foco no Autoatendimento)

-   **Tela "Minhas Cobranças"**: Lista de cobranças financeiras direcionadas à sua unidade, com status (A vencer, Vencida, Paga).
-   **Tela "Áreas Comuns"**: Visualização das áreas comuns disponíveis, com um calendário para checar a disponibilidade.
-   **Tela "Fazer Reserva"**: Formulário para solicitar a reserva de uma área comum.
-   **Tela "Minhas Reservas"**: Lista das reservas solicitadas pelo morador.
-   **Tela de Comunicados**: Mural de avisos e comunicados do condomínio.
-   **Tela "Abrir Chamado"**: Formulário para abrir uma solicitação de manutenção.
-   **Tela "Meus Chamados"**: Acompanhamento do status dos chamados de manutenção abertos pelo morador.
-   **Tela de Documentos**: Acesso aos documentos do condomínio para os quais o morador tem permissão.

### Módulo 3: Gestão do Condomínio (Síndico e Administrador)

-   **Dashboard do Gestor**: Painel com métricas importantes, como inadimplência, total de reservas, chamados abertos e atalhos para as principais funções de gestão.
-   **Tela de Gestão de Moradores e Pessoas**: Listagem e cadastro de todas as pessoas relacionadas ao condomínio.
-   **Tela de Gestão de Unidades**: Listagem, cadastro e edição das unidades do condomínio.
-   **Tela de Gestão Financeira**: Ferramentas para visualizar todas as cobranças, filtrar por status e gerar cobranças em lote (ex: taxa condominial mensal).
-   **Tela de Gestão de Comunicados**: Criação e envio de novos comunicados.
-   **Tela de Gestão de Reservas**: Listagem de todas as solicitações de reserva, com opções para **Aprovar** ou **Rejeitar**.
-   **Tela de Gestão de Manutenção**: Painel para acompanhar todos os chamados do condomínio, atribuir responsáveis e atualizar status.
-   **Tela de Gestão de Documentos**: Ferramentas para fazer upload de novos documentos e gerenciar as permissões de visualização.
-   **Tela de Gestão de Assembleias**: Módulo completo para criar assembleias, pautas, adicionar participantes e acompanhar os resultados das votações.
-   **Tela de Gestão de Papéis**: Interface para atribuir papéis (morador, funcionário, etc.) a um usuário dentro do condomínio.

### Módulo 4: Gestão da Administradora (Gerentes)

-   **Tela "Meus Condomínios"**: Um portal para que o gerente da administradora possa selecionar qual condomínio deseja gerenciar.
-   **Dashboard Consolidado**: Visão geral com métricas de todos os condomínios vinculados à administradora.
-   **Tela de Cadastro de Condomínio**: Formulário para adicionar um novo condomínio sob a gestão da empresa.

### Módulo 5: Painel do Administrador Global (Dono do Sistema)

-   **Dashboard Global**: Métricas gerais da plataforma (total de usuários, condomínios, etc.).
-   **Tela de Gestão de Empresas Administradoras**: Interface para cadastrar e gerenciar as empresas administradoras que usam o sistema.
-   Acesso irrestrito a todas as telas de gestão dos outros módulos para fins de suporte e administração.

---

Esta lista deve ser tratada como um documento vivo. Novas telas podem ser adicionadas e os fluxos detalhados em páginas filhas ou em outras ferramentas de design (como o Figma) conforme o desenvolvimento avança.