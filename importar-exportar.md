# Importar e Exportar Projeto

O Sprickis permite exportar a estrutura completa de um projeto como arquivo JSON e importar esse arquivo em outro projeto ou no mesmo, reconstruindo sprints, tarefas, roadmap e milestones de forma atômica.

---

<a id="exportar"></a>
## Exportar um projeto

A exportação está disponível nas **Configurações do projeto**, no final da página.

Clique em **Exportar projeto**. O navegador faz o download de um arquivo `.json` com toda a estrutura do projeto:

- Sprints (nome, objetivo, datas, status ativo)
- Tarefas (título, descrição, prioridade, estimativa, sprint, etiquetas, subtarefas e checklist)
- Fases de roadmap (nome, objetivo, datas, cor, dependências, tarefas vinculadas, milestone vinculado)
- Milestones (nome, objetivo, descrição, data, entregáveis, tarefas vinculadas)

A exportação não inclui: comentários, histórico de atividade, vínculos com GitHub, membros atribuídos a milestones nem configurações de colunas do kanban.

**Permissão**: qualquer membro do workspace (incluindo Viewer) pode exportar.

A exportação é registrada no histórico de atividade do projeto.

---

<a id="importar"></a>
## Importar um projeto

A importação está disponível na aba **Importar** na navegação do projeto.

### Passo a passo

1. Clique em **Importar** na barra de navegação do projeto
2. Arraste ou selecione o arquivo `.json` exportado pelo Sprickis
3. Aguarde a validação automática do arquivo
4. Escolha o modo de importação (ver abaixo)
5. Clique em **Importar**

**Permissão**: apenas membros com papel de **Lead**, **Admin** ou **Owner** podem importar.

---

<a id="modos-de-importacao"></a>
## Modos de importação

Quando o projeto já tem dados existentes, o sistema exibe um seletor de modo:

| Modo | O que faz |
|---|---|
| **Adicionar** | Insere os dados do JSON ao lado do que já existe no projeto. Sprints são criados com novos nomes; tarefas são adicionadas na primeira coluna do kanban. Etiquetas com o mesmo nome são reutilizadas. |
| **Substituir** | Remove toda a estrutura atual do projeto (sprints, tarefas, fases, milestones) antes de importar. As etiquetas do projeto são mantidas e reutilizadas pelo importador. A operação é irreversível. |

Se o projeto estiver vazio, o modo Substituir não faz diferença e não é exibido.

---

<a id="validacao"></a>
## Validação do arquivo

Ao selecionar o arquivo, o Sprickis valida a estrutura antes de exibir o botão de importação. Erros de validação são listados com o campo problemático e a mensagem correspondente. O arquivo deve seguir o schema gerado pela exportação nativa do Sprickis.

---

<a id="o-que-e-importado"></a>
## O que é importado

| Entidade | Campos importados |
|---|---|
| Sprint | Nome, objetivo, datas, status ativo |
| Tarefa | Título, descrição, prioridade, estimativa, sprint, etiquetas, subtarefas, checklist por categoria |
| Fase de roadmap | Nome, objetivo, datas, cor, status, milestone vinculado, tarefas vinculadas, dependências entre fases |
| Milestone | Nome, objetivo, descrição, data, entregáveis, tarefas vinculadas |

As tarefas são criadas na **primeira coluna** (menor `orderIndex`) do kanban do projeto de destino.

---

<a id="atividade"></a>
## Registro no histórico

A importação é registrada no histórico de atividade do projeto com o modo utilizado (adicionar ou substituir).
