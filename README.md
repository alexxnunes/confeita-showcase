# Confeita ERP — SaaS para Confeitarias 🧁

**Plataforma SaaS de gestão completa para confeitarias**

> 💡 Este repositório é uma **apresentação** do projeto. O código fonte é privado.
> Repositório privado de desenvolvimento: [`Confeita`](https://github.com/alexxnunes/Confeita)

---

## 🏗️ O que é a Confeita ERP

A Confeita ERP é a evolução do sistema operacional desenvolvido para a **Doce Iolanda** (doceiolanda.online) transformado em um produto **SaaS** — um software de gestão multi-tenant voltado para confeitarias e pequenas indústrias de doces.

O objetivo é oferecer, com baixo atrito, o mesmo nível de controle operacional que uma operação real já possui:

- **Planos** — Basic, Intermediário e Avançado (com PDV)
- **PDV (Ponto de Venda)** — vendas presenciais, caixa e fechamento
- **Pedidos e Orçamentos** — criação, acompanhamento e status
- **Produtos e Receitas** — controle de ingredientes, custos e produção
- **Estoque** — ingredientes e produtos acabados
- **Clientes** — cadastro e histórico
- **Financeiro** — relatórios e métricas por plano
- **LGPD, Segurança e Escalabilidade** — preocupação central do produto

---

## 📦 Tecnologias

### Backend
| Tecnologia | Observação |
|------------|------------|
| Java | Linguagem principal |
| Spring Boot | Framework web / API REST |
| Spring Security + JWT | Autenticação e autorização |
| Spring Data JPA + Hibernate | ORM com PostgreSQL |
| PostgreSQL | Banco de dados relacional |

### Infraestrutura
| Camada | Tecnologia |
|--------|------------|
| Containerização | Docker |
| Hospedagem | Oracle Cloud (OCI) |
| Proxy / SSL | Nginx + Cloudflare |
| Multi-tenant | Isolamento por cliente (SaaS) |

### Frontend
| Tecnologia | Observação |
|------------|------------|
| React | Interface web dos clientes |
| TypeScript | Tipagem estática |
| Vite | Build e dev server |

---

## 🔐 Segurança e LGPD

A Confeita foi desenhada com a conformidade da **LGPD** em mente:

- Controle de acesso por papéis (RBAC)
- Isolamento de dados entre clientes (multi-tenant)
- Gestão de consentimento e dados pessoais
- Auditoria de operações sensíveis

---

## 📄 Documentação

Veja a pasta [`docs/`](./docs):

- [`docs/analise-tecnica.md`](./docs/analise-tecnica.md) — análise técnica
- [`docs/estrutura-sistema.md`](./docs/estrutura-sistema.md) — estrutura do sistema
- [`docs/features.md`](./docs/features.md) — funcionalidades detalhadas

---

## 🚧 Status

Projeto em desenvolvimento contínuo como parte do ecossistema **INFLINT**.
