# Interface — funil-isca-digital

**Quando entra:** Monta o funil de isca digital de ponta a ponta com portões humanos: escolhe a isca pelo tráfego que já existe, pesquisa com fonte, escreve o material, prepara página de captura, formulário com consentimento, e-mail de entrega e UTMs, tudo como rascunho até a aprovação. Use para "funil", "isca digital", "lead magnet", "material rico", "página de captura", "/nova-isca", "/montar-funil" ou "captar lead da ferramenta". NÃO use só para decidir que isca criar (`lead-magnets`), só para a copy da página (`redator-lp`) nem para a régua depois da captura (`crm-lifecycle`).

**Recebe:** tema ou página de origem do tráfego, público, formato, oferta de destino e estado da base legal de e-mail

**Entrega:** briefing da isca, pacote local do material com fontes e manifesto; depois da aprovação, rascunhos de entrega, página de captura, obrigado, copy de e-mail, UTMs e automação desativada

**Fronteira:** Etapa de material nunca toca o CMS. Montagem só depois de aprovação humana do material e termina em rascunho: publicar, ativar automação e ligar o gatilho no site são do humano. Sem base legal de e-mail escrita, não monta formulário que grava contato.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Escrita e linguagem** — `../roteador-de-skills/references/interfaces/linguagem.md`. Quando houver texto destinado a um público ou pessoa que assina.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se ainda for preciso decidir que tipo de isca vale a pena → lead-magnets** (`externa:lead-magnets`). Entregue: briefing da isca, pacote local, decisões, fontes, autorização vigente e pendências; nada publicado. Localização: skill `lead-magnets`, de outro pacote (se não estiver instalada, siga sem ela).
- **Para pesquisar, escrever e validar o material → redacao-editorial** (`propria:redacao-editorial`). Entregue: briefing da isca, pacote local, decisões, fontes, autorização vigente e pendências; nada publicado. Localização: `../redacao-editorial/SKILL.md`.
- **Para a copy da página de captura, depois do material aprovado → redator-lp** (`outra:redator-lp`). Entregue: briefing da isca, pacote local, decisões, fontes, autorização vigente e pendências; nada publicado. Localização: skill `redator-lp`, de outro pacote (se não estiver instalada, siga sem ela).
- **Para a copy do e-mail de entrega → redator-email** (`outra:redator-email`). Entregue: briefing da isca, pacote local, decisões, fontes, autorização vigente e pendências; nada publicado. Localização: skill `redator-email`, de outro pacote (se não estiver instalada, siga sem ela).
- **Antes de montar formulário: base legal, consentimento e retenção → governanca-e-privacidade** (`propria:governanca-e-privacidade`). Entregue: briefing da isca, pacote local, decisões, fontes, autorização vigente e pendências; nada publicado. Localização: `../governanca-e-privacidade/SKILL.md`.
- **Para o fluxo de entrega, entregue desativado → automacoes-integracoes** (`propria:automacoes-integracoes`). Entregue: briefing da isca, pacote local, decisões, fontes, autorização vigente e pendências; nada publicado. Localização: `../automacoes-integracoes/SKILL.md`.
- **Para os links de cada gatilho da isca → padrao-de-utm** (`propria:padrao-de-utm`). Entregue: briefing da isca, pacote local, decisões, fontes, autorização vigente e pendências; nada publicado. Localização: `../padrao-de-utm/SKILL.md`.
- **Para criar os rascunhos e conferir a renderização → site-wordpress** (`propria:site-wordpress`). Entregue: IDs, slugs, prévias e pendências; status rascunho conferido. Localização: `../site-wordpress/SKILL.md`.
- **Depois da captura, para a régua de relacionamento → crm-lifecycle** (`propria:crm-lifecycle`). Entregue: briefing da isca, pacote local, decisões, fontes, autorização vigente e pendências; nada publicado. Localização: `../crm-lifecycle/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir segmentação, estado, deduplicação, supressão e métricas; escrever uma mensagem não autoriza enviá-la.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
