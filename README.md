# Movan

Plataforma web de gestão para motoristas de transporte escolar, desenvolvida como Trabalho de Conclusão de Curso (TCC) no Técnico em Desenvolvimento de Sistemas da **ETEC Jardim Ângela** (2026).

**Aplicação:** [movan.org](https://www.movan.org) · **Documentação da API:** [devdocs.movan.org](https://devdocs.movan.org)

## Sobre o projeto

Motoristas de transporte escolar costumam dividir o controle do trabalho entre planilhas, cadernos e conversas de WhatsApp. O Movan reúne essas informações em um único sistema web para organizar cadastros, contratos, cobranças mensais e trajetos por turno.

### Principais funcionalidades

- **Conta do motorista:** cadastro com CPF ou CNPJ, login com senha ou Google OAuth, verificação de e-mail por código, recuperação de senha e exclusão agendada de conta (retenção de 30 dias).
- **Gestão de cadastros:** controle de alunos, responsáveis, escolas e turnos atendidos.
- **Contratos e assinatura digital:** montagem de contratos com cláusulas padrão e personalizadas, geração de PDF e envio de link temporário (válido por 15 dias) para assinatura digital do responsável.
- **Financeiro:** geração automática e acompanhamento de mensalidades, registro de entradas e saídas e painel com resumo mensal.
- **Rotas:** planejamento e otimização da ordem de paradas por turno com a Google Maps Route Optimization API e visualização em mapa interativo.

## Tecnologias utilizadas

- **Front-end (`client/`):** React 19, Vite, React Router, Axios, Chart.js, Leaflet, Zod e CSS Modules.
- **Back-end (`server/`):** Node.js, Express 5, TypeScript, PostgreSQL (`pg`), JWT em cookies, bcrypt, Google OAuth, Resend, Cloudflare R2 (SDK S3), `@react-pdf/renderer`, `pdf-lib`, `sharp` e Google Maps Platform.
- **Banco de dados (`database/`):** PostgreSQL (Neon), com script completo de criação em [`database/sql/01_schema.sql`](./database/sql/01_schema.sql).
- **Infraestrutura:** hospedagem na Vercel, com rotina agendada (cron diário em `/system/limpeza-usuarios`) para remoção definitiva de contas expiradas e limpeza dos arquivos no R2.

## Estrutura do repositório

```text
client/     # Interface web (React + Vite)
server/     # API REST (Node.js + Express + TypeScript)
database/   # Scripts SQL do banco PostgreSQL
docs/       # Documentação acadêmica do TCC
```

## Como executar localmente

### Pré-requisitos

- **Node.js** 22+ e **npm**
- **PostgreSQL** (local ou em nuvem)

### 1. Banco de dados

Crie um banco PostgreSQL vazio e execute o script de estrutura:

```bash
psql -U seu_usuario -d movan -f database/sql/01_schema.sql
```

### 2. Back-end

```bash
cd server
npm install
cp .env.example .env
```

Preencha as variáveis em `server/.env` (os comentários no próprio `.env.example` explicam cada campo; para subir o básico localmente você precisa ao menos de `PORT`, `CORS_ORIGEM`, `DATABASE_URL` e `SEGREDO_JWT`, além das chaves externas dos módulos que for testar: Resend, Google OAuth, Cloudflare R2 e GCP).

```bash
npm run dev
```

A API iniciará em `http://localhost:3000` (teste em `GET /health`).

### 3. Front-end

Em outro terminal, na raiz do projeto:

```bash
cd client
npm install
cp .env.example .env
```

Configure `VITE_API_URL=http://localhost:3000` (e as chaves públicas do Google OAuth / Maps, se for testar esses fluxos) em `client/.env` e inicie:

```bash
npm run dev
```

A aplicação ficará disponível em `http://localhost:5173`.

## Documentação da API

A referência completa de rotas, parâmetros, autenticação e respostas está publicada em **[devdocs.movan.org](https://devdocs.movan.org)**.

## Equipe

- **Gabriel Portes do Carmo:** planejamento da arquitetura do projeto e desenvolvimento do back-end
- **Wilson Roberto:** desenvolvimento do front-end
- **Vitor de Freitas:** integração cliente-servidor
- **Nicolly Andrade:** banco de dados e documentação
- **Carlos Eduardo:** design, criação do protótipo e slides de apresentação
- **Sabrina:** design, criação do protótipo e slides de apresentação

---

Projeto acadêmico desenvolvido em equipe por 6 alunos do Ensino Médio Integrado ao Técnico em Desenvolvimento de Sistemas — **ETEC Jardim Ângela (Centro Paula Souza)**, São Paulo/SP, 2026.
