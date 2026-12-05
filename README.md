# funil-isca-digital

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Marketing e vendas**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Monta o funil de isca digital de ponta a ponta com portões humanos: escolhe a isca pelo tráfego que já existe, pesquisa com fonte, escreve o material, prepara página de captura, formulário com consentimento, e-mail de entrega e UTMs, tudo como rascunho até a aprovação.

**Quando usar.** Use para "funil", "isca digital", "lead magnet", "material rico", "página de captura", "/nova-isca", "/montar-funil" ou "captar lead da ferramenta".

**Quando não usar.** NÃO use só para decidir que isca criar (`lead-magnets`), só para a copy da página (`redator-lp`) nem para a régua depois da captura (`crm-lifecycle`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Tenha à mão o tráfego do mês por página e a oferta paga que a isca deve levar (campo oferta.produtos do contexto).
2. Peça a isca citando a página de origem do tráfego, não só o tema.
3. Aprove o briefing de sete linhas e o material antes de pedir a montagem; a montagem termina em rascunho.
4. Confira cada estatística: sem fonte primária, ela sai. Publicar e ativar a captura é seu.

## Exemplo

**Pedido ao agente:**

> Minha clínica veterinária em Lisboa recebe a maior parte das visitas na página 'vacinas para cachorro'. Cria a isca digital para essa página.

**O que você recebe:**

Briefing: público (donos de cão filhote), problema (calendário confuso), promessa em uma frase, formato (checklist de 2 páginas) e ponte para a consulta de rotina.
Texto do checklist com fontes abertas e sem estatística sem origem.
Pacote em rascunho: página de captura, e-mail de entrega com UTM do projeto e passo a passo para você revisar, publicar e ativar o formulário.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  interface.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.nome` | Empresa Exemplo |
| `marca.tom_de_voz` | ex.: direto e próximo; técnico e sóbrio; divertido |
| `mercado.paises` | ex.: Brasil; Portugal; México; Estados Unidos |
| `mercado.idioma` | ex.: pt-BR, pt-PT, es-MX, en-US |
| `mercado.jurisdicao_privacidade` | ex.: LGPD, GDPR, CCPA/CPRA, nenhuma específica |
| `publico.principal` | quem compra/usa, em uma frase |
| `oferta.produtos` | lista curta com nome e para quem |
| `oferta.provas` | números e casos que podem ser citados, cada um com fonte |
| `canais.cms` | ex.: WordPress, Webflow, Ghost, Shopify, site estático |
| `canais.cms_conector` | nome do conector MCP ou API do CMS, se houver |
| `canais.esp` | ferramenta de e-mail (ex.: Mailchimp, RD Station, Brevo, HubSpot) |
| `canais.crm` | ex.: HubSpot, Pipedrive, Salesforce, planilha |
| `dados.analytics` | ex.: GA4, Matomo, Plausible |
| `dados.padrao_utm` | link para o registro de campanhas, se houver |
| `operacao.automacao` | ex.: n8n, Make, Zapier |
| `operacao.repositorio_ativos` | onde ficam imagens, vídeos, sons (ver `ATIVOS_DIR`) |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-funil-isca-digital
cd skill-funil-isca-digital
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `funil-isca-digital` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`automacoes-integracoes`](https://github.com/clubmartech/skill-automacoes-integracoes)
- [`crm-lifecycle`](https://github.com/clubmartech/skill-crm-lifecycle)
- [`ferramentas-html`](https://github.com/clubmartech/skill-ferramentas-html)
- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca)
- [`padrao-de-utm`](https://github.com/clubmartech/skill-padrao-de-utm)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`site-wordpress`](https://github.com/clubmartech/skill-site-wordpress)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
