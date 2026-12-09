# Reuniões

O Sprickis mantém a agenda de reuniões de cada projeto, com convite por e-mail, arquivo de calendário anexado e um sino de notificações que avisa o time em tempo real.

---

<a id="tela-de-reunioes"></a>
## Tela de Reuniões

Na navegação do projeto, clique em **Reuniões**. A tela é visível a todos os papéis, inclusive Viewer, e tem três abas:

- **Próximas** — reuniões agendadas, com data/hora no fuso do projeto, duração, link (classificado como verificado quando é Google Meet, Zoom, Microsoft Teams, Jitsi ou Whereby) e participantes
- **Histórico** — reuniões já realizadas, perdidas ou canceladas
- **Relatórios** — relatórios em PDF de um período, no mesmo padrão dos relatórios de horas e orçamento (ver [relatorios.md](relatorios.md))

Expandir uma reunião mostra os participantes e as notas de pré e pós-reunião. Criar e editar uma reunião é permitido a partir de **Lead**; participantes são escolhidos apenas entre membros atuais do workspace.

Uma reunião pode ser marcada como realizada por **Lead** ou por um **Developer que seja participante dela**; os demais campos (título, data, link) só podem ser alterados por Lead ou superior.

---

<a id="convites-e-calendario"></a>
## Convites e calendário

Ao criar, reagendar ou cancelar uma reunião, cada participante recebe um e-mail com um arquivo de calendário (`.ics`) anexado, compatível com Google Agenda, Outlook e outros clientes. O arquivo nunca lista os outros participantes convidados — cada pessoa só vê a si mesma no evento que recebe.

Alterar apenas o título ou a descrição de uma reunião não dispara um novo aviso; só mudanças de data, horário ou link notificam o time.

O Sprickis não envia lembretes agendados antes do evento — quem quiser ser avisado deve salvar o `.ics` na própria agenda.

---

<a id="sino-de-notificacoes"></a>
## Sino de notificações

No topo da interface, o sino mostra a contagem de notificações não lidas e a lista das mais recentes — hoje, principalmente avisos de reuniões (convite, alteração e cancelamento). Marcar uma notificação (ou todas) como lida é permitido a qualquer papel, inclusive Viewer, mesmo em projetos onde esse papel não edita mais nada.

---

<a id="quem-ve-quem-edita"></a>
## Quem vê e quem pode alterar

| Ação | Owner | Admin | Lead | Developer | Viewer |
|---|:---:|:---:|:---:|:---:|:---:|
| Ver a tela de Reuniões, participantes e notas | ✅ | ✅ | ✅ | ✅ | ✅ |
| Criar, editar e cancelar uma reunião | ✅ | ✅ | ✅ | ❌ | ❌ |
| Marcar uma reunião como realizada (se for participante) | ✅ | ✅ | ✅ | ✅* | ❌ |
| Gerar relatório de reuniões | ✅ | ✅ | ✅ | ❌ | ❌ |
| Ler o histórico de relatórios e baixar o PDF | ✅ | ✅ | ✅ | ✅ | ✅ |
| Ver e marcar como lidas as próprias notificações | ✅ | ✅ | ✅ | ✅ | ✅ |

\* Apenas se for participante da reunião em questão.
