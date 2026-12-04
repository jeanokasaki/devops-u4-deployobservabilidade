# devops-u4-deployobservabilidade

![CI/CD](https://github.com/SEU_USUARIO/devops-u4-deployobservabilidade/actions/workflows/ci-cd.yml/badge.svg)
[![codecov](https://codecov.io/gh/SEU_USUARIO/devops-u4-deployobservabilidade/graph/badge.svg)](https://codecov.io/gh/SEU_USUARIO/devops-u4-deployobservabilidade)

API simples em Python (Flask) com pipeline CI/CD no GitHub Actions, deploy automático
no Render via Docker e monitoramento de disponibilidade.

**URL de produção:** https://SEU-SERVICO.onrender.com

## Endpoints

| Rota | Descrição |
|------|-----------|
| `GET /` | Mensagem e versão |
| `GET /api/items` | Lista de itens (JSON) |
| `GET /api/items/<id>` | Item por id (404 se não existir) |
| `GET /api/status` | Versão, uptime e hora UTC |
| `GET /health` | Health check usado pelo monitor |
| `GET /simular-erro` | Retorna 500 de propósito, para testar alertas |

## Rodar localmente

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
python app.py            # http://localhost:5000
pytest --cov=app         # testes
flake8 .                 # lint
```

## Pipeline (`.github/workflows/ci-cd.yml`)

1. **ci**: instala dependências, roda flake8 e pytest com cobertura.
2. **docker**: (só no `main`) builda e publica a imagem no Docker Hub.
3. **deploy**: (só no `main`) aciona o Deploy Hook do Render.

### Secrets necessários (Settings > Secrets and variables > Actions)

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
- `RENDER_DEPLOY_HOOK_URL`

## Observabilidade

- Logs de cada requisição com timestamp UTC, método, rota e status (visíveis na aba Logs do Render).
- Monitor de disponibilidade apontando para `/health`, com alerta por e-mail.
