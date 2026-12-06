# Relatórios

O Sprickis gera relatórios em PDF a partir de dados reais do projeto, com garantias de imutabilidade e de que o mesmo pedido nunca gera duplicata.

---

<a id="tipos"></a>
## Tipos de relatório disponíveis

| Tipo | O que mostra | Documentação |
|---|---|---|
| **Horas** | Horas e pontos por membro, tarefa, sprint, fase e milestone num período | [horas-pontos.md](horas-pontos.md) |
| **Orçamento** | Planejado e gasto por categoria, sprint, fase, milestone e tarefa, com as taxas de conversão usadas | [orcamento.md](orcamento.md) |

---

<a id="como-funciona"></a>
## Como funciona

- Um relatório é gerado a partir dos **parâmetros escolhidos** (período, e outros específicos de cada tipo) e do **estado atual dos dados** no momento da geração.
- Depois de criado, um relatório **nunca é editado** — se os dados mudarem depois (uma tarefa concluída mais tarde, uma conversão de moeda aplicada, etc.), isso não altera relatórios já existentes. Para ver um retrato atualizado, gere um relatório novo.
- Pedir **o mesmo relatório** mais de uma vez (mesmos parâmetros, resultando no mesmo cálculo) nunca cria uma duplicata — o Sprickis reconhece que é idêntico e devolve o que já existe.
- O PDF é montado no **navegador** de quem está vendo a página, a partir dos dados já carregados — não é um arquivo gerado e armazenado no servidor.

---

<a id="historico"></a>
## Histórico

Cada tela de relatório (Horas, Orçamento) mantém um histórico com período, autor (ou "Automático", quando aplicável), data de geração e um identificador curto de cada relatório — com um botão para baixar o PDF novamente a qualquer momento.

---

<a id="quem-pode"></a>
## Quem pode gerar, ler e apagar

- **Gerar** um relatório (qualquer tipo) exige papel **Lead** ou superior.
- **Ler** o histórico e **baixar** o PDF depende do tipo: relatórios de Horas são visíveis a todos os papéis; relatórios de Orçamento seguem a mesma exceção do Orçamento (Developer nunca vê; Viewer lê mas não gera nem baixa — ver [orcamento.md](orcamento.md)).
- **Apagar** um relatório do histórico exige **Admin** ou **Owner**. Não existe edição de um relatório já criado — apagar e gerar um novo é o único caminho para "corrigir" um relatório.
