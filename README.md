# CodeAnvil deploy

Action do GitHub para publicar o seu site no [CodeAnvil](https://codeanvil.dev).

A cada push no ramo principal, a action:

1. constrói a imagem Docker do seu projeto (amd64);
2. envia a imagem ao CodeAnvil com o token OIDC do GitHub;
3. pede o deploy.

Você não precisa copiar nenhuma chave nem senha para o GitHub. A autenticação usa a identidade do próprio workflow (OIDC), e o CodeAnvil só aceita pedidos do repositório, do ramo e do environment que você registrou conosco.

## Como usar

1. No seu repositório, crie o environment `production` (Settings → Environments) e restrinja-o ao seu ramo principal.
2. Envie para nós o link do repositório. Nós registramos a identidade de deploy do seu site.
3. Crie o arquivo `.github/workflows/codeanvil-deploy.yml`:

```yaml
name: Deploy no CodeAnvil

on:
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: CristianoCarvalho86/codeanvil-deploy@v1
        with:
          site: o-slug-do-seu-site
```

## Entradas

| Nome | Obrigatória | Padrão | Descrição |
|---|---|---|---|
| `site` | sim | | O slug do seu site no CodeAnvil. |
| `context` | não | `.` | Pasta do contexto do `docker build`. |
| `dockerfile` | não | `Dockerfile` | Caminho do Dockerfile. |
| `api` | não | `https://api.codeanvil.dev` | URL da API do CodeAnvil. |

## O que esperar

- A etapa fica verde quando o CodeAnvil **aceita** o deploy e mostra o `deploymentId`. Se o novo site não ficar saudável, o CodeAnvil volta sozinho para a versão anterior.
- Limites: imagem `amd64` e tamanho máximo informado pela API. Guardamos as 5 últimas versões de cada site.
- Para voltar a uma versão anterior, faça `git revert` e push, ou peça ao suporte.
- A action não funciona em `pull_request`: só o workflow do ramo protegido pode publicar.

## Licença

MIT. Veja [LICENSE](LICENSE).
