# Foco nos Estudos — Front-end

Aplicação web do **Foco nos Estudos**, uma plataforma para organizar a rotina acadêmica, acompanhar tarefas e manter prazos sob controle. A interface foi construída com **React 19 e TypeScript** e consome a API REST desenvolvida em Java e Spring Boot.

O projeto reúne uma página pública de apresentação e uma área autenticada para o gerenciamento da rotina de estudos.

## Visão geral

O fluxo principal da plataforma é:

1. O usuário cria uma conta ou entra com e-mail e senha.
2. Cadastra as matérias que deseja acompanhar.
3. Cria tarefas vinculadas às matérias, definindo prazo, prioridade e status.
4. Acompanha atividades, próximos prazos e indicadores no dashboard e no calendário.

## Funcionalidades

### Página pública
- Apresentação do propósito e dos recursos da plataforma.
- Explicação de como utilizar o sistema.
- Seção de dúvidas frequentes e chamada para cadastro.
- Acesso às telas de login e cadastro.

### Autenticação e sessão
- Cadastro de usuários e login por e-mail e senha.
- Integração com autenticação baseada em JWT.
- Armazenamento local da sessão.
- Envio automático do token nas requisições protegidas.
- Verificação da validade do token e redirecionamento ao login quando a sessão expira.
- Proteção de rotas privadas e redirecionamento de usuários já autenticados.

### Dashboard
- Indicadores gerais das tarefas.
- Atividades com prazo para o dia.
- Próximos prazos.
- Resumo semanal da rotina.
- Acesso rápido às principais áreas do sistema.

### Matérias
- Cadastro, consulta, edição e exclusão de matérias.
- Pesquisa e visualização das matérias cadastradas.
- Exibição da quantidade de tarefas associadas e pendentes.

### Tarefas
- Criação, consulta, edição e exclusão de tarefas.
- Associação de cada tarefa a uma matéria.
- Definição de prazo, prioridade e status.
- Atualização do status de conclusão.
- Filtros por matéria, status, prioridade e prazo.

### Calendário
- Visualização mensal das tarefas.
- Navegação entre os meses.
- Identificação das atividades por data.
- Consulta dos detalhes de uma tarefa a partir do calendário.

### Experiência de uso
- Alternância entre tema claro e escuro.
- Interface adaptável a diferentes tamanhos de tela.
- Componentes reutilizáveis e estilos organizados com CSS Modules.

## Tecnologias

| Tecnologia | Utilização |
|---|---|
| React 19 | Construção da interface por componentes |
| TypeScript | Tipagem estática |
| Vite | Servidor de desenvolvimento e build |
| React Router DOM | Rotas públicas e privadas |
| Axios | Comunicação HTTP com a API |
| Lucide React | Ícones |
| CSS Modules | Estilos encapsulados por componente |
| Inter | Tipografia |

## Arquitetura e comunicação

A aplicação separa a interface, as páginas, os componentes reutilizáveis e os serviços responsáveis pela comunicação com a API.

~~~text
Usuário
  |
  v
React + TypeScript
  |
  +--> React Router --> Páginas
  |                       |
  |                       v
  |                  Componentes
  |
  v
Serviços de aplicação
  |
  v
Axios
  |
  +--> Interceptor de requisição: adiciona o JWT
  |
  v
API REST (Java + Spring Boot)
  |
  v
MySQL
~~~

O Axios utiliza <code>VITE_API_URL</code> como endereço-base da API. Quando existe uma sessão válida, o interceptor adiciona o token no cabeçalho <code>Authorization: Bearer</code>. Respostas <code>401</code> em rotas protegidas limpam a sessão local e direcionam o usuário para a tela de login.

### Estrutura de diretórios

~~~text
src/
├── components/
│   ├── auth/         # Layout e proteção de rotas de autenticação
│   ├── calendario/   # Componentes do calendário
│   ├── dashboard/    # Indicadores e resumos
│   ├── home/         # Seções da página pública
│   ├── layout/       # Estrutura da área autenticada
│   ├── materias/     # Componentes de matérias
│   ├── tarefas/      # Componentes de tarefas e filtros
│   └── ui/           # Componentes reutilizáveis
├── hooks/            # Hooks compartilhados
├── pages/            # Páginas e rotas da aplicação
├── services/         # Cliente HTTP, autenticação e acesso à API
├── styles/           # Estilos globais e variáveis
├── tema/             # Contexto e controle de tema
├── types/            # Tipos e contratos TypeScript
├── utils/            # Funções utilitárias
├── App.tsx
└── main.tsx
~~~

## Como executar localmente

### Pré-requisitos
- Node.js 22 ou compatível com a versão utilizada pelo Vite.
- npm.
- Git.
- API do Foco nos Estudos em execução.

### 1. Clone o repositório

~~~bash
git clone https://github.com/devEduLucas/Foco_Estudos_FrontEnd.git
cd Foco_Estudos_FrontEnd
~~~

### 2. Instale as dependências

~~~bash
npm ci
~~~

### 3. Configure a URL da API

Crie um arquivo <code>.env</code> na raiz do projeto:

~~~env
VITE_API_URL=http://localhost:8080/api
~~~

O repositório também contém <code>.env.example</code> como referência. Ajuste a URL caso a API esteja hospedada em outro endereço.

> Não coloque senhas, tokens privados ou chaves secretas em variáveis <code>VITE_</code>. Essas variáveis são incorporadas ao código enviado ao navegador.

### 4. Inicie o front-end

~~~bash
npm run dev
~~~

Por padrão, o Vite disponibiliza a aplicação em:

~~~text
http://localhost:5173
~~~

Para utilizar login, dashboard e demais recursos autenticados, mantenha o back-end e o banco de dados configurados e em execução.

## Scripts disponíveis

| Comando | Descrição |
|---|---|
| <code>npm run dev</code> | Inicia o servidor de desenvolvimento |
| <code>npm run lint</code> | Executa o ESLint |
| <code>npm run build</code> | Verifica os tipos TypeScript e gera a build de produção |
| <code>npm run preview</code> | Executa uma prévia local da build |

## Rotas

| Rota | Conteúdo | Acesso |
|---|---|---|
| <code>/</code> | Página pública de apresentação; para usuários autenticados, abre a visão geral | Público / autenticado |
| <code>/entrar</code> | Login | Público |
| <code>/cadastro</code> | Cadastro | Público |
| <code>/materias</code> | Gerenciamento de matérias | Autenticado |
| <code>/tarefas</code> | Gerenciamento de tarefas | Autenticado |
| <code>/calendario</code> | Calendário de atividades | Autenticado |

## Integração com o back-end

Este repositório é a camada de apresentação do sistema e depende da API REST para autenticação, persistência e aplicação das regras de negócio.

**Repositório do back-end:**  
https://github.com/devEduLucas/Foco_Estudos_BackEnd

Consulte o README do back-end para configurar o MySQL, definir as variáveis de ambiente e iniciar a API.

## Qualidade e automação

O repositório possui workflow do GitHub Actions que executa automaticamente, em pushes e pull requests direcionados à <code>main</code>:

- Instalação reproduzível das dependências com <code>npm ci</code>.
- Análise estática com ESLint.
- Verificação TypeScript e build de produção.

---

Desenvolvido por **Eduardo Lucas**.

[GitHub](https://github.com/devEduLucas)
