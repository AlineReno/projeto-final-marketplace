# Projeto Final – Marketplace

## Descrição
Aplicação Full Stack de um Marketplace simples, onde vendedores podem cadastrar produtos e clientes podem realizar compras.

O projeto foi desenvolvido como etapa final do curso, aplicando conceitos de back-end, front-end, autenticação, banco de dados e versionamento de código.

---

## Tecnologias Utilizadas

### Back-end
- ASP.NET Core
- Entity Framework Core
- SQL Server
- JWT (JSON Web Token)
- Swagger

### Front-end
- Angular
- TypeScript
- HTML e CSS
- Bootstrap

---

## Funcionalidades
- Cadastro e login de usuários
- Diferenciação de perfis (Cliente e Vendedor)
- Cadastro de produtos (somente vendedores)
- Listagem de produtos
- Autenticação com JWT
- Integração Front-end e Back-end

---

## Banco de Dados
Banco relacional SQL Server, modelado com Entity Framework Core.

---

## Como Executar o Projeto

### Back-end
```bash
cd Backend/Marketplace.Api
dotnet run

Acesse o Swagger:
http://localhost:5040/swagger

Front-end
cd Frontend/marketplace-web
ng serve

Acesse:http://localhost:4200

Projeto desenvolvido por Aline Renó
