# 🎓 Multi-Stack Projects

<div align="center">

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

> Projetos e exercícios da graduação em Análise e Desenvolvimento de Sistemas (ADS), organizados por stack: de estruturas de dados em C até aplicações full-stack, mensageria e apps mobile. Inclui também o **BarbiApp**, projeto final feito em equipe e mantido numa organização própria.

---

## 📑 Sumário

- [⭐ Projeto final: BarbiApp](#-projeto-final-barbiapp)
- [📌 Sobre o repositório](#-sobre-o-repositório)
- [🧠 Habilidades praticadas](#-habilidades-praticadas)
- [📂 Projetos por stack](#-projetos-por-stack)
- [🏆 Destaques deste repositório](#-destaques-deste-repositório)
- [▶️ Como rodar](#️-como-rodar)
- [🧭 Como navegar](#-como-navegar)

---
<br>

## ⭐ Projeto final: BarbiApp

> *A academia inteira no celular do aluno, a gestão na mão de quem cuida dela.*

Plataforma de gestão de academias que conecta academia, equipe e aluno. O aluno acompanha treino, aulas, evolução física e mensalidades pelo app; a academia gerencia alunos, matrículas, planos, cobranças e aulas pelo app ou pelo computador, com a própria identidade visual. Projeto final em equipe, unindo as matérias de **Desenvolvimento Mobile** e **Microsserviços**.

<div align="center">

🌐 **[Apresentação interativa](https://aamandabraun.github.io/interactive-gym-landing/)** · 🏢 **[Organização no GitHub](https://github.com/BarbiApp)**

<br>

<img src="https://raw.githubusercontent.com/BarbiApp/.github/main/profile/img/web-dashboard.jpg" width="640" alt="Painel web do BarbiApp com alunos, convites, matrículas, cobranças e aulas do dia">

<br><br>

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)

</div>

| Parte | Stack | O que faz |
|---|---|---|
| 📱 App | Flutter | Um único app para Android e iOS, para aluno e equipe, com 52 telas, funcionamento offline (SQLite) e tema por academia |
| 💻 Painel web | Next.js | Gestão no computador para administradores |
| 🔌 API | NestJS + PostgreSQL + Prisma | Única fonte de dados, com 99 endpoints |
| 💬 Serviços | Evolution API (Docker), Firebase | Convites por WhatsApp e notificações push, opcionais e isolados da API |

**Em números:** 52 telas · 21 componentes no design system · 99 endpoints · 1.793 testes automáticos rodando no GitHub Actions a cada PR.

**Equipe:** Amanda (UI/UX e design system) · [Gabriel](https://github.com/gabrielblankk) (integrações e full stack) · [Juan](https://github.com/vectr444) (arquitetura e backend)

O código do app, do painel e da API fica em repositórios privados da organização. Os detalhes completos estão no [perfil do BarbiApp](https://github.com/BarbiApp).

---
<br>

## 📌 Sobre o repositório

Este repositório consolida os trabalhos práticos das disciplinas do curso. Cada pasta de primeiro nível é uma stack, e dentro dela cada projeto é independente, com o próprio README quando necessário (tecnologias, conceitos praticados, estrutura e como rodar).

<br>

## 🧠 Habilidades praticadas

- **Lógica e estruturas de dados** — ponteiros, alocação dinâmica, TADs, filas, pilhas, listas, árvores BST, tabelas hash e benchmark de algoritmos de ordenação (C)
- **Orientação a objetos** — herança, polimorfismo, composição e SRP/SOLID (Java)
- **Desenvolvimento web full-stack** — React + Tailwind integrado a APIs REST em Node.js/Express com TypeScript, autenticação JWT e banco SQLite/Turso em nuvem
- **Segurança de aplicações** — queries parametrizadas contra SQL Injection, allowlists, type guards e erros sem vazar detalhes internos
- **Sistemas distribuídos e mensageria** — eventos em exchange TOPIC, routing keys, retry seletivo e Dead Letter Queue (Spring Boot, RabbitMQ, Docker)
- **Desenvolvimento mobile** — navegação, gerenciamento de estado, ciclo de vida, performance de listas, consumo de API REST e persistência offline (Flutter)
- **Arquitetura e microsserviços** — API como fonte única de dados, serviços opcionais em contêiner e integrações por webhook (BarbiApp)
- **Qualidade e colaboração** — testes automatizados, CI no GitHub Actions, Git e GitHub em equipe

---
<br>

## 📂 Projetos por stack

### 🔵 [`c-logic-projects`](./c-logic-projects) — C: lógica e estruturas de dados

| Projeto | Descrição |
|---|---|
| [`atendimento-inteligente`](./c-logic-projects/atendimento-inteligente) | ⭐ Sistema de atendimentos técnicos com fila dinâmica, lista encadeada, BST, tabela hash, ordenação e persistência em CSV |
| [`corrida-algoritmos`](./c-logic-projects/corrida-algoritmos) | Benchmark de Bubble, Selection e Insertion Sort em cenários aleatório, ordenado e inverso, com tabelas, gráficos ASCII e ranking |
| `fev` · `mar` | Fundamentos: sintaxe, tipos, estruturas de controle, vetores, strings e funções |
| `abril` | Alocação dinâmica, structs, TADs, pilha (LIFO), fila dinâmica e lista duplamente encadeada |
| `maio` · `jun` | Árvores binárias de busca e comparação de algoritmos de busca |

### ☕ [`java-poo`](./java-poo) — Java: Programação Orientada a Objetos

| Projeto | Descrição |
|---|---|
| `Atividade01` | Sistema de biblioteca |
| `Atividade02` | Gestão de personagens com herança |
| `Atividade03` | Sistema de fluxo de vendas |
| `Atividade04` | Boletim refatorado aplicando SRP |
| `Aula*` | Exercícios de fixação em sala (instanciação, herança, polimorfismo, coleções); `Aula19nov` traz o primeiro projeto Spring Boot |

### ⚛️ [`react-fundamentals`](./react-fundamentals) — Web full-stack com React e Node.js

| Projeto | Descrição |
|---|---|
| [`Gerenciador_Tarefas`](./react-fundamentals/Gerenciador_Tarefas) | ⭐ App de tarefas multiusuário: React + Vite + Tailwind no front, API Express com login JWT, banco Turso/libSQL e build servido pelo próprio Express |
| [`Estrutura_Biblioteca`](./react-fundamentals/Estrutura_Biblioteca) | API RESTful para os livros de uma biblioteca comunitária (Express + SQLite) |
| [`Contador_Cliques`](./react-fundamentals/Contador_Cliques) | Primeiro contato com React: `useState` controlando uma lâmpada liga/desliga |

### 🍃 [`spring-distributed-systems`](./spring-distributed-systems) — Sistemas distribuídos e mensageria

| Projeto | Descrição |
|---|---|
| Sistema de pedidos | ⭐ API REST que responde `202 Accepted` e publica eventos (`pedido.criado`, `pedido.pago`, `pedido.cancelado`) numa exchange TOPIC do RabbitMQ, consumidos por estoque, pagamento e notificação, com retry e DLQ |

### 📱 [`flutter-mobile-projects`](./flutter-mobile-projects) — Mobile com Flutter

| Projeto | Descrição |
|---|---|
| [`portal_cidadao`](./flutter-mobile-projects/portal_cidadao/portal_cidadao) | ⭐ Transparência pública com a API de Dados Abertos da Câmara: parlamentares com filtros e paginação, gastos, proposições, favoritos offline em SQLite e modo claro/escuro |
| [`monitoramento_maquinas`](./flutter-mobile-projects/monitoramento_maquinas/monitoramento_maquinas) | Supervisório de máquinas: grid de sensores, fluxo assíncrono, ciclo de vida e design system centralizado |
| [`cardapio_digital`](./flutter-mobile-projects/cardapio_digital) | Cardápio de restaurante com tela de detalhes, quantidade e total atualizado |
| [`orquestrador_dados`](./flutter-mobile-projects/orquestrador_dados) | Pesquisa com filtros avançados, passando dados entre telas |
| [`performance`](./flutter-mobile-projects/performance) | Exercícios de performance com listas, dashboard de sensores e ciclo de vida |
| [`flutter_application_1`](./flutter-mobile-projects/flutter_application_1) | Primeiro projeto Flutter |

---
<br>

## 🏆 Destaques deste repositório

| Projeto | Por que vale a pena ver |
|---|---|
| **[Sistema de Atendimentos Técnicos](./c-logic-projects#-projeto-em-destaque-sistema-de-atendimentos-técnicos)** (C) | Cinco estruturas de dados clássicas num único sistema funcional, com persistência em CSV |
| **[Gerenciador de Tarefas](./react-fundamentals/Gerenciador_Tarefas)** (React + Node.js) | Full-stack completo: autenticação, API segura, banco em nuvem e deploy numa só origem |
| **[Sistema de Pedidos](./spring-distributed-systems)** (Spring Boot + RabbitMQ) | Arquitetura orientada a eventos com baixo acoplamento e tratamento de mensagens inválidas |
| **[Portal Cidadão](./flutter-mobile-projects/portal_cidadao/portal_cidadao)** (Flutter) | Consumo de API pública real, paginação e funcionamento offline |

---
<br>

## ▶️ Como rodar

Cada projeto tem as instruções completas no próprio README. Em resumo:

| Stack | Comando |
|---|---|
| C | `gcc main.c -o programa && ./programa` — projetos com vários módulos listam os arquivos no README (ex.: [atendimento-inteligente](./c-logic-projects#compilação-e-execução)) |
| Java | Abrir a pasta da atividade na IDE e executar a classe com `main` |
| React + Node.js | Ver o [`COMO_RODAR.md`](./react-fundamentals/Gerenciador_Tarefas/COMO_RODAR.md) do Gerenciador de Tarefas |
| Spring Boot | `docker compose up -d` (RabbitMQ) e depois `mvn spring-boot:run` — ver o [README](./spring-distributed-systems) |
| Flutter | `flutter pub get && flutter run` (na pasta do app) |

---
<br>

## 🧭 Como navegar

- Comece pelo **[BarbiApp](#-projeto-final-barbiapp)** para ver o projeto mais completo, feito em equipe.
- Depois, explore os **[destaques](#-destaques-deste-repositório)** de cada stack.
- Cada pasta de stack tem um README com tecnologias, conceitos praticados e estrutura interna.
