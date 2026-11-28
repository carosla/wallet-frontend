<div align="center">

# 💜 Grow Finance — Frontend

**Aplicativo móvel de gestão financeira pessoal, com foco na prevenção à inadimplência e no controle de gastos impulsivos.**

![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Styled Components](https://img.shields.io/badge/styled--components-DB7093?style=for-the-badge&logo=styled-components&logoColor=white)

</div>

---

## 📑 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Telas do aplicativo](#-telas-do-aplicativo)
- [Tecnologias](#-tecnologias)
- [Arquitetura e modelagem](#-arquitetura-e-modelagem)
- [Estrutura do projeto](#-estrutura-do-projeto)
- [Como executar](#-como-executar)
- [Repositório do backend](#-repositório-do-backend)
- [Metodologia de desenvolvimento](#-metodologia-de-desenvolvimento)
- [Validação com usuários](#-validação-com-usuários)
- [Próximos passos](#-próximos-passos)
- [Autores](#-autores)

---

## 📖 Sobre o projeto

O **Grow Finance** é um aplicativo de gestão financeira pessoal desenvolvido como Trabalho de Conclusão de Curso (TCC) em Engenharia de Software no **Uni-FACEF**.

A proposta nasceu de um cenário preocupante: altos índices de inadimplência no Brasil e a popularização dos jogos de apostas online, que oferecem a ilusão de ganhos fáceis e contribuem para o endividamento de muitas famílias. O app busca ajudar o usuário a **organizar receitas e despesas, entender seus padrões de consumo e tomar decisões financeiras mais conscientes**.

Este repositório contém o **frontend** (aplicativo mobile). O projeto foi construído com abordagem **Mobile First**, com uma única base de código compatível com **Android** e **iOS**.

> 📄 Artigo completo: *"Desenvolvimento de um aplicativo para promover a gestão financeira pessoal"* — publicado na **RECA — Revista Eletrônica de Computação Aplicada** (Uni-FACEF).

---

## ✨ Funcionalidades

### 🔐 Autenticação e conta
- Cadastro de usuário (login, e-mail e senha)
- Login seguro com e-mail e senha (autenticação via JWT)
- Botão de recuperação de senha
- Logout

### 💰 Gestão financeira
- Registro de **recebimentos** e **pagamentos** (valor, descrição, data e categoria)
- Exclusão de transações
- Cálculo automático do **saldo disponível**
- **Categorias personalizadas**: criar, visualizar, editar e excluir

### 📊 Monitoramento e análise
- Tela **Home** com saldo atual, gasto do dia e últimas transações
- Tela **Minhas Transações** com histórico completo e filtro por período (mês)
- **Gráficos interativos** com a distribuição de gastos e de ganhos por categoria
- **Relatório financeiro** detalhado por data, tipo, valor e categoria, com exportação

### 👤 Personalização
- Tela de perfil com nome, e-mail, login, descrição e foto de perfil
- Edição de perfil com seleção de avatar

---

## 📱 Telas do aplicativo

> 💡 Salve as imagens do app na pasta `docs/screenshots/` com os nomes indicados abaixo (ou ajuste os caminhos).

### Autenticação

| Cadastro | Login |
|:---:|:---:|
| <img src="docs/screenshots/cadastro.png" width="250" alt="Tela de cadastro"> | <img src="docs/screenshots/login.png" width="250" alt="Tela de login"> |

### Painel e transações

| Home | Minhas Transações |
|:---:|:---:|
| <img src="docs/screenshots/home.png" width="250" alt="Tela Home"> | <img src="docs/screenshots/transacoes.png" width="250" alt="Tela Minhas Transações"> |

### Gráficos e relatórios

| Visualização Gráfica | Relatório Financeiro |
|:---:|:---:|
| <img src="docs/screenshots/graficos.png" width="250" alt="Tela de gráficos"> | <img src="docs/screenshots/relatorio.png" width="400" alt="Relatório financeiro"> |

### Categorias

| Cadastrar Categoria | Minhas Categorias |
|:---:|:---:|
| <img src="docs/screenshots/categoria-cadastrar.png" width="250" alt="Cadastrar categoria"> | <img src="docs/screenshots/categorias.png" width="250" alt="Minhas categorias"> |

### Recebimentos e pagamentos

| Recebimentos | Pagamentos |
|:---:|:---:|
| <img src="docs/screenshots/recebimentos.png" width="250" alt="Tela de recebimentos"> | <img src="docs/screenshots/pagamentos.png" width="250" alt="Tela de pagamentos"> |

### Perfil e configurações

| Configurações | Perfil | Edição de Perfil |
|:---:|:---:|:---:|
| <img src="docs/screenshots/configuracoes.png" width="220" alt="Configurações"> | <img src="docs/screenshots/perfil.png" width="220" alt="Perfil"> | <img src="docs/screenshots/perfil-edicao.png" width="220" alt="Edição de perfil"> |

---

## 🛠 Tecnologias

### Frontend (este repositório)

| Tecnologia | Uso |
|---|---|
| [React Native](https://reactnative.dev/) | Desenvolvimento mobile multiplataforma |
| [Expo](https://expo.dev/) | Ambiente de desenvolvimento, build e execução |
| [TypeScript](https://www.typescriptlang.org/) | Tipagem estática |
| [styled-components](https://styled-components.com/) | Estilização e tema global |
| [React Navigation](https://reactnavigation.org/) (`@react-navigation/native`) | Navegação entre telas |
| [React Native Gesture Handler](https://docs.swmansion.com/react-native-gesture-handler/) | Gestos (`GestureHandlerRootView`) |
| Google Fonts (Poppins, DM Sans, DM Serif Display) | Tipografia customizada |
| [Figma](https://www.figma.com/) | Prototipação das telas |

### Backend (repositório separado)

Node.js · Express.js · PostgreSQL (Neon) · JWT · bcrypt

---

## 🧩 Arquitetura e modelagem

### Tema e identidade visual

O `ThemeProvider` do styled-components encapsula toda a aplicação e disponibiliza cores e fontes de forma centralizada (arquivo `theme.ts`), garantindo consistência visual. A paleta é organizada em variações de **roxo**, **rosa**, **cinza** e **verde**, com destaque para a cor roxa como identidade da marca.

### Navegação

A navegação é controlada pelo `@react-navigation/native`. O componente `<Routes />` gerencia as rotas internas, **iniciando pela tela de login**. Após autenticado, o usuário navega por um **menu inferior** (transações, gráficos e configurações).

### Casos de uso

Foram modelados **13 casos de uso**, entre principais e complementares (`<<include>>`):

| ID | Caso de uso | Descrição |
|---|---|---|
| UC001 | Criar conta | Permite o cadastro de um novo usuário |
| UC003 | Autenticar no aplicativo | Realiza o login no sistema |
| UC004 | Cadastrar categoria | Adiciona novas categorias de controle financeiro |
| UC006 | Cadastrar pagamento | Registra despesas do usuário |
| UC008 | Cadastrar recebimento | Registra entradas financeiras |
| UC010 | Visualizar gráfico | Exibe dados em formato gráfico |
| UC012 | Alterar perfil | Permite modificar dados pessoais do usuário |

<p align="center">
  <img src="docs/diagramas/casos-de-uso.png" width="650" alt="Diagrama de casos de uso">
</p>

### Modelo de dados

<p align="center">
  <img src="docs/diagramas/diagrama-de-classes.png" width="750" alt="Diagrama de classes UML">
</p>

```mermaid
erDiagram
    USUARIOS ||--|| PERFIL : possui
    USUARIOS ||--o{ CATEGORIA : cria
    USUARIOS ||--o{ TRANSACOES : realiza
    CATEGORIA ||--o{ TRANSACOES : classifica
    TIPO_TRANSACAO ||--o{ TRANSACOES : define

    USUARIOS {
        number usuario_ID PK
        string email
        string login
        string senha
        date dt_Criacao
        boolean admin
    }
    PERFIL {
        number perfil_ID PK
        number usuario_ID FK
        image foto_perfil
        string descricao
    }
    CATEGORIA {
        number categoria_ID PK
        string categoria
        number usuario_id FK
    }
    TIPO_TRANSACAO {
        number tipo_transacao_ID PK
        string transacao
    }
    TRANSACOES {
        number transacao_ID PK
        number categoria_ID FK
        number usuario_ID FK
        number tipo_transacao_ID FK
        string descricao
        date data
        number valor
    }
```

---

## 📂 Estrutura do projeto

> ⚠️ Estrutura ilustrativa — ajuste conforme as pastas reais do seu repositório.

```
wallet-frontend/
├── assets/              # Imagens, ícones e fontes
├── docs/
│   ├── screenshots/     # Capturas de tela do app
│   └── diagramas/       # Diagramas UML (casos de uso e classes)
├── src/
│   ├── components/      # Componentes reutilizáveis
│   ├── screens/         # Telas (Login, Home, Transações, etc.)
│   ├── routes/          # Configuração de rotas (<Routes />)
│   ├── services/        # Comunicação com a API
│   └── styles/
│       └── theme.ts     # Tema global (cores e fontes)
├── App.tsx              # Ponto de entrada da aplicação
├── app.json
├── package.json
└── tsconfig.json
```

---

## 🚀 Como executar

### Pré-requisitos

- [Node.js](https://nodejs.org/) (versão LTS recomendada)
- npm ou yarn
- [Expo Go](https://expo.dev/go) instalado no celular **ou** um emulador Android/iOS
- Backend do Grow Finance em execução (veja [Repositório do backend](#-repositório-do-backend))

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/<seu-usuario>/wallet-frontend.git

# 2. Acesse a pasta do projeto
cd wallet-frontend

# 3. Instale as dependências
npm install

# 4. Configure a URL da API (veja a seção abaixo)

# 5. Inicie o projeto
npx expo start
```

Após iniciar, escaneie o **QR Code** com o app **Expo Go** (Android/iOS) ou pressione:

- `a` para abrir no emulador **Android**
- `i` para abrir no simulador **iOS**

### Configuração da API

O app precisa saber o endereço do backend. Configure a URL base da API no arquivo de serviço de requisições (ex.: `src/services/api.ts`) ou em um arquivo `.env`, conforme a sua implementação:

```env
API_URL=http://<ip-da-sua-maquina>:<porta>
```

> 💡 Ao testar em um dispositivo físico, use o **IP da sua máquina na rede local** em vez de `localhost`.

### Rotas consumidas do backend

| Rota | Finalidade |
|---|---|
| `POST /register` | Cadastro de usuário |
| `POST /login` | Autenticação |
| `/categorias` | Gerenciamento de categorias |
| `/transacao` | Gerenciamento de transações |
| `/perfil` | Informações do perfil |

---

## 🔗 Repositório do backend

O backend (API REST) está em um repositório separado:

👉 **[wallet-backend](https://github.com/<seu-usuario>/<repositorio-do-backend>)**

Principais características:

- Arquitetura **REST** com **Express.js**
- Autenticação com **JWT** e rotas protegidas
- Senhas armazenadas com **hash** (bcrypt) — nunca em texto simples
- Banco de dados **PostgreSQL** hospedado na plataforma **Neon**
- Credenciais protegidas em arquivo `.env` (fora do controle de versão)

---

## 🔄 Metodologia de desenvolvimento

O projeto seguiu **metodologias ágeis**, combinando **Scrum** (sprints semanais) e **Kanban** (acompanhamento visual de tarefas), com abordagem **Mobile First**.

| Etapa | Descrição |
|---|---|
| **Levantamento de requisitos** | Identificação das necessidades dos usuários por meio de pesquisas e entrevistas |
| **Rabiscoframes e prototipagem** | Protótipos no Figma para validação da interface e da experiência do usuário |
| **Desenvolvimento incremental** | Implementação das funcionalidades em ciclos curtos |
| **Testes e validação** | Testes automatizados e manuais para garantir qualidade e segurança |

---

## ✅ Validação com usuários

A aplicação foi avaliada por **15 usuários** que, após uma demonstração do app, responderam a um questionário com **Escala Likert** (1 = Discordo totalmente; 5 = Concordo totalmente).

| Critério avaliado | Média |
|---|:---:|
| O aplicativo é fácil de usar e navegar | **4,7** |
| O design visual é agradável | **4,5** |
| As funcionalidades atendem às necessidades de controle financeiro | **4,3** |
| Gráficos e relatórios facilitam o entendimento das finanças | **4,4** |
| Eu utilizaria o Grow Finance com frequência | **4,6** |

<p align="center">
  <img src="docs/screenshots/questionario.png" width="650" alt="Resultados do questionário de validação">
</p>

Os resultados indicam **ampla aceitação** do aplicativo e fornecem subsídios para melhorias futuras.

---

## 🔮 Próximos passos

- [ ] Integração com plataformas financeiras externas
- [ ] Uso de inteligência artificial para recomendações financeiras personalizadas
- [ ] Alertas de gastos e limites de consumo
- [ ] Ferramentas específicas para controle de gastos com apostas online

---

## 👩‍💻 Autores

| Nome | Função |
|---|---|
| **Ana Carolina Neias Ribeiro** | Graduanda em Engenharia de Software — Uni-FACEF |
| **Maria Marcela Sousa Alves** | Graduanda em Engenharia de Software — Uni-FACEF |
| **Carlos Eduardo de França Roland** | Orientador — Mestre em Desenvolvimento Regional, Uni-FACEF |

---

<div align="center">

Desenvolvido com 💜 no **Centro Universitário Municipal de Franca (Uni-FACEF)**

</div>
