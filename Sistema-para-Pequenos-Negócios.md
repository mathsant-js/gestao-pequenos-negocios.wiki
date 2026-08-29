# 🛍️ Sistemas para Pequenos Negócios

> **Do problema real ao software funcionando.**

<p align="center">
  <strong>Projeto de Software • Documento de Apresentação</strong>
</p>

<br>
<br>

## 💡 1. Visão do Projeto

O projeto tem como objetivo desenvolver um **sistema simples e acessível** para apoiar pequenos negócios na gestão de suas vendas e produtos.

A primeira versão será construída como um **projeto colaborativo de aprendizagem**, permitindo que a equipe pratique não apenas programação, mas também:

- Engenharia de software
- Versionamento
- Revisão de código
- Testes
- Infraestrutura

### 🎯 Problema

Pequenos negócios podem ter dificuldade para organizar **produtos, vendas, estoque e usuários** em um único sistema.

A proposta é criar uma solução:

- Centralizada
- Simples de utilizar
- Preparada para evoluir conforme novas necessidades sejam identificadas

### 🚀 Objetivo

Construir um **MVP funcional** capaz de realizar operações básicas de cadastro e gerenciamento, contando com:

- Autenticação de usuários
- Separação de acesso entre dono e funcionário

<br>
<br>

## 🎯 2. Escopo do MVP

O MVP inicial contará com as seguintes funcionalidades:

| Funcionalidade | Status |
|---|---|
| CRUD de produtos | 🟢 MVP |
| Login e autenticação | 🟢 MVP |
| Área destinada ao dono do negócio | 🟢 MVP |
| Área destinada ao funcionário | 🟢 MVP |
| Estrutura inicial para histórico de vendas | 🟡 Evolução |
| Estrutura inicial para controle de estoque | 🟡 Evolução |

> 💡 **Nota:** O MVP será mantido pequeno de propósito. Funcionalidades adicionais poderão ser registradas no **backlog** e priorizadas depois da primeira versão funcional.

<br>
<br>

## 🧩 3. Visão Funcional

| Módulo | Responsabilidade | Prioridade |
|---|---|---|
| 🔐 **Autenticação** | Login e controle de acesso | MVP |
| 📦 **Produtos** | Cadastrar, consultar, editar e excluir produtos | MVP |
| 👥 **Usuários** | Diferenciar dono e funcionário | MVP |
| 💰 **Vendas** | Registrar e consultar histórico de vendas | Evolução do MVP |
| 📊 **Estoque** | Acompanhar produtos e quantidades | Evolução do MVP |

<br>
<br>

## 🏗️ 4. Arquitetura Inicial

A solução será organizada em **camadas**, separando interface, API e persistência de dados.

<div align="center">

```text
┌───────────────────────────────┐
│       REACT - FRONTEND        │
│       Interface do sistema    │
└───────────────┬───────────────┘
│
▼
┌───────────────────────────────┐
│      FASTAPI - BACKEND        │
│             API               │
└───────────────┬───────────────┘
│
▼
┌───────────────────────────────┐
│       POSTGRESQL              │
│       Banco de dados          │
└───────────────────────────────┘
```

</div>

🐳 **Docker** será utilizado para padronizar o ambiente de desenvolvimento.

<br>
<br>

## 🛠️ 5. Stack Tecnológica

| Tecnologia | Utilização |
|---|---|
| 🐍 **Python** | Linguagem principal do backend |
| ⚡ **FastAPI** | Construção da API |
| ⚛️ **React** | Interface do sistema |
| 🐘 **PostgreSQL** | Banco de dados relacional |
| 🐳 **Docker** | Padronização e isolamento do ambiente |
| 🧪 **Pytest** | Testes automatizados |
| 🔧 **Git + GitHub** | Versionamento e colaboração |
| 📋 **GitHub Projects** | Gestão visual das tarefas |

<br>
<br>

## 🔀 6. Estratégia de Branches

Para um grupo iniciante, será utilizado um fluxo **simples e previsível**.

### Branch principal

```text
main
```

Código estável e integrado.

> ⚠️ Nenhum trabalho deve ser realizado diretamente na `main`.

### Branches de desenvolvimento

```text
feature/<nome-da-tarefa>
```

Utilizada para novas funcionalidades.

```text
fix/<nome-do-bug>
```

Utilizada para correções de problemas.

```text
docs/<nome>
```

Utilizada para alterações relacionadas à documentação, quando fizer sentido.

### 🔄 Fluxo de desenvolvimento

<div align="center">

```text
Issue
  ↓
Branch
  ↓
Desenvolvimento
  ↓
Pull Request
  ↓
Code Review
  ↓
Merge na main
```

</div>

Cada branch deverá estar relacionada a uma **Issue**.

Todo **Pull Request** deverá receber revisão de pelo menos um outro integrante antes de ser aceito.

<br>
<br>

## 📋 7. GitHub Projects + Kanban

O quadro inicial sugerido será:

<div align="center">

```text
BACKLOG → READY → IN PROGRESS → IN REVIEW → TESTING → DONE
```

</div>

### 🏷️ Labels

As seguintes labels serão utilizadas para organizar as tarefas:

| Label | Utilização |
|---|---|
| `feature` | Novas funcionalidades |
| `bug` | Correção de problemas |
| `documentation` | Documentação |
| `test` | Testes |
| `backend` | Desenvolvimento do backend |
| `frontend` | Desenvolvimento do frontend |
| `database` | Banco de dados |
| `devops` | Infraestrutura e DevOps |
| `refactor` | Refatoração |

<br>
<br>

## 🧪 8. Qualidade e Testes

Os testes serão incorporados ao desenvolvimento desde o início, utilizando **Pytest**.

A intenção é validar regras importantes do sistema e reduzir regressões conforme novas funcionalidades forem adicionadas.

### Boas práticas

- Criar testes junto das funcionalidades relevantes.
- Executar os testes antes de concluir uma tarefa.
- Utilizar revisão de código como etapa obrigatória antes do merge.
- Registrar bugs no GitHub como **Issues**.

<br>
<br>

## 👥 9. Organização da Equipe

A equipe será formada por **cinco integrantes**.

Como todos estão em fase de aprendizagem, as responsabilidades não devem ficar permanentemente presas a uma única pessoa.

Sempre que possível, a equipe poderá alternar áreas entre Sprints para ampliar o aprendizado.

### Comunicação e organização

| Atividade | Ferramenta / Estratégia |
|---|---|
| 🗣️ Reunião principal | Sábado, aproximadamente 1 hora |
| 💬 Comunicação rápida | WhatsApp |
| 📋 Tarefas | GitHub |
| 🧠 Decisões técnicas | GitHub |
| 🚧 Impedimentos | Comunicar o quanto antes |

> ⚠️ Impedimentos devem ser comunicados cedo para evitar que alguém fique bloqueado por vários dias.

<br>
<br>

## 🔄 10. Ciclo de Desenvolvimento

O desenvolvimento seguirá o seguinte fluxo:

```text
1.  Identificar problema ou necessidade
        ↓
2.  Criar/atualizar requisito
        ↓
3.  Transformar em Issue
        ↓
4.  Priorizar no Kanban
        ↓
5.  Criar branch
        ↓
6.  Implementar
        ↓
7.  Testar
        ↓
8.  Abrir Pull Request
        ↓
9.  Receber Code Review
        ↓
10. Corrigir o que for necessário
        ↓
11. Fazer merge na main
        ↓
12. Mover a tarefa para Done
```

<br>
<br>

## 🗺️ 11. Roadmap Inicial

| Sprint / Fase | Objetivo | Resultado esperado |
|---|---|---|
| **Sprint 0** | Organização | GitHub, documentação inicial, Kanban e workflow |
| **Sprint 1** | Base técnica | Backend, frontend, banco e Docker funcionando |
| **Sprint 2** | Autenticação | Login e controle de acesso |
| **Sprint 3** | Produtos | CRUD completo de produtos |
| **Sprint 4+** | Vendas / Estoque | Evolução das funções de negócio |
| **Entrega** | Estabilização | Testes, documentação, deploy e apresentação |

<br>
<br>

## 📚 12. Documentação

A documentação será organizada da seguinte forma:

```text
📁 projeto
│
├── 📄 README.md
│
└── 📁 docs
    ├── 📄 requisitos.md
    ├── 📄 arquitetura.md
    ├── 📄 banco-de-dados.md
    │
    └── 📁 reunioes
        └── decisões e registros
```

### 📄 Arquivos

| Arquivo | Descrição |
|---|---|
| `README.md` | Apresentação, tecnologias e instruções para executar o projeto |
| `docs/requisitos.md` | Requisitos e regras do sistema |
| `docs/arquitetura.md` | Visão da arquitetura |
| `docs/banco-de-dados.md` | Entidades e relacionamentos |
| `docs/reunioes/` | Registro das decisões importantes de cada reunião |

> 📌 A documentação deve evoluir junto com o sistema. Não é necessário tentar escrever tudo antes de começar a desenvolver.

<br>
<br>

## 🌱 13. O que este projeto pretende ensinar

O projeto também possui um objetivo educacional. Durante seu desenvolvimento, a equipe pretende aprender e praticar:

- 💻 Desenvolvimento de uma aplicação do início ao fim
- 🤝 Trabalho colaborativo com Git e GitHub
- 🔀 Pull Requests e Code Review
- 📋 Organização de tarefas com Kanban
- 🔌 Construção e consumo de APIs
- 🗄️ Persistência de dados com PostgreSQL
- 🧪 Testes automatizados
- 🐳 Containers e padronização de ambiente com Docker
- 📝 Boas práticas de organização e documentação
- 👥 Comunicação e divisão de responsabilidades em equipe

<br>
<br>

## 🚀 14. Próximos Passos

As próximas atividades planejadas são:

- [ ] Confirmar o nome definitivo do projeto
- [x] Criar o repositório no GitHub
- [x] Criar o GitHub Project com Kanban
- [ ] Adicionar labels
- [ ] Criar README inicial
- [ ] Registrar as primeiras Issues
- [ ] Definir o fluxo de branches e Pull Requests
- [ ] Criar a primeira Sprint
- [ ] Começar a implementação da base técnica

<br>
<br>

<div align="center">

# 🛍️ Sistemas para Pequenos Negócios

**Projeto em construção — versão inicial**

> *Do problema real ao software funcionando.*

</div>