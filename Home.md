# Bem-vindo à Wiki do CONDIGTAL

Este documento serve como um guia técnico de referência rápida para o desenvolvimento e manutenção do sistema CONDIGTAL. O objetivo é centralizar os padrões de arquitetura, regras de negócio e convenções de código.

O CONDIGTAL é um Sistema de Gestão de Condomínios construído na arquitetura **Server-Side Rendering (SSR)** com **Spring Boot** e **Thymeleaf**.

## Tecnologias Principais

* **Back-end:** Java 21, Spring Boot, Spring Data JPA (Hibernate), Spring Security, PostgreSQL.
* **Front-end:** Thymeleaf, Bootstrap 5 (via WebJars), JavaScript (Fetch API), Boxicons.

---

## Arquitetura do Projeto

A aplicação segue um padrão Model-View-Controller (MVC) estrito, com lógica de negócio centralizada nos serviços.

1.  **@Controller (View Controllers)**
    * Responsáveis por processar requisições HTTP, interagir com os `Services` e retornar o nome do template Thymeleaf (`String`) com o `Model` populado.
    * **Não** devem conter lógica de negócio.
    * Para submissões de formulários assíncronos (modais), retornam `Object` (veja Padrões de Desenvolvimento).

2.  **@Service**
    * Contêm toda a lógica de negócio principal (validações, cálculos, orquestração).
    * Devem ser anotados com `@Transactional` em métodos que realizam escrita ou consultas complexas para garantir a integridade dos dados.

3.  **@Repository**
    * Interfaces Spring Data JPA para acesso direto aos dados. Podem conter `Specifications` para consultas complexas.

4.  **Front-end (Thymeleaf e JavaScript)**
    * A renderização principal é feita no servidor.
    * O JavaScript (`static/js/`) é utilizado para interações dinâmicas, como abertura de modais e submissão assíncrona de formulários.
    * **`app.js`**: Contém lógica global (ex: inicializador de modal estático, toggler de tema).
    * **`sidebar.js`**: Contém a lógica do menu lateral e do modal de perfil.
    * **`[modulo].js`**: Contém a lógica específica da página (ex: `unidades.js`, `contratos.js`, `ocorrencias.js`).

---

## Padrões de Desenvolvimento Essenciais

Para manter a consistência, todos os novos desenvolvimentos devem seguir estes padrões:

### 1. Padrão de Submissão Assíncrona (Modais)

Este é o padrão principal para interações de CRUD (Criar/Editar) no sistema para evitar recarregamentos de página.

1.  **HTML**: O botão (ex: "Nova Unidade") abre um modal (`#formModal`). O conteúdo do formulário (ex: `fragments/unidade-form.html`) é carregado via `fetch`.
2.  **JavaScript**: O arquivo JS (ex: `unidades.js`) intercepta o `submit` do formulário.
3.  **Controller (`@PostMapping`)**:
    * O método **NÃO** é anotado com `@ResponseBody`.
    * Recebe `Model model` como parâmetro.
    * Retorna `Object`.
4.  **Fluxo de Resposta**:
    * **EM CASO DE SUCESSO:**
        * O Controller salva a entidade.
        * Popula o `model` com a entidade/DTO atualizado (ex: `model.addAttribute("unidade", unidadeSalva)`).
        * Retorna a `String` do fragmento do item: `return "fragments/unidade-card :: card";`.
    * **EM CASO DE ERRO (Validação, etc.):**
        * O Controller retorna um `ResponseEntity` com o erro:
          `return ResponseEntity.badRequest().body(Map.of("message", e.getMessage()));`
5.  **JavaScript (Tratamento)**:
    * O JS aguarda a resposta como `response.text()`.
    * Tenta `JSON.parse(responseHtml)`.
    * Se **falhar** (é HTML): O JS exibe um SweetAlert2 de "Sucesso", fecha o modal e atualiza o DOM (faz `prepend` ou `replaceWith` do `responseHtml`).
    * Se **funcionar** (é JSON): O JS exibe um SweetAlert2 de "Erro" com a mensagem do JSON, mantendo o modal aberto para correção.

### 2. Regra de Negócio: Múltiplas Unidades por Morador

* **Contexto**: Um usuário com `UserRole.MORADOR` pode ser um ocupante legal (`Ocupante`) de múltiplas unidades (ex: proprietário de 2 apartamentos).
* **Regra**: Toda a lógica de validação de acesso no back-end (Services, Specifications) que verifica a permissão de um morador **deve** ser projetada para lidar com uma `List<Unidade>` (as unidades que ele ocupa), e não presumir um único vínculo.

---

## Propriedade

Este projeto é um produto comercial.

**Copyright (c) 2025 Horizon AJ Soluções Digitais Ltda. Todos os direitos reservados.**