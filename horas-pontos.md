# Horas e Pontos

O Sprickis acompanha o esforço do time em horas, pontos, ou os dois, a partir das tarefas concluídas. A tela dedicada mostra a visão ao vivo de um período; relatórios guardam um retrato congelado para consulta posterior.

---

<a id="como-funciona"></a>
## Como funciona

Cada tarefa concluída contribui com um crédito de horas e/ou pontos, com base na sua **estimativa** (campo configurável como horas ou pontos — ver [tarefas.md](tarefas.md)). Além da estimativa, uma tarefa pode ter **horas extras** e **pontos extras** no drawer de detalhe — campos visíveis a todos os papéis, mas editáveis apenas por **Lead, Admin ou Owner**.

---

<a id="tela-de-horas"></a>
## Tela de Horas

Na navegação do projeto, clique em **Horas**. A tela é visível a todos os papéis, inclusive Viewer.

- Atalhos de período: últimos 7, 15 ou 30 dias, ou um período personalizado
- Filtro por membro
- Modo de exibição: **Misto** (horas e pontos separados), **Só horas** ou **Só pontos** — nos dois últimos modos, é preciso informar uma taxa de conversão (quantas horas equivalem a 1 ponto) só para aquela visualização; a taxa de exibição não altera nenhum dado salvo
- Totais por membro e por sprint
- Pendências de atribuição: tarefas concluídas sem responsável, com link direto para cada uma

Um painel de **configuração** (fuso horário do projeto, modo e taxa padrão da tela, e os parâmetros da geração automática de relatórios) é editável só por Lead, Admin ou Owner; os demais papéis veem os mesmos campos desabilitados.

---

<a id="relatorios-de-horas"></a>
## Relatórios de horas

Além da visão ao vivo, é possível gerar um relatório congelado de um período:

- **Geração manual**: botão "Gerar relatório" na tela de Horas, disponível a partir de Lead. Escolha o período, o modo de exibição e, se aplicável, a taxa.
- **Geração automática por recuperação**: se o projeto tiver a geração automática ativada (configuração acima), o Sprickis recupera os relatórios de períodos já encerrados na próxima vez que um Lead, Admin ou Owner abrir a tela — não há agendador rodando em segundo plano. Se houver muitos períodos atrasados de uma vez, pode ser necessário abrir a tela mais de uma vez para recuperar todos.
- Todo relatório gerado fica no **histórico** (período, modo, autor ou "Automático", data e um identificador curto), visível e baixável em PDF por qualquer papel do projeto.
- Um relatório é um **retrato congelado**: os números não mudam depois, mesmo que a pessoa seja renomeada ou uma conversão global (ver abaixo) altere os dados atuais das tarefas.

Ver também [relatorios.md](relatorios.md) para como os relatórios funcionam de forma geral (PDF, histórico, o que cada papel pode fazer).

---

<a id="conversao-global"></a>
## Conversão global de horas e pontos

Disponível para **Admin e Owner**, na própria tela de Horas, seção "Conversão global".

Converte, de uma só vez, todo o crédito do projeto de pontos para horas ou de horas para pontos, numa taxa escolhida por quem converte:

1. Escolha a direção e a taxa
2. Veja a **prévia**: totais antes e depois, quantas tarefas seriam afetadas, a perda de arredondamento e as maiores variações individuais
3. Confirme marcando "Entendo o impacto" e aplique

A conversão muda o estado **atual** das tarefas a partir daquele momento — relatórios já gerados antes da conversão não são alterados. O **histórico de conversões** é visível a todos os papéis, com a direção, a taxa, quantas tarefas foram afetadas, quem converteu e uma nota opcional.

Uma conversão pode ser **revertida** (por Admin ou Owner) enquanto nenhuma das tarefas afetadas tiver sido editada depois dela. Se qualquer tarefa tiver sido editada no meio tempo, a reversão inteira é bloqueada — não é feita parcialmente.

---

<a id="quem-ve-quem-edita"></a>
## Quem vê e quem pode alterar

| Ação | Owner | Admin | Lead | Developer | Viewer |
|---|:---:|:---:|:---:|:---:|:---:|
| Ver a tela de Horas e seus totais | ✅ | ✅ | ✅ | ✅ | ✅ |
| Definir horas/pontos extras numa tarefa | ✅ | ✅ | ✅ | ❌ | ❌ |
| Editar a configuração do projeto (fuso, modo/taxa padrão, automático) | ✅ | ✅ | ✅ | ❌ | ❌ |
| Gerar relatório de horas (manual ou acionar a recuperação automática) | ✅ | ✅ | ✅ | ❌ | ❌ |
| Ler o histórico de relatórios e baixar o PDF | ✅ | ✅ | ✅ | ✅ | ✅ |
| Converter globalmente horas↔pontos e revertê-la | ✅ | ✅ | ❌ | ❌ | ❌ |
| Ler o histórico de conversões | ✅ | ✅ | ✅ | ✅ | ✅ |

As horas e pontos de cada pessoa no período são visíveis a **todos os papéis do projeto**, incluindo Viewer — essa é uma decisão deliberada de transparência do time, diferente da regra de visibilidade do Orçamento (ver [orcamento.md](orcamento.md)).
