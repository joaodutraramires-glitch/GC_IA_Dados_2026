# API de Personagens de Westeros

API REST para cadastrar, consultar, atualizar e remover personagens de Westeros, feita com **FastAPI**, **Pydantic** e **SQLModel** (banco SQLite).

## Funcionalidades

- **Nível 1:** CRUD completo de personagens, com filtro opcional por casa.
- **Nível 2:** validação com Pydantic (erro `422`) e persistência em SQLite com SQLModel.
- **Nível 3 (bônus):** paginação na listagem com `offset` e `limit`.

## Como instalar e rodar

1. Clone o repositório e entre na pasta do projeto:

   ```bash
   git clone <URL-DO-REPOSITORIO>
   cd <NOME-DA-PASTA>
   ```

2. (Opcional) Crie e ative um ambiente virtual:

   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   # Linux/macOS
   source .venv/bin/activate
   ```

3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Rode a API:

   ```bash
   uvicorn main:app --reload
   ```

5. Abra o Swagger para testar as rotas: http://127.0.0.1:8000/docs

O arquivo do banco (`westeros.db`) é criado automaticamente na primeira execução.

## Modelo do personagem

| Campo    | Tipo    | Regra                                       |
|----------|---------|---------------------------------------------|
| `id`     | inteiro | gerado automaticamente                      |
| `nome`   | texto   | obrigatório                                 |
| `casa`   | texto   | obrigatório (ex.: Stark, Lannister)         |
| `titulo` | texto   | opcional (ex.: "Rei do Norte")              |
| `idade`  | inteiro | opcional, não pode ser negativa             |
| `vivo`   | boolean | padrão `true`                               |

Exemplo de JSON:

```json
{
  "nome": "Arya Stark",
  "casa": "Stark",
  "titulo": "Ninguém",
  "idade": 18,
  "vivo": true
}
```

## Endpoints

| Método | Rota                  | O que faz                                              | Status esperado              |
|--------|-----------------------|--------------------------------------------------------|------------------------------|
| POST   | `/personagens`        | Cadastra um personagem                                 | `201` (ou `422` se inválido) |
| GET    | `/personagens`        | Lista personagens (filtro `?casa=Stark`, paginação `?offset=0&limit=10`) | `200`        |
| GET    | `/personagens/{id}`   | Busca um personagem                                    | `200`, ou `404` se não existir |
| PUT    | `/personagens/{id}`   | Atualiza um personagem (envia todos os campos)         | `200`, `404` ou `422`        |
| DELETE | `/personagens/{id}`   | Remove um personagem                                   | `204`, ou `404` se não existir |

### Paginação

- `offset`: quantos registros pular (padrão `0`, mínimo `0`).
- `limit`: quantos registros retornar (padrão `10`, mínimo `1`, máximo `100`).
- Pode ser combinada com o filtro: `/personagens?casa=Stark&limit=2&offset=0`.

## Validações

- `nome` e `casa` são obrigatórios e não podem ser vazios.
- `idade` não pode ser negativa.
- Em qualquer violação, a API responde `422`.

## Prints do `/docs`

> Substitua pelos seus prints (salve as imagens na pasta `prints/`).

### Rotas no Swagger
![Rotas](prints/rotas.png)

### POST - cadastro (201)
![POST](prints/post-201.png)

### POST - validação (422)
![422](prints/post-422.png)

### GET - listagem com filtro e paginação (200)
![GET](prints/get-lista.png)

### GET por id inexistente (404)
![404](prints/get-404.png)

### PUT e DELETE
![PUT](prints/put-200.png)
![DELETE](prints/delete-204.png)
