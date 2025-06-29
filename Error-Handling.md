# Tratamento de Erros

A API utiliza os códigos de status HTTP padrão para indicar o sucesso ou a falha de uma requisição. Em caso de erro, o corpo da resposta sempre conterá um objeto JSON padronizado para facilitar o tratamento no frontend.

## Formato da Resposta de Erro

```json
{
    "timestamp": "2025-06-28T22:30:00.123456",
    "status": 400,
    "error": "Bad Request",
    "message": "Descrição específica do erro.",
    "path": "/api/recurso/endpoint-com-erro"
}


timestamp: Data e hora em que o erro ocorreu.

status: O código de status HTTP.

error: A frase padrão para o status HTTP (ex: "Not Found").

message: A mensagem principal a ser exibida para o usuário, explicando o motivo do erro de forma clara.

path: O endpoint da API que foi chamado.

Códigos de Erro Comuns
400 Bad Request: A requisição foi malformada. Isso geralmente ocorre por dados faltando ou inválidos no corpo da requisição.

Exemplo: Enviar um CPF com formato inválido resultará na mensagem "O CPF/CNPJ informado é inválido.".

401 Unauthorized: O usuário não está autenticado. Isso pode ocorrer por um token JWT ausente, inválido ou expirado. O frontend deve redirecionar o usuário para a tela de login.

403 Forbidden: O usuário está autenticado, mas não tem permissão para acessar o recurso ou executar a ação solicitada.

Exemplo: Um morador tentando acessar um endpoint de gerenciamento de condomínio.

404 Not Found: O recurso solicitado não foi encontrado no servidor.

Exemplo: Tentar buscar um usuário com um ID que não existe, como em GET /api/pessoas/9999.

500 Internal Server Error: Ocorreu um erro inesperado no servidor que o impediu de completar a requisição. O usuário deve ser orientado a tentar novamente mais tarde.