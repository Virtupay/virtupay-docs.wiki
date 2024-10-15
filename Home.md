
# API de Autenticação

## Introdução

Essa API permite realizar login em um sistema, utilizando um email e senha, e retorna um token JWT para autenticação.

### URL Base

```
https://api.exemplo.com
```

### Autenticação

Esta API utiliza [JWT](https://jwt.io) para autenticação. Após o login, o token JWT será retornado, e deve ser enviado no cabeçalho de cada requisição subsequente.

```bash
Authorization: Bearer {token}
```

## Endpoints

### 1. **Login**

#### `POST /login`

Este endpoint autentica o usuário e retorna um token JWT.

#### Request

- **URL**: `/login`
- **Method**: `POST`
- **Content-Type**: `application/json`
- **Corpo da Requisição**:

```json
{
  "email": "usuario@example.com",
  "senha": "suaSenhaSecreta"
}
```

#### Response

- **Success Response**:
  - **Code**: `200 OK`
  - **Corpo**:
  
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
}
```

- **Erro de Autenticação**:
  - **Code**: `401 Unauthorized`
  - **Corpo**:

```json
{
  "erro": "Credenciais inválidas"
}
```

## Headers

- **Content-Type**: `application/json`
- **Authorization**: `Bearer {token}`

## Exemplo de Requisição

```bash
curl --request POST   --url https://api.exemplo.com/login   --header 'Content-Type: application/json'   --data '{
    "email": "usuario@example.com",
    "senha": "suaSenhaSecreta"
  }'
```

Após o login bem-sucedido, use o token JWT retornado para autenticar as requisições subsequentes.
