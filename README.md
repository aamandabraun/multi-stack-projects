# 🎓 Multi-Stack Projects

<div align="center">

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

> Repositório que reúne projetos e exercícios desenvolvidos durante a graduação em Análise e Desenvolvimento de Sistemas (ADS), organizados por stack/tecnologia.

---
<br>

## 📌 Sobre o repositório

Este repositório consolida trabalhos práticos de diferentes disciplinas do curso, cobrindo desde lógica de programação e estruturas de dados em baixo nível até desenvolvimento web full-stack e aplicações mobile. Cada pasta é um projeto independente, com seu próprio README detalhando tecnologias, conceitos praticados e estrutura interna.

<br>

## 🧠 Habilidades praticadas

- **Lógica e estruturas de dados** — ponteiros, alocação dinâmica, filas, listas, árvores BST e tabelas hash (C)
- **Orientação a objetos** — herança, polimorfismo, composição e princípios SOLID (Java)
- **Desenvolvimento web full-stack** — interfaces React, APIs REST, autenticação JWT, validação de dados, queries parametrizadas e transações (React, Node.js, Express, TypeScript, SQLite/Turso)
- **Segurança de aplicações** — prevenção de SQL Injection, allowlists, type guards e tratamento discreto de erros
- **Sistemas distribuídos e mensageria** — processamento assíncrono, eventos, exchanges TOPIC, routing keys e Dead Letter Queue (Spring Boot, RabbitMQ)
- **Desenvolvimento mobile** — construção de interfaces e navegação com Flutter (Dart)
- **Versionamento colaborativo** — Git e GitHub

---
<br>

## 📂 Projetos

| Pasta | Descrição | Tecnologias |
|---|---|---|
| [`c-logic-projects`](./c-logic-projects) | Algoritmos e estruturas dinâmicas em C — alocação de memória, ponteiros, structs, busca e ordenação. Inclui projeto em destaque: sistema de atendimentos técnicos com fila, lista, BST e tabela hash. | `C` `algorithms` `data-structures` |
| [`java-poo`](./java-poo) | Aplicação prática dos pilares da POO e boas práticas (SOLID) em Java — sistemas de biblioteca e vendas, além de exercícios de fixação em sala. | `Java` `POO` `SOLID` |
| [`react-fundamentals`](./react-fundamentals) | Desenvolvimento web full-stack — interfaces em React + Tailwind CSS integradas a APIs REST seguras com Node.js e Express, autenticação JWT e banco SQLite/Turso (libSQL) em nuvem. | `React` `TypeScript` `Node.js` `Express` `SQLite` `Turso` |
| [`spring-distributed-systems`](./spring-distributed-systems) | Sistema de pedidos com processamento assíncrono: API REST publica eventos em uma exchange TOPIC do RabbitMQ, consumidos por serviços de estoque, pagamento e notificação, com tratamento de mensagens inválidas via DLQ. | `Java` `Spring Boot` `RabbitMQ` `Docker` |
| [`flutter-mobile-projects`](./flutter-mobile-projects) | Aplicações mobile em Flutter, incluindo um app de cardápio digital e exercícios de fixação. | `Flutter` `Dart` `Mobile` |

---
<br>

## ⭐ Projeto em destaque

**Sistema de Atendimentos Técnicos** (`c-logic-projects/atendimento-inteligente`) — projeto completo em C que combina cinco estruturas de dados clássicas (fila dinâmica, lista encadeada, árvore BST, tabela hash e ordenação) em um único sistema funcional, com persistência em CSV.

[Ver detalhes →](./c-logic-projects#-projeto-em-destaque-sistema-de-atendimentos-técnicos)

---
<br>

## 🧭 Como navegar

Cada subpasta funciona como um projeto independente, com seu próprio README explicando:
- Tecnologias e ferramentas utilizadas
- Conceitos/conteúdos praticados
- Estrutura interna de pastas e arquivos
