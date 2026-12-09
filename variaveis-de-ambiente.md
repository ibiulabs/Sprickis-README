# Variáveis de ambiente

O Sprickis guarda, de forma cifrada, as variáveis de ambiente de cada projeto — chaves de API, tokens e outros segredos usados fora do Sprickis — com um fluxo de acesso temporário por código enviado ao e-mail da conta.

---

<a id="como-funciona"></a>
## Como funciona

Os valores ficam sempre cifrados em repouso. Para consultar ou alterar qualquer variável, a conta precisa pedir um código de acesso, recebido por e-mail, e usá-lo para liberar o acesso por uma janela de tempo fixa — depois disso, é preciso pedir um código novo. Não há renovação automática.

Enquanto o acesso está liberado, os valores aparecem mascarados por padrão; revelar ou copiar um valor é uma ação separada, sob demanda, e nunca fica registrada em nenhum lugar fora do próprio Sprickis.

---

<a id="tela-de-variaveis"></a>
## Tela de Variáveis de ambiente

Na navegação do projeto, clique em **Variáveis de ambiente**. A seção não aparece para o papel Viewer, nem na navegação nem na busca.

- Tabela com a chave, o valor mascarado, se a variável é visível para Developers e quando foi atualizada pela última vez
- Revelar ou copiar um valor individualmente
- Importar várias variáveis de uma vez colando o conteúdo de um arquivo `.env`
- Histórico de alterações por variável (criação, edição, exclusão e mudança de visibilidade)
- Registro de quem revelou ou copiou qual variável e quando

---

<a id="quem-ve-quem-edita"></a>
## Quem vê e quem pode alterar

| Ação | Owner | Admin | Lead | Developer | Viewer |
|---|:---:|:---:|:---:|:---:|:---:|
| Pedir código e liberar o acesso | ✅ | ✅ | ✅ | ✅ | ❌ |
| Ver e revelar variáveis marcadas como visíveis para Developers | ✅ | ✅ | ✅ | ✅ | ❌ |
| Ver e revelar todas as variáveis do projeto | ✅ | ✅ | ✅ | ❌ | ❌ |
| Ler o histórico de alterações | ✅ | ✅ | ✅ | ❌ | ❌ |
| Criar, editar, importar e apagar variáveis | ✅ | ✅ | ❌ | ❌ | ❌ |
| Ler o registro de quem revelou ou copiou cada variável | ✅ | ✅ | ❌ | ❌ | ❌ |

Developer nunca sabe se uma variável que não pode ver existe ou não — tentar acessá-la diretamente tem a mesma resposta de "não encontrada" de uma variável inexistente.

Ver também [seguranca-privacidade.md](seguranca-privacidade.md) para como o Sprickis protege dados sensíveis de forma geral.
