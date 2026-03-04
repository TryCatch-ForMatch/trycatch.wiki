# Documento de Requisitos

**Visão Geral**

Este documento descreve os requisitos funcionais e não funcionais do sistema **TryCatch 4Match**.

O objetivo deste documento é formalizar as funcionalidades do sistema, orientar o desenvolvimento, apoiar testes e facilitar a manutenção da plataforma.

O TryCatch 4Match é uma plataforma que permite a organização de projetos colaborativos de software, possibilitando a formação de equipes com base em stacks tecnológicas e habilidades dos participantes.

---

**Escopo do Produto**

O sistema permite:

- criação de projetos de software
- formação de equipes com base em stacks e habilidades
- registro de participação em projetos
- avaliação entre participantes
- exposição pública de portfólio

O objetivo da plataforma é facilitar a colaboração entre desenvolvedores e incentivar a participação em projetos reais.

---

**Usuários do Sistema**

**Visitante**
Usuário não autenticado que pode visualizar:

- projetos públicos
- portfólios públicos

**Usuário Registrado**
Usuário autenticado que pode:

- criar projetos
- participar de projetos
- registrar habilidades
- manter seu portfólio

**Administrador**
Responsável pela manutenção da plataforma.

Pode:

- cadastrar stacks
- cadastrar skills
- gerenciar convites
- gerenciar usuários

---

**Requisitos Funcionais**

### RF001 – Cadastro de usuário
O sistema deve permitir o cadastro de novos usuários utilizando um código de convite válido.

Prioridade: Essencial

---

### RF002 – Autenticação de usuário
O sistema deve permitir que usuários autenticados acessem as funcionalidades da plataforma.

Prioridade: Essencial

---

### RF003 – Criação de projetos
Usuários autenticados devem poder criar projetos contendo:

- nome
- descrição
- stacks utilizadas
- habilidades desejadas

Prioridade: Essencial

---

### RF004 – Participação em projetos
Usuários devem poder participar de projetos assumindo responsabilidades em stacks específicas.

Prioridade: Essencial

---

### RF005 – Registro de habilidades
Usuários devem poder registrar suas habilidades técnicas.

Prioridade: Importante

---

### RF006 – Feedback entre participantes
Usuários participantes de um mesmo projeto devem poder avaliar outros participantes.

Prioridade: Importante

---

### RF007 – Portfólio público
Usuários devem possuir uma página pública com histórico de participação em projetos.

Prioridade: Importante

---

## Requisitos Não Funcionais

### Segurança

Usuários devem ser autenticados para acessar funcionalidades restritas.

---

### Desempenho

O sistema deve responder requisições em tempo adequado mesmo com múltiplos usuários acessando simultaneamente.

---

### Usabilidade

A interface deve ser simples e acessível para desenvolvedores iniciantes.

---

### Disponibilidade

O sistema deve manter alta disponibilidade para acesso dos usuários.

---

# Arquitetura do Sistema

## Visão Geral

O TryCatch 4Match é uma aplicação web desenvolvida utilizando arquitetura moderna baseada em separação entre frontend, backend e banco de dados.

A aplicação permite interação entre usuários para criação e participação em projetos colaborativos.

---

## Stack Tecnológica

### Frontend
- Next.js
- TypeScript
- TailwindCSS

### Backend
- Next.js API Routes

### Banco de Dados
- PostgreSQL

### ORM
- Prisma

---

## Estrutura da Aplicação

A arquitetura do sistema é composta por três camadas principais:

### Interface (Frontend)

Responsável pela interação com o usuário, renderização das páginas e envio de requisições para a API.

---

### Camada de Aplicação (Backend)

Responsável por:

- regras de negócio
- validação de dados
- autenticação
- comunicação com o banco de dados

---

### Persistência de Dados

Responsável por armazenar e recuperar informações do sistema.

Utiliza banco de dados PostgreSQL gerenciado através do Prisma ORM.

---

# Modelo de Dados

## Visão Geral

O banco de dados do TryCatch foi projetado para suportar a gestão de usuários, projetos e colaboração entre participantes.

As entidades principais representam usuários, projetos, habilidades e relações entre esses elementos.

---

## Entidades Principais

### Usuário

Representa um participante da plataforma.

Informações armazenadas:

- nome
- email
- bio
- github
- linkedin
- avatar
- role

---

### Projeto

Representa um projeto de software criado na plataforma.

Informações:

- nome
- descrição
- criador
- status
- participantes

---

### Stack

Representa tecnologias utilizadas nos projetos.

Exemplos:

- React
- Node.js
- Python
- PostgreSQL

---

### Skill

Representa habilidades técnicas de um usuário.

Exemplos:

- Frontend
- Backend
- UI/UX
- DevOps

---

### Participação em Projeto

Relaciona usuários e projetos.

Define:

- qual usuário participa do projeto
- qual stack ele assumiu
- sua contribuição no projeto

---

### Feedback

Permite avaliação entre participantes de um mesmo projeto.

Contém:

- avaliador
- avaliado
- nota
- comentário

---

# Casos de Uso

## Criar Projeto

Ator: Usuário autenticado

Pré-condição:
O usuário deve estar autenticado no sistema.

Fluxo principal:

1. Usuário acessa a página de criação de projeto
2. Preenche nome e descrição do projeto
3. Seleciona as stacks necessárias
4. Confirma a criação

Resultado:

O projeto é criado e passa a ficar disponível para participação de outros usuários.

---

## Participar de Projeto

Ator: Usuário autenticado

Fluxo:

1. Usuário acessa um projeto disponível
2. Visualiza as stacks necessárias
3. Solicita participação
4. O sistema registra sua participação no projeto

Resultado:

Usuário passa a integrar a equipe do projeto.

---

## Registrar Feedback

Ator: Usuário participante do projeto

Fluxo:

1. Usuário acessa a área de feedback
2. Seleciona outro participante do projeto
3. Insere avaliação
4. Confirma envio

Resultado:

O feedback é registrado no sistema.

---

## Visualizar Portfólio

Ator: Visitante ou usuário autenticado

Fluxo:

1. Usuário acessa o perfil público de outro participante
2. O sistema apresenta:

- projetos
- habilidades
- contribuições

Resultado:

O visitante consegue visualizar o histórico do participante.