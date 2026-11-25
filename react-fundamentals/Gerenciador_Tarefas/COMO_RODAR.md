# Como Rodar o Gerenciador de Tarefas

## Estrutura do Projeto

```
Gerenciador_Tarefas/
├── package.json     # Backend (Express + TypeScript + libSQL)
├── server.ts        # Entry point do backend
├── env.example      # Modelo do .env (copie para .env)
├── request.http     # Requisições de teste da API
└── web/             # Frontend (React + Vite + TypeScript + Tailwind)
    ├── package.json
    └── src/
```

---

## 1. Pré-requisitos

- **Node.js** ≥ 18 (recomendado 20+)
- **npm** ≥ 9

---

## 2. Configurar Variáveis de Ambiente

Copie `env.example` para `.env` na raiz do projeto (salve em UTF-8 **sem BOM**):

```env
TURSO_URL=libsql://seu-banco.turso.io
TURSO_TOKEN=seu-token-aqui
# Opcionais:
# JWT_SECRET=sua_chave_secreta_forte
# PORT=3000
```

> Sem `TURSO_URL` e `TURSO_TOKEN`, o servidor usa um arquivo local `tarefas.db`
> (criado automaticamente). O banner no terminal mostra qual modo está ativo.
> O `.env` e o `tarefas.db` **nunca** vão para o Git.

---

## 3. Instalar Dependências

```bash
# Backend (raiz do projeto)
npm install

# Frontend
npm --prefix web install
```

---

## 4. Rodar em Desenvolvimento (dois terminais)

**Terminal 1 – Backend:**
```bash
npm run dev
```
- API em `http://localhost:3000/api/...`

**Terminal 2 – Frontend:**
```bash
npm run dev:web
```
- Tela em `http://localhost:5173`
- O proxy do `web/vite.config.ts` repassa `/api` para `http://localhost:3000`

---

## 5. Build para Produção

```bash
npm run build
```

Isso executa:
1. `npm --prefix web install` – garante as dependências do frontend
2. `npm run build:web` – build do Vite → gera `web/dist/`
3. `tsc` – checa/compila o backend

---

## 6. Rodar em Produção

```bash
npm start
```

- O `server.ts` serve a API **e** a tela (`web/dist/`) na mesma origem
- Acesso único em `http://localhost:3000`

---

## 7. Scripts (package.json raiz)

| Script | Descrição |
|--------|-----------|
| `npm run dev` | Backend com hot-reload (`tsx watch`) |
| `npm start` | Produção (`tsx server.ts`) |
| `npm run build` | Build completo (frontend + backend) |
| `npm run build:web` | Apenas build do frontend |
| `npm run dev:web` | Apenas frontend em dev (Vite) |

---

## 8. Rotas úteis para conferir

| Rota | O que mostra |
|------|--------------|
| `GET /api/health` | Se a API e o banco estão respondendo |
| `GET /api/version` | Nome e versão da aplicação |
| `GET /api/db-check` | Tabelas do banco e quantidade de linhas de cada uma |

---

## 9. Problemas Comuns

| Problema | Solução |
|----------|---------|
| `tsx: not found` | `npm install` na raiz |
| Porta 3000 ocupada | Mude `PORT` no `.env` ou encerre o processo |
| Frontend não chama a API | Backend rodando? Confira o `server.proxy` em `web/vite.config.ts` |
| Aviso de BOM no `.env` | Salve o `.env` em UTF-8 sem BOM |
| Banco em modo local sem querer | Confira `TURSO_URL` e `TURSO_TOKEN` no `.env` |
