# Requisitos

Origem: RFC do projeto (PAC VII). A coluna **Status** mostra o estado atual no código.

Legenda: ✅ implementado · 🟡 parcial · ⏳ pendente

## Requisitos Funcionais (RF)

### Autenticação

| ID | Requisito | Status | Onde está |
|---|---|---|---|
| RF01 | Criar conta escolhendo o perfil (candidato ou empresa) com nome/razão social, e-mail e senha | ✅ | `CriarConta.tsx`, `POST /api/auth/register` |
| RF02 | Login com e-mail e senha | ✅ | `Login.tsx`, `POST /api/auth/login` |
| RF03 | Validar o formato do e-mail e mostrar erro | ✅ | `Login.tsx` |
| RF04 | Impedir cadastro de e-mail já usado | ✅ | `auth.ts` (register) |
| RF05 | Senha com no mínimo 6 caracteres | ✅ | `CriarConta.tsx` e `auth.ts` |

### Perfil do candidato

| ID | Requisito | Status | Onde está |
|---|---|---|---|
| RF06 | Cadastrar experiências, formação e habilidades | ✅ | `Perfil.tsx`, `PUT /api/profile/me` |
| RF07 | Informar a preferência de comunicação | ✅ | `CriarConta.tsx`, `Perfil.tsx` |
| RF08 | Vídeo de apresentação em Libras | 🟡 | Link para o vídeo (ver [[Decisões Técnicas|Decisoes-Tecnicas]], ADR-008) |
| RF09 | Exibir o perfil do candidato, com o vídeo | ✅ | `Perfil.tsx` (o próprio candidato) e lista de candidatos no `PainelEmpresa.tsx` (a empresa vê perfil e vídeo) |
| RF10 | Editar o perfil a qualquer momento | ✅ | `Perfil.tsx` |

### Empresas e vagas

| ID | Requisito | Status | Onde está |
|---|---|---|---|
| RF11 | Publicar vagas com título, descrição, requisitos e localidade | ✅ | `PainelEmpresa.tsx`, `POST /api/jobs` |
| RF12 | Informar os recursos de acessibilidade da vaga | ✅ | Formulário da vaga no `PainelEmpresa.tsx` (disponível / em implantação), validado em `Server/lib/vagas.ts` |
| RF13 | Visualizar, editar ou encerrar vagas | ✅ | `PainelEmpresa.tsx`, `PUT /api/jobs/:id`, `PATCH /api/jobs/:id/close` |
| RF14 | Filtros por localidade, área e tipo de acessibilidade | ✅ | Busca, localidade, área, regime e acessibilidade no `Dashboard.tsx` |
| RF15 | Detalhes completos da vaga | ✅ | Card com descrição, requisitos, empresa, local, regime e acessibilidade |
| RF16 | Estado vazio quando não houver vagas | ✅ | `Dashboard.tsx` |

### Candidaturas

| ID | Requisito | Status | Onde está |
|---|---|---|---|
| RF17 | Candidatar-se a vagas | ✅ | `POST /api/jobs/:id/apply` |
| RF18 | Notificar a empresa da nova candidatura | ✅ | Criada junto com a candidatura (transação) em `jobs.ts`; `Notificacoes.tsx`; o candidato também é avisado do resultado |
| RF19 | Histórico de candidaturas do candidato | ✅ | Aba "Minhas Candidaturas", `GET /api/applications/me` |
| RF20 | Empresa vê os candidatos das suas vagas | ✅ | `GET /api/jobs/:id/candidates` |
| RF21 | Impedir candidatura duplicada | ✅ | Checagem na API + `@@unique` no banco |

### Acessibilidade e informação

| ID | Requisito | Status | Onde está |
|---|---|---|---|
| RF22 | Conteúdos sobre direitos trabalhistas | ✅ | `Direitos.tsx` (área pública e aba "Meus Direitos"), `GET /api/public/contents`; textos na migration `20261122120000_conteudos_direitos` |
| RF23 | Transcrições dos conteúdos | ✅ | Resumo em linguagem simples (`transcript`) + texto completo; VLibras traduz para Libras |
| RF24 | Compatibilidade com leitores de tela | 🟡 | Labels e `aria-*` nos formulários; VLibras |
| RF25 | Elementos com descrição acessível e tamanho adequado no mobile | 🟡 | `aria-label` nos botões de ícone |

### Área pública

| Item do RFC | Status | Onde está |
|---|---|---|
| Visitante vê vagas abertas e conteúdos sem login (seção 5.3) | ✅ | `AreaPublica.tsx`, `GET /api/public/jobs` (sem dados privados — RN09) |

## Requisitos Não Funcionais (RNF)

| ID | Requisito | Status |
|---|---|---|
| RNF01 / RNF02 | Páginas e listas carregam em menos de 5 s | ✅ Medido no painel "Tempo de resposta (p95)" (ver [[Observabilidade]]) |
| RNF03 | Vídeos em Libras estáveis | ✅ Vídeo hospedado externamente (link) |
| RNF04 | Senhas criptografadas | ✅ bcrypt (salt 10) |
| RNF05 | Cada usuário vê apenas os próprios dados | ✅ Filtro por usuário do token em todas as rotas |
| RNF06 | Disponibilidade mínima de 90% | ✅ PM2 religa a API; Synthetic Monitoring acompanha e alerta (ver [[Observabilidade]]) |
| RNF07 | Mensagens claras de erro e de conexão | ✅ |
| RNF08 | Criar conta e se candidatar em menos de 5 minutos | ✅ Após o cadastro o usuário já entra logado |
| RNF09 | Tudo em português | ✅ |
| RNF10 | Compatível com mobile e desktop | 🟡 |
| RNF11 | Contraste e tamanho mínimo dos elementos | 🟡 |
| RNF12 | Novas funcionalidades sem reconstruir o sistema | ✅ Rotas separadas por domínio |
| RNF13 | Banco suporta crescimento | ✅ PostgreSQL gerenciado (Neon) |

## Regras de Negócio (RN)

| ID | Regra | Status | Onde está |
|---|---|---|---|
| RN01 | Só usuários autenticados criam, veem ou editam seus dados | ✅ | `authMiddleware.ts` |
| RN02 | Só empresas publicam vagas | ✅ | `POST /api/jobs` |
| RN03 | Vaga exige título, descrição e requisitos | ✅ | `POST /api/jobs` |
| RN04 | Uma candidatura por vaga | ✅ | `POST /api/jobs/:id/apply` |
| RN05 | Limite de tamanho dos vídeos | ✅ | Vídeo é um link externo (ADR-008) |
| RN06 | Data e hora da candidatura registradas | ✅ | `createdAt` em `applications` |
| RN07 | Empresa vê só candidatos das próprias vagas | ✅ | `GET /api/jobs/:id/candidates` |
| RN08 | Vaga com candidaturas é desativada, não excluída | ✅ | `PATCH /api/jobs/:id/close` |
| RN09 | Visitante não vê dados privados | ✅ | `authMiddleware.ts` |
| RN10 | Só a empresa dona da vaga muda o status da candidatura | ✅ | `PUT /api/applications/:id/status` |

## Fora do escopo

Entrevista por vídeo dentro da plataforma, substituir intérpretes humanos, tradução automática em tempo real, integração com LinkedIn/Catho, funções de rede social, versão desktop instalada, funções financeiras, validação de certificados, chamadas de voz e seleção automática de candidatos por IA.
