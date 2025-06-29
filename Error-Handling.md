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


