# Estrutura do Sistema — Confeita ERP

> Documento de apresentação. O código fonte é privado.

## Camadas

```
┌─────────────────────────────────────┐
│  Cliente Web (React + TypeScript)   │
└───────────────┬─────────────────────┘
                │  HTTPS / REST
┌───────────────▼─────────────────────┐
│  Nginx (proxy, SSL, Cloudflare)      │
└───────────────┬─────────────────────┘
                │
┌───────────────▼─────────────────────┐
│  API Spring Boot (Java)              │
│   • Auth (JWT / RBAC)                │
│   • Pedidos / Orçamentos             │
│   • Produtos / Receitas / Estoque    │
│   • PDV / Financeiro                 │
└───────────────┬─────────────────────┘
                │
┌───────────────▼─────────────────────┐
│  PostgreSQL (multi-tenant)           │
└──────────────────────────────────────┘
```

## Ambientes

- **Desenvolvimento:** Docker Compose local.
- **Produção:** Oracle Cloud (OCI) com Nginx + Cloudflare.

## Isolamento multi-tenant

Cada cliente (tenant) possui seus dados isolados, com controle de acesso
garantido na camada de aplicação (RBAC) e reforçado na persistência.
