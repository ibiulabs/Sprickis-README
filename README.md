# Sprickis

> **Construa software sprint após sprint.**

Plataforma de gestão de projetos de software para times técnicos. Acesse em [sprickis.ibiulabs.com](https://sprickis.ibiulabs.com) — gratuito, sem cartão de crédito, sem planos pagos.

---

<a id="o-que-e"></a>
## O que é o Sprickis

O Sprickis é uma plataforma web de gestão de projetos construída especificamente para times de desenvolvimento de software. Ele reúne em um único lugar o que normalmente está espalhado por várias ferramentas: kanban para execução diária, roadmap para visão estratégica, milestones para marcos formais de entrega, checklists técnicos por tarefa e integração real com GitHub.

O produto funciona como um cockpit de desenvolvimento. Um ambiente único onde o time planeja, executa, acompanha e evolui projetos com clareza e rastreabilidade completa — da tarefa de hoje ao milestone do próximo trimestre.

A hierarquia é simples e rígida: **Workspace → Projeto → Sprint → Tarefa**. Um workspace agrupa projetos e membros. Cada projeto tem seu próprio kanban, roadmap, milestones e integrações. As tarefas vivem dentro de sprints e colunas configuráveis.

---

<a id="por-que-foi-criado"></a>
## Por que foi criado

O Sprickis é um projeto 100% sem fins lucrativos criado pelo fundador da [ibiulabs](https://github.com/ibiulabs) para resolver seus próprios problemas de gestão de projetos de software.

Ferramentas existentes eram genéricas demais (Notion, Trello), complexas demais (Jira) ou caras demais para times pequenos. O Sprickis foi construído para o problema real: um time técnico pequeno que precisa de estrutura séria sem overhead burocrático.

O uso é completamente livre. Sem planos pagos. Sem limitações por tier. Sem anúncios. Sem coleta de dados para venda. O código não é open source — não aceita contribuições externas — mas a plataforma existe para ser usada por qualquer desenvolvedor ou time que se beneficiar dela.

---

<a id="como-foi-construido"></a>
## Como foi construído

O Sprickis foi desenvolvido com uma abordagem de **Spec-Driven Development (SDD)**: toda a documentação técnica foi escrita antes do código. Schema do banco, fluxo de autenticação, hierarquia de permissões, comportamento de cada rota de API — tudo especificado em markdown antes de qualquer linha de TypeScript.

A IA foi usada como ferramenta de implementação supervisionada por engenharia real. As decisões de arquitetura, modelagem de dados e segurança foram humanas; a IA acelerou a escrita do código dentro dessas decisões.

O SQL é escrito diretamente no repositório via Drizzle ORM — migrations versionadas, sem magia de ORM que esconde o que está acontecendo no banco. As variáveis de ambiente de produção são protegidas como `sensitive` na Vercel. O código passou por auditoria de segurança antes do lançamento público, cobrindo autenticação, autorização, injeção de dados, headers HTTP e dependências.

---

<a id="funcionalidades"></a>
## Funcionalidades

| Funcionalidade | Descrição |
|---|---|
| **Kanban** | Board com colunas configuráveis, drag and drop, filtros, sprints e criação rápida de tarefas inline |
| **Detalhe de tarefa** | Drawer lateral com todos os campos editáveis, subtarefas, checklist técnico, comentários, histórico de atividade e vínculos GitHub |
| **Roadmap** | Linha do tempo com fases, dependências entre fases, progresso automático e vínculo com milestones |
| **Milestones** | Marcos formais de entrega com entregáveis, responsáveis, progresso automático e geração de sprints por IA |
| **Checklist técnico** | Checklist por categoria dentro de cada tarefa para garantir qualidade de entrega |
| **Sprints** | Criação, ativação e conclusão de sprints por projeto; alternância no kanban |
| **Integração GitHub** | Conectar repositório via OAuth, sincronizar PRs e issues, automação de status via webhook, status de CI/CD nos cards |
| **IA — Geração de backlog** | Gerar tarefas, milestones e fases de roadmap a partir de uma descrição em texto livre |
| **IA — Contexto do repositório** | Gerar backlog usando o contexto real do repositório GitHub conectado |
| **IA — Resumo de PR** | Resumo automático do pull request gerado por IA no detalhe da tarefa |
| **IA — Previsão de sprints** | Estimativa de velocidade do time e previsão de conclusão de sprints |
| **Membros e permissões** | 5 papéis (Owner, Admin, Lead, Developer, Viewer) com controle granular por ação |
| **Convites por e-mail** | Convidar membros por e-mail, inclusive quem ainda não tem conta, com link de aceite com expiração |
| **Histórico de atividade** | Log completo de todas as ações realizadas no projeto |
| **Múltiplos workspaces** | Pertencer a até 30 workspaces (criando até 5) e alternar entre eles pelo sidebar |
| **Busca rápida** | Paleta de comandos global (Ctrl+K / Cmd+K) para navegar entre workspaces, projetos, seções, tarefas, milestones, sprints e fases |
| **Dashboard** | Visão consolidada do projeto com progresso, tarefas críticas, sprint atual e milestones próximos |
| **Horas e pontos** | Crédito por tarefa concluída, horas/pontos extras, relatórios por período com modos de exibição e conversão, conversão global com prévia/histórico/reversão |
| **Orçamento** | Planejado vs. gasto por moeda, categorias e lançamentos, taxas de câmbio manuais, relatório dedicado — visível a todos os papéis exceto Developer |
| **Relatórios em PDF** | Relatórios imutáveis e idempotentes de horas e orçamento, montados no navegador, com histórico por projeto |
| **Importar/Exportar** | Exportar a estrutura completa do projeto como JSON e importar em outro projeto, com modos adicionar ou substituir |
| **Tarefas órfãs** | Detecção automática de tarefas sem sprint, sem responsável, paradas ou bloqueadas, com alerta no dashboard e badge no sidebar |
| **Reuniões** | Agenda por projeto, convite por e-mail com arquivo de calendário anexado, notas de pré/pós-reunião e relatório em PDF |
| **Notificações** | Sino no topo da interface, com avisos de reuniões em tempo real |
| **Variáveis de ambiente** | Cofre cifrado por projeto, com acesso temporário liberado por código enviado por e-mail, histórico e registro de acessos |

---

<a id="tecnologias"></a>
## Tecnologias utilizadas

| Tecnologia | Versão | Papel |
|---|---|---|
| **Next.js** | 15.3.2 | Base full-stack com App Router e Route Handlers |
| **React** | 19.1.0 | Interface declarativa |
| **TypeScript** | 5.8.3 | Tipagem estrita em todo o projeto |
| **Tailwind CSS** | 4.1.8 | Estilização |
| **Shadcn/UI** | — | Componentes base |
| **Drizzle ORM** | 0.45.2 | Schema, migrations e queries tipadas |
| **PostgreSQL / Neon** | — | Banco de dados serverless |
| **NextAuth.js** | 5.0.0-beta.28 | Autenticação (credentials + GitHub OAuth) |
| **Vercel** | — | Hospedagem e deploy contínuo |
| **Brevo** | — | E-mails transacionais (convites, recuperação de senha) |
| **dnd-kit** | 6.3.1 (core) / 10.0.0 (sortable) | Drag and drop do kanban |
| **Zustand** | 5.0.5 | Estado global do cliente |
| **Zod** | 3.25.36 | Validação de schemas em formulários e APIs |
| **TanStack Query** | 5.76.1 | Cache e sincronização de dados do servidor |
| **Google Gemini** | 0.24.1 (@google/generative-ai) | Modelo de IA para geração de backlog e resumos |
| **pdfmake** | 0.3.15 | Geração de relatórios em PDF direto no navegador |
| **decimal.js** | 10.6.0 | Aritmética decimal precisa em horas, pontos e valores monetários |
| **date-fns** | 4.1.0 | Manipulação de datas |
| **React Hook Form** | 7.56.3 | Gerenciamento de formulários |
| **bcryptjs** | 3.0.2 | Hash de senhas |

---

<a id="numeros"></a>
## Números do projeto

| Métrica | Valor |
|---|---|
| Linhas de TypeScript/TSX | **67.305** |
| Linhas de documentação Markdown | **8.980** |
| Arquivos TypeScript/TSX | **530** |

---

<a id="documentacao"></a>
## Documentação

| Arquivo | Conteúdo |
|---|---|
| [primeiros-passos.md](primeiros-passos.md) | Criar conta, workspace, projeto e primeira tarefa |
| [kanban.md](kanban.md) | Board kanban, sprints, filtros, drag and drop |
| [tarefas.md](tarefas.md) | Detalhe completo de tarefa, todos os campos e funcionalidades |
| [roadmap.md](roadmap.md) | Linha do tempo, fases, dependências, progresso |
| [milestones.md](milestones.md) | Marcos de entrega, entregáveis, geração de sprints por IA |
| [github.md](github.md) | Conectar repositório, sincronização, webhook, CI/CD |
| [ia.md](ia.md) | Geração de backlog, resumo de PR, previsão de sprints |
| [membros-permissoes.md](membros-permissoes.md) | Papéis, matriz de permissões, convites |
| [configuracoes.md](configuracoes.md) | Configurações de workspace, projeto e colunas do kanban |
| [importar-exportar.md](importar-exportar.md) | Exportar e importar a estrutura de um projeto via JSON |
| [horas-pontos.md](horas-pontos.md) | Horas e pontos por tarefa, relatórios e conversão global |
| [orcamento.md](orcamento.md) | Moedas, taxas, categorias, lançamentos e relatório de orçamento |
| [relatorios.md](relatorios.md) | Como os relatórios em PDF funcionam, histórico e permissões |
| [reunioes.md](reunioes.md) | Agenda de reuniões, convites por e-mail, sino de notificações |
| [variaveis-de-ambiente.md](variaveis-de-ambiente.md) | Cofre cifrado de variáveis de ambiente por projeto |
| [seguranca-privacidade.md](seguranca-privacidade.md) | Contas, controle de acesso por papel e proteção de dados |

---

<a id="acesso"></a>
## Acesso

A plataforma está disponível em **[sprickis.ibiulabs.com](https://sprickis.ibiulabs.com)**.

O uso é gratuito e sem restrições. Não é necessário cartão de crédito. Basta criar uma conta com e-mail e senha ou entrar com GitHub.

Na primeira visita, um aviso de cookies permite aceitar somente os funcionais (necessários para login e funcionamento) ou aceitar também os de métricas (Google Analytics, anônimos e agregados). Você pode revogar o consentimento de métricas a qualquer momento pela [Política de Privacidade](https://sprickis.ibiulabs.com/privacy).
