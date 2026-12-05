# Interface — ferramentas-html

**Quando entra:** Construir, corrigir, testar e publicar ferramentas web embutidas num CMS (calculadoras, geradores, validadores) como widget HTML com JS e CSS próprios servidos à parte: pasta por ferramenta num repositório git, runtime e CSS compartilhados, componentes prontos (select com busca, avisos), classe de conversão no botão, teste de navegador na página no ar, publicação com backup, hash, versão no widget e limpeza dos dois caches. Use para "nova ferramenta", "cria uma calculadora/gerador/validador", "a ferramenta X está quebrada", "publica a ferramenta", "widget HTML", "CSS das ferramentas" ou um slug. NÃO use para a ficha SEO da página (`redacao-editorial`) nem app com backend.

**Recebe:** objetivo, slug, pasta da ferramenta, runtime compartilhado, comportamento esperado e autorização

**Entrega:** ferramenta com arquivos, versão e testes pertinentes conferidos; publicação apenas no escopo autorizado

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Formatos e documentos** — `../roteador-de-skills/references/interfaces/formatos.md`. Ao escolher o artefato, o canal e o executor de documento ou peça.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se for necessário obter alteração ou consulta conferida no estado real do CMS → site-wordpress** (`propria:site-wordpress`). Entregue: ferramenta web com comportamento e layout verificados; decisões, fontes, restrições e pendências preservadas. Localização: `../site-wordpress/SKILL.md`.
- **Se houver decisão de identidade ou assinatura → identidade-de-marca** (`propria:identidade-de-marca`). Entregue: ferramenta web com comportamento e layout verificados; decisões, fontes, restrições e pendências preservadas. Localização: `../identidade-de-marca/SKILL.md`.
- **Se o pedido for desenhar ou implementar componente 3D de interface web → threejs-componentes** (`propria:threejs-componentes`). Entregue: função, identidade, conteúdo, stack existente, referências e autorização recebida. Localização: `../threejs-componentes/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir comportamento real, compatibilidade, referências e efeitos externos; não declarar execução pela existência de instrução.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
