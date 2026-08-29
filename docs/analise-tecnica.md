# Análise Técnica — Confeita ERP

> Documento de apresentação. O código fonte é privado.

## Visão geral

A Confeita ERP é uma aplicação **SaaS** construída a partir da experiência operacional
real da Doce Iolanda. A arquitetura prioriza:

- **Multi-tenancy** — isolamento seguro de dados por cliente.
- **Escalabilidade horizontal** — serviços containerizados com Docker.
- **Segurança e compliance** — foco em LGPD e RBAC.

## Stack

- **Backend:** Java + Spring Boot, Spring Security (JWT), Spring Data JPA, PostgreSQL.
- **Frontend:** React + TypeScript + Vite.
- **Infra:** Docker, Oracle Cloud (OCI), Nginx, Cloudflare.

## Modelo de dados

- `tenant` — cliente do SaaS (isolamento).
- `usuario` / `papel` — autenticação e autorização (RBAC).
- `produto`, `receita`, `ingrediente` — catálogo e produção.
- `pedido`, `orcamento`, `cliente` — operação comercial.
- `pagamento`, `caixa` — PDV e financeiro.

## Decisões

- PostgreSQL pela robustez relacional e suporte a constraints de integridade.
- JWT stateless para facilitar escala horizontal.
- Docker para portabilidade entre OCI e outros ambientes.
