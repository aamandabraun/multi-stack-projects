# ⚛️ React Fundamentals: Desenvolvimento Web Full-Stack

> Repositório dedicado à prática de desenvolvimento web, unindo interfaces em React + Tailwind CSS a APIs REST seguras com Node.js, Express e SQLite/libSQL, desenvolvidas durante a graduação de ADS.

---

## 🚀 Tecnologias e Ferramentas

- **Front-end:** React 19, Vite, TypeScript, Tailwind CSS v4
- **Back-end:** Node.js, TypeScript, Express
- **Banco de dados:** SQLite (`better-sqlite3`) e Turso / libSQL (`@libsql/client`) em nuvem
- **Autenticação:** JWT (`jsonwebtoken`) e hash de senhas com `bcryptjs`
- **Ambiente:** VS Code + REST Client
- **Paradigma:** componentes React no front, API REST orientada a rotas no back

## 📘 Conteúdos Praticados

- **Fundamentos de React:** componentes, props, `useState`, `useEffect`, `useRef` e renderização condicional.
- **Integração front ↔ back:** camada `api.ts` com `fetch`, token no `Authorization` e proxy do Vite em desenvolvimento.
- **UX e acessibilidade:** busca com debounce, proteção contra respostas fora de ordem, modal de confirmação com foco e tecla Esc, `aria-live` e `role="alert"`.
- **API REST:** implementação completa de rotas GET, POST, PUT, PATCH e DELETE.
- **Autenticação multiusuário:** cadastro, login com JWT e rotas protegidas por middleware.
- **Segurança:** queries parametrizadas contra SQL Injection, allowlists e type guards para validação de entrada.
- **Consistência de dados:** transações para atualizações parciais atômicas.
- **Tratamento de erros:** diferenciação entre erros de validação (400), conflito (409) e erros internos (500), sem vazar detalhes do banco.
- **Banco em nuvem:** migração do SQLite local para Turso/libSQL, com fallback para arquivo local e configuração via `.env`.
- **Deploy simplificado:** o próprio servidor Express entrega o build do React (SPA fallback) na mesma origem da API.

## 📁 Estrutura do Repositório

| Pasta | Descrição |
|---|---|
| [`Gerenciador_Tarefas`](./Gerenciador_Tarefas) | Aplicação full-stack de tarefas multiusuário — front em React + Tailwind e API REST com login JWT, banco Turso/libSQL e build servido pelo Express. Veja o [COMO_RODAR.md](./Gerenciador_Tarefas/COMO_RODAR.md). |
| [`Estrutura_Biblioteca`](./Estrutura_Biblioteca) | API RESTful para gerenciamento de livros de uma biblioteca comunitária (Express + SQLite). |
| [`Contador_Cliques`](./Contador_Cliques) | Primeiro contato com React: componente com `useState` controlando uma "lâmpada" liga/desliga. |

---

## 🎯 Objetivo

Aplicar os fundamentos de desenvolvimento web, partindo de componentes React simples até uma aplicação full-stack completa, com autenticação, APIs REST seguras, banco de dados em nuvem, validação de dados e tratamento adequado de erros.
