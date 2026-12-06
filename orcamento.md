# Orçamento

O Sprickis permite acompanhar o orçamento planejado e gasto de um projeto, com suporte a múltiplas moedas e conversões manuais entre elas.

---

<a id="visibilidade"></a>
## Quem vê e quem não vê

A visibilidade do Orçamento é a única exceção da plataforma à regra normal de papéis:

- **Owner, Admin, Lead e Viewer** veem o Orçamento — valores, taxas, categorias, lançamentos, totais e relatórios.
- **Developer nunca vê** — nem a página, nem a seção na navegação ou na busca global, nem qualquer valor em qualquer outra tela (como o detalhe de uma tarefa vinculada a um lançamento de orçamento).

Essa regra é deliberada: orçamento é informação financeira, não informação de desenvolvimento, então o papel Developer — que normalmente tem mais acesso que Viewer — fica de fora especificamente aqui.

**Escrita** (configuração, categorias, lançamentos e taxas de câmbio) é restrita a **Admin e Owner**. Viewer e Lead veem a tela, mas todos os controles de edição aparecem desabilitados.

---

<a id="moedas-e-taxas"></a>
## Moedas e taxas de câmbio

O Sprickis suporta um conjunto de moedas latino-americanas e internacionais mais usadas (incluindo o peso cubano). Cada projeto define uma **moeda base**, usada para os totais consolidados.

Taxas de conversão entre moedas são **sempre digitadas manualmente** por um Admin ou Owner — o Sprickis nunca busca uma cotação automática em serviço externo. Uma taxa pode valer:

- **Para todo o histórico** de uma moeda (escopo "Total"), ou
- **Só para um período específico** (escopo "Parcial")

Uma taxa nova **nunca apaga ou edita** uma taxa anterior — o histórico de taxas é permanente e cada taxa aplicada fica registrada com quem a lançou e quando. Lançamentos antigos mantêm sempre o valor e a moeda originais; a conversão é aplicada por cima, na hora de calcular totais e relatórios.

---

<a id="categorias-e-lancamentos"></a>
## Categorias e lançamentos

**Categorias** agrupam lançamentos por tipo de gasto (ex.: "Infraestrutura", "Design"), cada uma com uma cor para identificação visual.

**Lançamentos** registram um valor **planejado** ou **gasto**, numa moeda, com data opcional, descrição opcional e, opcionalmente, categoria. Um lançamento também pode ser vinculado a uma tarefa, sprint, fase de roadmap ou milestone específico — no máximo um desses vínculos por lançamento.

A visão geral do Orçamento mostra, por moeda, o total planejado, o total gasto e o saldo — valores de moedas diferentes nunca são somados entre si. Se um total geral planejado for definido na configuração do projeto, o Sprickis avisa quando a soma dos lançamentos planejados o excede, sem bloquear nada.

---

<a id="relatorio-de-orcamento"></a>
## Relatório de orçamento

Assim como o relatório de horas, o relatório de orçamento é um **retrato congelado** de um período escolhido: planejado e gasto por categoria, sprint, fase, milestone e tarefa, mais as taxas de conversão usadas no cálculo. Fica disponível para download em PDF e permanece no histórico do projeto.

Gerar e baixar o relatório é permitido a **Owner, Admin e Lead** — Viewer lê o histórico de relatórios já gerados, mas não gera nem baixa um novo (a única diferença de acesso dentro da seção de Orçamento).

Ver [relatorios.md](relatorios.md) para como os relatórios funcionam de forma geral.

---

<a id="quem-ve-quem-edita"></a>
## Resumo de permissões

| Ação | Owner | Admin | Lead | Developer | Viewer |
|---|:---:|:---:|:---:|:---:|:---:|
| Ver orçamento, categorias, lançamentos e taxas | ✅ | ✅ | ✅ | ❌ | ✅ |
| Criar, editar e remover categorias e lançamentos | ✅ | ✅ | ❌ | ❌ | ❌ |
| Registrar uma nova taxa de câmbio | ✅ | ✅ | ❌ | ❌ | ❌ |
| Gerar e baixar o relatório de orçamento | ✅ | ✅ | ✅ | ❌ | ❌ |
| Ler o histórico de relatórios | ✅ | ✅ | ✅ | ❌ | ✅ |
