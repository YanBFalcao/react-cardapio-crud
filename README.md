# 🍽️ Cardápio Digital — Front-end em React e TypeScript

## 📋 Início

| Campo | Informação |
| :--- | :--- |
| **Autor da Documentação** | Yan Falcão |
| **Data de Conclusão** | 2024-02-09 |
| **Título** | React + TypeScript + Vite + Node.js (Cardápio) |

## 📝 Resumo

Aplicação Front-end desenvolvida em **React**, **TypeScript** e **Vite** para consumir uma API REST de cardápio (complementar ao back-end em Java/Spring), permitindo visualizar itens, cadastrar, atualizar e remover registros com feedback visual por *toasts* e recarregamento de estado.

## 🧱 Stack & Estrutura

* **Stack:** React, TypeScript, Vite, CSS (`foods.sql` incluído para referência de base)
* `src/components/card/` — exibição dos cards de itens (`card.tsx`, `card.css`)
* `src/components/create-modal/`, `update-modal/`, `delete-modal/` — fluxos de criação, edição e exclusão
* `src/hooks/` — hooks de consulta e mutação (`useFoodData.ts`, `useFoodDataMutate*.ts`)
* `src/interface/` — tipagens (`FoodData.tsx`, `FoodDataId.tsx`, `FoodDataUpdate.tsx`)

## 🔍 Principais pontos levantados

* Operações completas de CRUD no front-end (POST, UPDATE e DELETE) conectadas aos hooks de requisição.
* Feedback de status ao usuário com mensagens *toast* conforme o retorno HTTP (incluindo resgate de ID no cadastro).
* Separação clara entre componentes de interface, modais, hooks de dados e contratos TypeScript.

## 🛠️ Programas e outros utilizados

* **Vite + React + TypeScript** — build, tipagem e componentização
* **Node.js / npm** — gerenciamento de dependências e scripts (`package.json`)
* **Back-end complementar:** API REST em Java (referenciada no histórico do projeto como `JAVA-API-REST-Cardapio`) e MySQL/SQL (`foods.sql`)
* **Vídeos orientação/referência (Canal YouTube): @kipperdev**
  * Vídeo 1: https://www.youtube.com/watch?v=IUVureR5Gql
  * Vídeo 2: https://www.youtube.com/watch?v=WHruc3_2z68

## 🖼️ Imagens e Vídeos
![image](https://github.com/YanBFalcao/REACT-Cardapio/assets/56008873/784a739a-7541-4208-85cc-9a527656e851)
