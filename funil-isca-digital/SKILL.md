---
name: funil-isca-digital
description: >-
  Monta o funil de isca digital de ponta a ponta com portões humanos: escolhe a isca pelo
  tráfego que já existe, pesquisa com fonte, escreve o material, prepara página de captura,
  formulário com consentimento, e-mail de entrega e UTMs, tudo como rascunho até a aprovação.
  Use para "funil", "isca digital", "lead magnet", "material rico", "página de captura",
  "/nova-isca", "/montar-funil" ou "captar lead da ferramenta". NÃO use só para decidir que isca
  criar (`lead-magnets`), só para a copy da página (`redator-lp`) nem para a régua depois da
  captura (`crm-lifecycle`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz
do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `marca.nome`, `marca.tom_de_voz`,
`mercado.paises`, `mercado.idioma`, `mercado.jurisdicao_privacidade`, `publico.principal`, `oferta.produtos`,
`oferta.provas`, `canais.cms`, `canais.cms_conector`, `canais.esp`, `canais.crm`, `dados.analytics`,
`dados.padrao_utm`, `operacao.automacao`, `operacao.repositorio_ativos`, `operacao.aprovacao`,
`operacao.regras_do_projeto`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa
atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Funil de isca digital — um comando abre, um humano aprova, outro comando monta

Um funil de isca tem seis peças: o material, a página de captura, o formulário, a entrega, o e-mail
e a medição. O erro comum é montar as seis de uma vez e publicar no automático. Aqui o trabalho é
dividido em dois comandos (ou duas etapas, se o seu ambiente não tiver comandos) com um portão
humano no meio, e nada sai do estado de rascunho sem aprovação.

## O fluxo

| Etapa | Gatilho | Produz | Portão de saída |
| --- | --- | --- | --- |
| 0. Escolha | pedido ou dado de tráfego | briefing: público, problema, promessa, formato, ponte para a oferta paga | o briefing responde "por que esta isca, para quem, vindo de onde" |
| 1. Material | `/nova-isca <tema>` | pacote local: conteúdo, metadados, fontes, manifesto | **revisão humana do material** |
| 2. Montagem | `/montar-funil <slug>` depois do "aprovado" | rascunhos no CMS: entrega, página, formulário, obrigado; copy do e-mail; UTMs; automação desativada | conferência visual e checagem de consentimento |
| 3. Ativação | humano | publica, ativa a automação, liga o gatilho no site | teste ponta a ponta com um cadastro de teste |
| 4. Medição | 7 e 30 dias depois | leitura de visitas, cadastros e cliques na ponte | registro do resultado no destino primário |

## Etapa 0 — escolher pela origem, não pelo tema

A melhor isca complementa uma página que já recebe gente. Antes de escrever, puxe as páginas de maior
tráfego (orgânico, pago ou de indicação, pelo analytics do projeto) e pergunte: o que a pessoa que acabou
de usar esta ferramenta, ler este artigo ou ver este produto precisa em seguida? A resposta é o tema. Isca sem origem de tráfego definida não entra no fluxo.

O briefing tem sete linhas: público (a ficha do contexto do projeto, ou uma frase escrita agora), problema, promessa em uma frase, formato, origem de tráfego
(páginas e posição do gatilho), ponte para a oferta paga e o que o material **não** cobre.

| Formato | Quando | Teto |
| --- | --- | --- |
| checklist ou matriz preenchível | a página de origem é uma calculadora, simulador ou diagnóstico | 1–2 páginas |
| planilha ou template | o próximo passo é aplicar com dados próprios | 1 arquivo + instrução de uso |
| guia curto | o assunto pede contexto antes da ação | 8–15 páginas |
| mini-aula ou série por e-mail | só depois de existir base legal e envio em operação | — |

## Etapa 1 — material com fonte

1. Pesquise com fonte que dá para abrir: número sem origem, data e escopo não entra. Estatística de blog
   que cita outro blog não é fonte.
2. Escreva na voz da marca (`marca.tom_de_voz`) e na estrutura de materiais ricos do projeto, se houver
   (promessa de leitura, unidades situação → conceito → exemplo → limite, síntese aplicada, fontes e
   próximo passo).
3. Passe o catálogo de sinais de texto de IA e o validador de conteúdo da skill `redacao-editorial`.
4. Salve o pacote local (conteúdo, `meta.json` com slug, público, fontes e ponte, manifesto) e pare.
   **A etapa 1 nunca toca o CMS.** Termina pedindo a revisão do material.

## Etapa 2 — montagem como rascunho

Só começa com o material aprovado por humano na conversa. Monta, nesta ordem, sem publicar:

1. **Entrega:** o arquivo final (PDF pelo modelo de materiais ricos do projeto, planilha ou página de
   conteúdo) e o registro do tipo de conteúdo de download no CMS (`canais.cms`), em rascunho.
2. **Página de captura:** copy pela skill de LP; layout com os componentes nativos do construtor de
   páginas e o sistema visual que o projeto já tem. Nunca uma página HTML solta fora do CMS.
3. **Formulário:** nome e e-mail, consentimento explícito em caixa não marcada, link da política,
   finalidade escrita. Sem base legal documentada para e-mail na jurisdição do projeto
   (`mercado.jurisdicao_privacidade`), o formulário não é montado: pare e encaminhe para governança.
4. **Página de obrigado:** entrega imediata do material e a ponte para a oferta paga, com UTM.
5. **E-mail de entrega:** copy pela skill de e-mail. A automação que envia (`operacao.automacao`, ex.:
   n8n, Make, Zapier, ou o próprio ESP) nasce **desativada**, com segredo de webhook e execução manual
   de teste registrada.
6. **Gatilho no site:** onde a isca aparece (popup contextual, CTA da ferramenta, caixa no verbete),
   com UTM gerada pelo padrão do projeto (`dados.padrao_utm`).

## Bugs e armadilhas conhecidos

- **Publicar no automático.** Fluxos de "funil em um comando" costumam fazer commit e deploy no fim.
  Aqui o comando termina em rascunho; publicar e ativar são do humano.
- **Estatística de abertura sem fonte.** Material de isca costuma abrir com "71% dos profissionais…".
  Sem fonte primária, corte.
- **Página fora do sistema visual.** A página que "não parece IA" sai do design system existente, não
  de um HTML de referência novo.
- **Lead sem destino.** Formulário que grava contato sem destino definido e sem retenção definida é
  passivo legal (LGPD, GDPR, CCPA/CPRA ou a lei do seu mercado), não ativo de marketing.

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| decidir que tipo de isca vale a pena | `lead-magnets` (se instalada) |
| isca interativa (ferramenta como isca) | `free-tools` e `ferramentas-html` |
| escrever o material | `redacao-editorial` (pesquisa, fontes, validador, sinais de IA) |
| copy da página de captura | `redator-lp` (se instalada; senão, escreva o bloco a bloco com o briefing da etapa 0) |
| e-mail de entrega | `redator-email` (se instalada; senão, siga o mesmo método com assunto, corpo curto e um único CTA) |
| base legal, consentimento, retenção | `governanca-e-privacidade` |
| automação de entrega | `automacoes-integracoes` |
| UTM dos gatilhos | `padrao-de-utm` |
| checklist de UX e acessibilidade da página e do formulário | `ui-ux-pro-max` |
| rascunho, construtor de páginas e caches do site | `site-wordpress` |
| régua depois da captura | `crm-lifecycle` |

Contexto do projeto (campos, estado da captura e destinos): [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md).
