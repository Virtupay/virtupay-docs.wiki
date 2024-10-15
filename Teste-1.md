
# API de Transações e Status

## Introdução

Esta API oferece endpoints para lidar com transações Pix e para verificar o status de transações Pix e Status em geral.

### URL Base

```
https://api.exemplo.com
```

### Autenticação

Esta API utiliza [JWT](https://jwt.io) para autenticação. Um token JWT deve ser enviado no cabeçalho de cada requisição.

```bash
Authorization: Bearer {token}
```

## Endpoints

### 1. **Transação Pix**

#### `POST /transacao/pix`

Este endpoint realiza uma transação Pix.

#### Request

- **URL**: `/transacao/pix`
- **Method**: `POST`
- **Content-Type**: `application/json`
- **Corpo da Requisição**:

```json
{
  "valor": 100.50,
  "chave_pix": "chave@pix.com.br",
  "descricao": "Pagamento de serviço"
}
```

#### Response

- **Success Response**:
  - **Code**: `200 OK`
  - **Corpo**:
  
```json
{
  "id_transacao": "12345",
  "status": "sucesso",
  "mensagem": "Pix enviado com sucesso"
}
```

- **Erro de Transação**:
  - **Code**: `400 Bad Request`
  - **Corpo**:

```json
{
  "erro": "Erro ao processar a transação Pix"
}
```

### 2. **Status de Transação Pix**

#### `GET /transacao/pix/status/{id_transacao}`

Este endpoint retorna o status de uma transação Pix.

#### Request

- **URL**: `/transacao/pix/status/{id_transacao}`
- **Method**: `GET`
- **Headers**:
  - **Authorization**: `Bearer {token}`

#### Response

- **Success Response**:
  - **Code**: `200 OK`
  - **Corpo**:
  
```json
{
  "id_transacao": "12345",
  "status": "confirmado",
  "data": "2024-10-13T15:30:00Z"
}
```

### 3. **Status Geral**

#### `GET /status`

Este endpoint retorna o status geral do sistema.

#### Request

- **URL**: `/status`
- **Method**: `GET`
- **Headers**:
  - **Authorization**: `Bearer {token}`

#### Response

- **Success Response**:
  - **Code**: `200 OK`
  - **Corpo**:
  
```json
{
  "status": "operacional",
  "uptime": "99.9%",
  "ultima_verificacao": "2024-10-13T14:00:00Z"
}
```

### 4. **Status de Transação Geral**

#### `GET /transacao/status/{id_transacao}`

Este endpoint retorna o status de qualquer transação (não apenas Pix).

#### Request

- **URL**: `/transacao/status/{id_transacao}`
- **Method**: `GET`
- **Headers**:
  - **Authorization**: `Bearer {token}`

#### Response

- **Success Response**:
  - **Code**: `200 OK`
  - **Corpo**:
  
```json
{
  "id_transacao": "67890",
  "status": "pendente",
  "data": "2024-10-13T16:00:00Z"
}
```

## Headers

- **Content-Type**: `application/json`
- **Authorization**: `Bearer {token}`

## Exemplo de Requisição

```bash
curl --request GET   --url https://api.exemplo.com/transacao/pix/status/12345   --header 'Authorization: Bearer {token}'
```
