# servisum-deploy

Definições (docker compose) das stacks de produção do ServiSum no Portainer. O Portainer lê estes
arquivos direto deste repositório (stacks baseadas em git) e recria os containers quando o webhook
de redeploy é chamado pelo pipeline do GitHub Actions de cada app.

| Arquivo                         | Stack no Portainer | Imagem                                       | Disparado por                     |
| ------------------------------- | ------------------ | -------------------------------------------- | --------------------------------- |
| `backend/docker-compose.yml`    | `servisum-api`     | `ghcr.io/servisum/servsoft-backend:latest`   | push na `main` de servsoft-backend |
| `frontend/docker-compose.yml`   | `servisum-web`     | `ghcr.io/servisum/frontend-backstage:latest` | push na `main` de frontend-backstage |

**Este repositório é público: nunca coloque senha, token, URL de webhook ou qualquer valor de
ambiente aqui.** Toda variável é referenciada como `${NOME}` e o valor fica só nas env vars da stack
no Portainer.

O banco (`mysql-db`) e o `gotenberg` ficam fora deste repo, na stack `servisum-backend` do Portainer,
de propósito: redeploy de aplicação nunca toca no container do banco.

Guia completo (histórico, rollback, decisões): `docs/guias/DEPLOY-PRODUCAO.md` no repo de workspace.
