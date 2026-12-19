# API REST de TODO list (Exercício 4.1)

API mínima em FastAPI que gerencia tarefas em memória (POST, GET e PUT).

## Como rodar

```bash
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

## Contrato

| Método | Rota            | Corpo                                   | Resposta |
|--------|-----------------|-----------------------------------------|----------|
| GET    | `/health`       | —                                       | `200` `{"status":"ok"}` |
| POST   | `/tarefas`      | `{"titulo": "..."}`                     | `201` tarefa criada |
| GET    | `/tarefas`      | —                                       | `200` lista de tarefas |
| GET    | `/tarefas/{id}` | —                                       | `200` tarefa ou `404` |
| PUT    | `/tarefas/{id}` | `{"titulo": "...", "concluida": bool}`  | `200` tarefa atualizada ou `404` |

Os dados ficam em memória e zeram ao reiniciar a API.
