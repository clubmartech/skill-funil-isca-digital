# Contexto do projeto — funil de isca digital

Camada de configuração desta skill. O `SKILL.md` descreve o método; aqui fica o que depende do seu negócio.
Preencha no `CONTEXTO-DO-PROJETO.md` (ou em `CONTEXTO_PROJETO`); o que faltar, o agente pergunta na hora da
tarefa e oferece gravar.

## Campos usados

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `marca.nome` | assinatura do material, da página e do e-mail | Empresa Exemplo | sim |
| `marca.tom_de_voz` | voz do material e das páginas | direto e próximo | recomendado |
| `mercado.paises` / `mercado.idioma` | idioma, formatos de data e moeda do material | Portugal / pt-PT | sim |
| `mercado.jurisdicao_privacidade` | decide o que o formulário precisa ter (consentimento, base legal) | GDPR; LGPD; CCPA/CPRA | sim, para a etapa 2 |
| `publico.principal` | linha "público" do briefing | donos de clínica com 2 a 10 profissionais | sim |
| `oferta.produtos` | a ponte para a oferta paga | plano anual do software | sim |
| `oferta.provas` | números que o material pode citar, com fonte | só os que tenham fonte aberta | não |
| `canais.cms` / `canais.cms_conector` | onde nascem os rascunhos | WordPress com conector MCP | sim, para a etapa 2 |
| `canais.esp` / `canais.crm` | destino dos contatos e do e-mail de entrega | Brevo; planilha | sim, para a etapa 2 |
| `dados.analytics` | puxar as páginas de maior tráfego e medir em 7 e 30 dias | GA4, Plausible | recomendado |
| `dados.padrao_utm` | UTM de cada gatilho | registro de campanhas do projeto | recomendado |
| `operacao.automacao` | onde roda o envio da entrega, sempre desativado | n8n, Make, Zapier | não |
| `operacao.repositorio_ativos` | onde ficam o pacote local e as imagens | pasta `ativos/` | não |
| `operacao.aprovacao` | quem dá o "aprovado" do portão 1 | o responsável pelo conteúdo | sim |
| `operacao.regras_do_projeto` | regras de publicação e de dados do projeto | arquivo de guardrails | não |

## Sem o campo

- Sem `mercado.jurisdicao_privacidade` ou sem base legal escrita: **não monte formulário que grava e-mail.**
  A isca pode sair **aberta** (download sem cadastro), para medir interesse pelo clique, ou ficar em rascunho.
- Sem `canais.cms`: entregue o pacote local e a copy; a montagem (etapa 2) espera o destino.
- Sem `canais.crm`/`canais.esp` ou sem destino definido para os contatos: registre como pendência; formulário
  sem destino e sem retenção definida é passivo.
- Sem `dados.analytics`: a escolha pela origem de tráfego usa o que o usuário trouxer (páginas, posts, anúncios);
  nunca invente volume.

## Estado da captura (conferir antes de usar)

Preencha esta tabela na primeira vez; ela decide o que a etapa 2 pode fazer.

| Item | Estado | Fonte |
| --- | --- | --- |
| Tráfego por origem | [a preencher: páginas e canais com mais visitas] | analytics do projeto |
| Gancho no site (botão, popup ou caixa contextual) | [a preencher: existe? onde?] | CMS / tag manager |
| E-mail marketing | [a preencher: operação ativa ou não] | `canais.esp` |
| CRM | [a preencher: implantado ou não] | `canais.crm` |
| Base legal de e-mail, retenção, consentimento | [a preencher: escrita ou não] — bloqueia a etapa 2.3 | skill `governanca-e-privacidade` |
| Destino dos contatos capturados | [a preencher] | `canais.crm` |

## Onde cada coisa fica (padrão sugerido)

| O quê | Onde |
| --- | --- |
| Pacote local da isca (etapa 1) | `$PROJETO_RAIZ/iscas/<slug>/` — `conteudo.html`, `meta.json`, `fontes.md`, `manifesto.md` (a pasta nasce na primeira isca) |
| Registro da isca no site | tipo de conteúdo de download do CMS, sempre rascunho |
| Página de captura | página do construtor do CMS em rascunho, com os componentes nativos e o CSS global do tema |
| Estilo do material | identidade visual do projeto (skill `identidade-de-marca` e `marca.json`) |
| Oferta paga (ponte) | `oferta.produtos` |
| UTMs | skill `padrao-de-utm` |
| Validador de texto | `scripts/validar_conteudo.py` da skill `redacao-editorial` |
| Sinais de texto de IA | `../redacao-editorial/references/sinais-de-texto-ia.md` |

## Escolhas de projeto desta skill

| Fluxo "funil em um comando" costuma fazer | Esta skill faz | Por quê |
| --- | --- | --- |
| Usar um bloco de notas como central do pipeline | pacote local + rascunhos no CMS do projeto | o destino primário é o CMS |
| Página HTML solta em site estático, deploy por `git push` | página do construtor do CMS em rascunho, publicação humana | publicar é ação pública |
| Commit e push no fim do comando | a montagem termina em rascunho | nenhum passo publica sozinho |
| Webhook de CRM colado no prompt | formulário do CMS + automação desativada com segredo | webhook público sem autenticação é risco |
| PDF gerado por navegador a partir de HTML solto | modelo de materiais ricos do projeto | o sistema visual já existe |
| HTML de referência criado à mão | design system e tema existentes | duas fontes de estilo divergem |
| Estatísticas de abertura tiradas de blogs | só fonte primária | número sem fonte não entra |

## Candidatas a primeira isca (exemplos entre nichos)

Hipóteses, não decisão. Escolher pela etapa 0, com o dado de tráfego do mês.

| Origem de tráfego | Isca possível | Ponte |
| --- | --- | --- |
| calculadora ou simulador (retorno de anúncio, custo por cliente, tamanho de amostra) | matriz de decisão "o que fazer com este número" | o produto ou serviço que age sobre esse número |
| ferramenta de copy ou de texto | checklist de revisão antes de publicar | o curso, a consultoria ou o plano de revisão |
| artigos de glossário com muita impressão e pouco clique | mapa de termos por área | a trilha de entrada da oferta |
| página de serviço de uma clínica ou escritório | guia "antes da primeira consulta" | agendamento |
