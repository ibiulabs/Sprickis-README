# Segurança e Privacidade

Este documento descreve, de forma resumida e orientativa, como o Sprickis protege contas, dados e o acesso entre papéis. Para a política de privacidade formal (cookies, consentimento, direitos do usuário), veja [Política de Privacidade](https://sprickis.ibiulabs.com/privacy).

---

<a id="contas-e-acesso"></a>
## Contas e acesso

- Senhas são guardadas de forma irreversível (hash), nunca em texto puro — nem mesmo a equipe do Sprickis pode recuperar a senha original de uma conta.
- Login por e-mail/senha e por GitHub têm limite de tentativas: várias tentativas seguidas sem sucesso bloqueiam novas tentativas temporariamente, tanto por conta quanto por origem da requisição, para dificultar ataques automatizados.
- Links de convite e de redefinição de senha usam um token de uso único, guardado de forma irreversível no banco — o Sprickis não consegue reconstruir o link original a partir do que está armazenado. Cada link expira depois de um tempo limitado.

---

<a id="controle-de-acesso-por-papel"></a>
## Controle de acesso por papel

- Toda ação de escrita (criar, editar, mover, excluir) é verificada contra o papel atual da pessoa no workspace **no momento da ação**, nunca a partir de uma informação antiga guardada na sessão.
- Essa verificação acontece em duas camadas independentes: na rota da aplicação e, de forma redundante, diretamente nas políticas de acesso do banco de dados — mesmo que uma camada falhasse, a outra ainda impediria o acesso indevido.
- **Viewer é comprovadamente somente leitura**: não há nenhum caminho (tela, atalho ou chamada direta) pelo qual um Viewer consiga escrever em dados de workspace ou projeto, confirmado por testes automatizados contra o banco real.
- Algumas seções têm uma regra de visibilidade própria, diferente da ordem normal de papéis — a mais notável é o **Orçamento**, visível a Owner/Admin/Lead/Viewer mas nunca a Developer (ver [orcamento.md](orcamento.md)). Essa regra é aplicada de forma independente na aplicação e no banco, nos dois casos.

---

<a id="o-que-cada-papel-ve"></a>
## O que cada papel vê

A maior parte dos dados de um projeto (tarefas, roadmap, milestones, horas de cada pessoa) é visível a **todos os papéis do workspace**, inclusive Viewer — essa transparência é uma decisão deliberada do produto. As únicas exceções são:

- **Orçamento**: nunca visível a Developer (ver acima).
- **Convites pendentes** e **configurações de workspace/projeto**: visíveis só a quem tem permissão de gerenciar (Admin/Owner, ou Lead no caso de configurações de projeto).

---

<a id="criptografia"></a>
## Proteção de dados sensíveis

Tokens de acesso usados pela integração com repositórios GitHub (diferente do login) são guardados cifrados, não em texto puro. O mesmo vale para as **variáveis de ambiente** de cada projeto (ver [variaveis-de-ambiente.md](variaveis-de-ambiente.md)): os valores ficam sempre cifrados em repouso, e consultá-los exige um código de acesso enviado por e-mail, válido por uma janela de tempo curta e fixa, nunca renovada automaticamente.

---

<a id="cabecalhos-e-navegador"></a>
## Proteções no navegador

O Sprickis configura cabeçalhos de segurança padrão do mercado em todas as páginas (prevenção de clickjacking, de sniffing de tipo de conteúdo, controle de quais informações de origem são enviadas a terceiros, e bloqueio de acesso a câmera/microfone/localização que a aplicação nunca usa).

Quando uma pessoa define uma foto de perfil por URL, essa imagem é carregada diretamente pelo **navegador de quem a visualiza** — o servidor do Sprickis nunca acessa essa URL. A página informa ao servidor de imagem a política de não enviar a origem da requisição (`referrer`), reduzindo o que o dono daquele servidor de imagem pode inferir sobre quem a visualizou.

---

<a id="auditoria"></a>
## Auditoria

O código do Sprickis passou por uma revisão de segurança antes do lançamento público, cobrindo autenticação, controle de acesso por papel, validação de entrada, cabeçalhos HTTP e dependências de terceiros.
