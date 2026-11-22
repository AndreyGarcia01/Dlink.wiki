# Deploy

A aplicação roda numa **AWS EC2 (Ubuntu)** e é publicada automaticamente pelo **GitHub Actions** a cada merge na `main`. Ninguém faz deploy à mão.

- **Produção:** https://deaflink.duckdns.org
- **Banco:** PostgreSQL na Neon (região `sa-east-1`, São Paulo)

## Ambientes

| Ambiente | Onde roda | Banco | Como atualiza |
|---|---|---|---|
| Desenvolvimento | Computador do desenvolvedor (`npm run dev` + `npm run dev:server`) | Branch de desenvolvimento na Neon | Ao salvar o arquivo |
| Produção | AWS EC2 + Nginx + PM2 | Branch `production` na Neon | Automático, a cada merge na `main` |

## Pipeline de CI/CD

```mermaid
flowchart LR
    pr["Pull request"] --> ci["CI<br/>lint, tipos, testes<br/>com cobertura, build"]
    pr --> codeql["CodeQL<br/>análise de segurança"]
    ci -- "verde" --> merge["Merge na main"]
    codeql -- "sem alertas" --> merge
    merge --> ci2["CI na main"]
    ci2 -- "qualidade aprovada" --> deploy["Job deploy do CI<br/>(chama o deploy.yml)"]
    deploy -- "chave do usuário de deploy<br/>(privilégio mínimo)" --> aws["AWS IAM<br/>usuário github-deploy-dlink"]
    aws -- "SSM Run Command<br/>(sem SSH, sem porta aberta)" --> ec2["EC2: baixa o código, instala,<br/>migra o banco, gera o site<br/>e reinicia a API"]
    ec2 --> check["Confere /api/health<br/>e a página inicial"]
```

### Workflows (`.github/workflows/`)

| Arquivo | Quando roda | O que faz |
|---|---|---|
| `ci.yml` | Todo push e pull request | ESLint → checagem de tipos → testes com cobertura (falha abaixo de 75% no backend ou 25% no frontend) → build → SonarCloud. Em push na `main`, com a qualidade aprovada, chama o deploy |
| `codeql.yml` | Push e PR na `main` e toda segunda-feira | Análise de segurança do código; alertas aparecem em *Security → Code scanning* e bloqueiam o PR |
| `deploy.yml` | Chamado pelo job `deploy` do `ci.yml` (workflow reutilizável), ou na mão em *Actions → Deploy → Run workflow* (só na `main`) | Publica na EC2, pelo AWS Systems Manager (SSM), exatamente o commit que o CI testou |

Se o CI falhar (lint, tipo, teste ou cobertura), o deploy **não acontece** e a versão no ar continua a anterior.

O deploy é uma etapa do próprio CI (e não um workflow disparado por outro), então ele só roda para código que já está na `main`; código de pull request ou de fork nunca chega na EC2. As dependências são instaladas com `npm ci --ignore-scripts` (scripts de instalação de terceiros não rodam) e o Prisma Client é gerado num passo explícito (`npm run db:generate`).

### O que o deploy faz na EC2 (`deploy/deploy.sh`)

1. Baixa o código e coloca a pasta exatamente no commit que o CI testou (`git reset --hard <sha>`). Guarda uma cópia do `.env` antes, por segurança.
2. Reinstala as dependências **só se o `package-lock.json` mudou** (economiza memória na EC2).
3. `npm run db:generate` (Prisma Client) e `npm run db:migrate` (`prisma migrate deploy`: aplica só as migrations novas).
4. `npm run build` gera o site em `dist/`, que o Nginx entrega.
5. Reinicia a API no PM2 (`dlink-api`) e roda `pm2 save`.
6. Confere se `http://localhost:3333/api/health` responde; se não, mostra o log da API e falha.

### Como o GitHub entra na AWS

O deploy **não usa SSH nem a chave `.pem` da EC2**:

1. O GitHub Actions usa a chave de acesso do usuário IAM `github-deploy-dlink`, guardada nos *Secrets* do repositório.
2. Esse usuário só tem permissão para mandar comandos (`ssm:SendCommand`) para **esta** instância e com o documento `AWS-RunShellScript`, e para acompanhar o resultado (política `deploy-dlink-ssm`). Ele não acessa o console nem nenhum outro recurso da conta.
3. O **SSM Agent** (já vem no Ubuntu da AWS) recebe o comando e roda o `deploy.sh` como o usuário `ubuntu`. A EC2 tem a role `dlink-ec2-ssm` (política `AmazonSSMManagedInstanceCore`) para falar com o SSM.

Assim a porta 22 fica fechada; o acesso administrativo ao terminal é feito pelo **Session Manager** do console da AWS.

### Configuração no GitHub

Em *Settings → Secrets and variables → Actions*:

| Tipo | Nome | Conteúdo |
|---|---|---|
| Secret | `AWS_ACCESS_KEY_ID` | Chave de acesso do usuário `github-deploy-dlink` |
| Secret | `AWS_SECRET_ACCESS_KEY` | Segredo dessa chave |
| Variable | `AWS_REGION` | Região da EC2 (`us-east-2`) |
| Variable | `EC2_INSTANCE_ID` | ID da instância (`i-...`) |
| Secret | `EC2_HOST` | `deaflink.duckdns.org` (usado para conferir o site no fim) |
| Secret | `SONAR_TOKEN` | Token do SonarCloud |

Senhas do banco e o `JWT_SECRET` **não** ficam no GitHub: ficam só no `.env` da EC2 (`/home/ubuntu/Dlink/.env`, permissão `600`).

## Infraestrutura da EC2 (configuração feita uma vez)

- **Ubuntu** com Node.js 20, Nginx, PM2 e Certbot.
- **Nginx** (`/etc/nginx/sites-enabled/`):
  - porta 80 redireciona para HTTPS;
  - porta 443 com certificado Let's Encrypt;
  - `/` entrega `/home/ubuntu/Dlink/dist` (com `try_files ... /index.html` para a SPA);
  - `/api` faz proxy para `http://localhost:3333`, repassando o IP real do usuário (`X-Real-IP`, `X-Forwarded-For`) — usado pelo limite de requisições por IP.
- **PM2** mantém a API rodando e religa sozinho depois de reiniciar a máquina (`pm2 startup` + `pm2 save`).
- **Swap de 2 GB** (`/swapfile`), porque a máquina é pequena e a instalação de dependências precisava de mais memória.
- **Security Group:** entram só as portas 80 e 443. A 22 (SSH) e a 3333 (API) ficam fechadas: o deploy e o terminal usam o SSM, e só o Nginx fala com a API.
- **SSM:** SSM Agent ativo e role `dlink-ec2-ssm` anexada à instância (aparece como *Online* no Fleet Manager).
- **Domínio:** `deaflink.duckdns.org` aponta para o IP da EC2.

## Como voltar para a versão anterior (rollback)

1. No GitHub, abra o pull request que causou o problema e clique em **Revert**. O GitHub cria um PR desfazendo as mudanças.
2. Faça o merge desse PR. O CI roda e o deploy publica a versão anterior automaticamente.

Para republicar a `main` atual sem mudar código (por exemplo, depois de religar a EC2): *Actions → Deploy → Run workflow*.

## Logs e diagnóstico na EC2

```bash
pm2 status                              # a API está rodando?
pm2 logs dlink-api --lines 50           # últimos logs da API
sudo tail -n 50 /var/log/nginx/error.log
curl http://localhost:3333/api/health
free -h                                  # memória e swap
```
