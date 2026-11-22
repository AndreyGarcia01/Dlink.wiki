# D-Link

Plataforma web que aproxima **candidatos surdos** de **empresas** com vagas inclusivas.

- **Aplicação em produção:** https://deaflink.duckdns.org
- **Repositório:** https://github.com/AndreyGarcia01/Dlink
- **Autor:** Andrey Garcia dos Santos — Engenharia de Software, Católica de Santa Catarina (PAC VII / Portfólio)

## O problema

O Brasil tem cerca de 10,7 milhões de pessoas com deficiência auditiva, mas apenas **37%** delas estão no mercado de trabalho, contra 58% da população geral (Instituto Locomotiva / IBGE). As plataformas de emprego existentes não são pensadas para quem se comunica em Libras: não informam a acessibilidade das vagas, dependem de contato por telefone e não oferecem perfil adaptado.

## A solução

O D-Link reúne, num só lugar:

- **Banco de vagas inclusivas**, com busca e filtros.
- **Perfil profissional do candidato surdo**, com preferência de comunicação, grau de perda auditiva e vídeo de apresentação em Libras.
- **Candidatura com alerta de acessibilidade**: o candidato informa se precisa de intérprete de Libras.
- **Painel da empresa**: publicar e encerrar vagas, ver candidatos e aprovar ou rejeitar candidaturas.
- **VLibras** em todas as telas, para tradução automática do conteúdo para Libras.

## Stack

| Camada | Tecnologia |
|---|---|
| Frontend | React 18 + TypeScript + Vite + Axios |
| Backend | Node.js + Express 5 + TypeScript |
| Banco de dados | PostgreSQL (Neon) + Prisma ORM |
| Autenticação | JWT + bcrypt |
| Infraestrutura | AWS EC2 (Ubuntu) + Nginx + PM2 + HTTPS (Let's Encrypt) |
| CI/CD | GitHub Actions (CI, CodeQL e Deploy) + SonarCloud |
| Observabilidade | Prometheus (`prom-client`) + Grafana Cloud |
| Testes | Vitest + Testing Library + Supertest |

## Páginas da Wiki

- [[Requisitos]] — requisitos funcionais, não funcionais e regras de negócio, com status
- [[Casos de Uso e User Stories]]
- [[Arquitetura]] — diagramas C4 e infraestrutura
- [[Modelo de Dados]]
- [[Como Rodar Localmente]]
- [[Deploy]] — pipeline de CI/CD e instruções de deploy
- [[Observabilidade]] — métricas, dashboard e alertas (Prometheus + Grafana)
- [[Testes e Qualidade]]
- [[Decisões Técnicas|Decisoes-Tecnicas]] — registro das decisões (ADRs)
