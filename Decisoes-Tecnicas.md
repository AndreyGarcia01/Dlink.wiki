# Decisões Técnicas (ADRs)

Registro das principais decisões de arquitetura: o contexto, a escolha e as consequências. Inclui as mudanças em relação ao que o RFC previa.

---

## ADR-001 — PostgreSQL gerenciado na Neon

- **Contexto:** o RFC definiu PostgreSQL. Manter um banco instalado na própria EC2 exigiria cuidar de backup, atualização e segurança.
- **Decisão:** usar PostgreSQL serverless da **Neon**, na região `sa-east-1` (São Paulo).
- **Consequências:** backups e disponibilidade ficam com o provedor; a Neon permite criar **branches de banco**, usadas para separar desenvolvimento e produção. Em troca, a aplicação depende de um serviço externo.

## ADR-002 — Prisma ORM

- **Decisão:** acessar o banco pelo **Prisma**.
- **Motivo:** tipos gerados a partir do `schema.prisma` (erros aparecem no editor), migrations versionadas no Git e consultas parametrizadas (protege contra SQL injection).
- **Consequência:** toda mudança no banco passa pelo `schema.prisma` + uma migration. Uma coluna criada sem migration (`requires_interpreter`) foi corrigida depois com a migration `20261121180000_add_requires_interpreter`.

## ADR-003 — Autenticação JWT stateless

- **Decisão:** login gera um **JWT** com `id` e `role`, válido por **1 dia**; o `authMiddleware` valida o token em cada requisição.
- **Motivo:** a API não precisa guardar sessão; o `role` no token permite o controle de acesso por perfil (RN01).
- **Consequências:** não dá para "derrubar" um token antes de vencer (por isso a validade curta). Quando o token vence, o `api.ts` trata o 401 num lugar só e devolve o usuário para o login.

## ADR-004 — Uma tabela de usuários para candidatos e empresas

- **Decisão:** tabela `users` única com o campo `role` (`candidate` / `company`).
- **Motivo:** login, cadastro e autenticação são iguais para os dois perfis.
- **Consequência:** campos específicos de cada perfil são opcionais na tabela.

## ADR-005 — AWS EC2 + Nginx + PM2 (sem Docker)

- **Contexto:** a disciplina pede deploy em nuvem com controle da infraestrutura e veta plataformas que escondem o backend (Vercel, Netlify, Render).
- **Decisão:** **EC2 Ubuntu** com **Nginx** (HTTPS e proxy reverso) e **PM2** (mantém a API rodando).
- **Motivo:** controle total do servidor, HTTPS com Let's Encrypt, e o site e a API no mesmo domínio (sem problemas de CORS).
- **Consequências:** a configuração do servidor é manual e foi documentada em [[Deploy]]. Por ser uma máquina pequena, foi preciso configurar swap e evitar reinstalar dependências sem necessidade. Docker fica como melhoria futura.

## ADR-006 — CI/CD no GitHub Actions

- **Decisão:** três workflows: `ci.yml` (qualidade), `codeql.yml` (segurança) e `deploy.yml` (entrega).
- **Motivo:** nada chega na produção sem passar por lint, tipos, testes com meta de cobertura e análise de segurança. O deploy usa exatamente o commit que o CI aprovou.
- **Consequência:** as actions são fixadas por SHA (proteção da cadeia de suprimentos) e precisam ser atualizadas de vez em quando.

## ADR-007 — Navegação por estado no `App.tsx` (desvio do RFC)

- **Contexto:** o RFC previa **React Router** e **Context API**.
- **Decisão:** a navegação é feita por um estado (`view`) no `App.tsx`, e o usuário logado fica no `App` e no `localStorage`.
- **Motivo:** o sistema tem poucas telas e dois perfis; um estado simples resolveu sem dependências extras.
- **Consequências:** as telas não têm URL própria (não dá para abrir direto `/perfil`). Se o número de telas crescer, migrar para React Router.

## ADR-008 — Vídeo em Libras como link (desvio do RF08)

- **Contexto:** o RF08 prevê "envio de vídeo". Guardar vídeos exigiria armazenamento de arquivos (ex.: S3), limite de tamanho e processamento.
- **Decisão:** o candidato informa o **link** do vídeo (YouTube, Google Drive etc.), validado como `http(s)` na API e no frontend.
- **Consequências:** o vídeo fica hospedado em plataformas já otimizadas para streaming (atende o RNF03 e a RN05) e a EC2 não precisa guardar arquivos grandes. Em troca, o candidato precisa publicar o vídeo em outro lugar.

## ADR-009 — Testes do backend com Prisma mockado

- **Decisão:** nos testes, o Prisma é trocado por um mock (`Server/__tests__/helpers.ts`), e a API é chamada pelo Supertest.
- **Motivo:** testes rápidos, sem banco nem internet, rodando no CI, e capazes de simular erros e acessos indevidos.
- **Consequência:** não testam o SQL de verdade; isso fica coberto pelo Prisma e pelos testes manuais no ambiente de desenvolvimento.

## ADR-010 — Notificação gravada na mesma transação da candidatura

- **Contexto:** o RF18 pede que a empresa seja avisada de cada candidatura.
- **Decisão:** a candidatura e a notificação são gravadas juntas com `prisma.$transaction([...])`. O mesmo vale para o status da candidatura e o aviso ao candidato.
- **Motivo:** ou as duas coisas entram no banco, ou nenhuma: não existe candidatura sem aviso nem aviso de candidatura que falhou.
- **Consequência:** os avisos aparecem quando o usuário abre o painel (não são em tempo real). Notificação em tempo real (WebSocket) ou por e-mail fica como melhoria futura.

## ADR-011 — Área pública aberta a partir do login

- **Contexto:** o RFC prevê uma área pública (vagas e direitos sem login). Na primeira versão ela era a tela inicial, mas quem já tinha conta caía nela a cada recarga da página e precisava clicar em "Entrar" toda vez.
- **Decisão:** quem não está logado abre no **login**; a área pública abre pelo botão "Ver vagas sem cadastro" e tem o botão "Entrar" para voltar. A API expõe `/api/public/*` com `select` explícito, só com campos que podem ser públicos.
- **Consequência:** recarregar a página ou sair da conta sempre leva ao login. Nenhuma rota pública devolve candidaturas, e-mails ou ids de usuários (RN09); há testes que conferem os campos liberados.

## ADR-012 — Conteúdos sobre direitos versionados em migration

- **Decisão:** os textos sobre direitos trabalhistas entram no banco por uma migration idempotente, escrita em linguagem simples e com as leis citadas (Lei 8.213/1991, Lei 14.768/2023, Lei 10.436/2002, Decreto 5.626/2005, LBI 13.146/2015 e Lei 7.853/1989).
- **Motivo:** o conteúdo existe igual em todos os ambientes (produção e desenvolvimento) e qualquer mudança passa por revisão no PR.
- **Consequência:** mudar um texto exige uma nova migration; um painel de administração de conteúdos fica como melhoria futura.

## ADR-013 — Deploy pelo AWS Systems Manager (SSM), em vez de SSH

- **Contexto:** a primeira versão do deploy entrava na EC2 por SSH, com a chave privada da máquina guardada no GitHub e a porta 22 aberta para a internet. O Portfólio Directions marca "deploy via SSH" como **Não Usar**.
- **Decisão:** o GitHub Actions manda o `deploy.sh` para a EC2 pelo **SSM Run Command**, autenticado com um usuário IAM exclusivo (`github-deploy-dlink`) de **privilégio mínimo**: só pode enviar o comando de deploy para esta instância e acompanhar o resultado.
- **Alternativa preferida e por que não foi usada:** OIDC (o GitHub troca um token por credenciais temporárias, sem nenhuma chave guardada). O plano gratuito da conta AWS bloqueia provedores de identidade, e liberar exigiria trocar o plano da conta, removendo os limites de gasto. Fica como melhoria quando a conta mudar de plano.
- **Consequências:** a chave do usuário de deploy é de longa duração; por isso fica só nos *Secrets* do GitHub, não tem acesso ao console e deve ser trocada periodicamente (IAM → usuário → Credenciais de segurança). A porta 22 pode ser fechada; o terminal da EC2 passa a ser aberto pelo Session Manager. Cada deploy fica registrado no histórico do SSM.

## ADR-014 — Validação do domínio do e-mail no cadastro (sem link de confirmação)

- **Contexto:** sem nenhuma checagem, dava para criar conta com e-mails inventados (ex.: `maria@asdkjasd.com`).
- **Decisão:** no cadastro, a API confere o formato do e-mail e consulta o DNS do domínio: só aceita se ele tiver registro **MX** (servidor de e-mail configurado). A checagem fica em `Server/lib/email.ts`, sem expressão regular (tempo linear) e com limite de tempo na consulta. Se o DNS estiver fora do ar, o cadastro passa, para o site não travar.
- **Alternativa e por que não foi usada:** confirmação por link enviado ao e-mail. Exige um serviço de envio (o AWS SES começa em *sandbox* e só envia para endereços verificados; serviços como Resend exigem domínio próprio verificado, e o DuckDNS não serve), mais uma tabela de tokens, telas novas e mudança no login.
- **Consequência:** domínios que não existem ou não recebem e-mail são recusados, mas um endereço inexistente num domínio real (ex.: `qualquercoisa@gmail.com`) ainda passa. A confirmação por link fica como melhoria futura.
