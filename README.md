# Cardápio SaaS — Backend

API REST para gerenciamento de cardápios digitais de restaurantes.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

## Sobre o projeto

Backend de uma plataforma SaaS para criação e gerenciamento de cardápios digitais, permitindo que restaurantes administrem produtos, categorias, informações comerciais e disponibilizem seus cardápios online.

## Funcionalidades

- Cadastro e autenticação de usuários.
- Gerenciamento de restaurantes.
- CRUD de produtos e categorias.
- Grupos de opções e adicionais de produtos.
- Upload de imagens com Supabase Storage.
- Configuração de áreas de entrega.
- Cardápios públicos personalizados.
- Geração de QR Code.

## Tecnologias

- Node.js
- TypeScript
- Express
- PostgreSQL
- Prisma ORM
- Supabase
- Zod
- JWT
- Vitest
- Supertest

## Segurança

- Autenticação baseada em JWT.
- Hash de senhas com bcrypt.
- Validação de dados com Zod.
- Configuração de CORS.
- Cabeçalhos de segurança com Helmet.
- Rate limiting.

## Arquitetura

O projeto utiliza uma arquitetura em camadas, organizando responsabilidades entre controllers, services, middlewares e persistência de dados.

```text
src/
├── config/
├── controllers/
├── lib/
├── middlewares/
├── routes/
├── schemas/
├── services/
├── tests/
├── app.ts
└── server.ts
```

## Executando o projeto

### Instalação

```bash
npm ci
```

### Variáveis de ambiente

Configure um arquivo `.env` com:

- DATABASE_URL
- DIRECT_URL
- JWT_SECRET
- SUPABASE_URL
- SUPABASE_SERVICE_ROLE_KEY
- PORT

### Banco de dados e execução

```bash
npx prisma generate
npx prisma migrate deploy
npm run dev
```

## Testes automatizados

O projeto possui testes de integração utilizando Vitest e Supertest, abrangendo autenticação, cadastro, categorias, produtos e validações.

Configure TEST_DATABASE_URL com um banco exclusivo para testes.

```bash
npm test
```

## Frontend

[Repositório do painel administrativo](https://github.com/VITAO23/frontend-Sistema-de-Cardapio-SaaS)

## Autor

Victor Hugo Nunes Oliveira

[LinkedIn](https://www.linkedin.com/in/victor-hugo-286134221/) |
[Portfólio](https://portif-lio-seven-brown.vercel.app/)
