# Contexto do projeto — ferramentas HTML

A `SKILL.md` descreve o método. Esta referência traz (1) os campos de contexto e variáveis que a skill lê,
(2) a **estrutura recomendada** do repositório de ferramentas, (3) os valores de tokens a registrar e
(4) o procedimento de QA e publicação a preencher com os comandos do seu projeto. Nunca invente valores: o
que faltar, pergunte ou meça no repositório.

## Variáveis e campos

| Variável / campo | Descrição | Segredo? | Exemplo | Obrigatória? |
| --- | --- | --- | --- | --- |
| `FERRAMENTAS_REPO` / `canais.ferramentas_repositorio` | raiz do repositório git das ferramentas | não | `~/projetos/ferramentas-html` | sim |
| `FERRAMENTAS_PREFIXO` / `canais.ferramentas_prefixo` | prefixo curto de arquivos, classe e runtime (`<pfx>`) | não | `ex` | sim (padrão sugerido: `ft`) |
| `SITE_URL` / `marca.site` | domínio onde as ferramentas rodam | não | `https://exemplo.com` | sim |
| `WP_SSH_HOST`, `WP_PATH` | acesso ao servidor para publicar | não | `meusite-prod`, `~/public_html` | só para publicar |
| `ASSETS_REMOTE_DIR` | pasta no servidor de onde JS e CSS são servidos | não | `wp-content/uploads/ferramentas/` | só para publicar |
| `canais.ferramentas_publicacao` | procedimento e comandos de deploy do projeto | não | script `publicar.sh`, pipeline CI, WP-CLI | sim para publicar |
| `canais.cms_caches` | os dois caches e como limpar | não | construtor + página/CDN | sim para publicar |
| `marca.config_visual` | `marca.json` (paleta, fontes, logo) que gera os tokens | não | `marca.json` | recomendado |
| `dados.tag_manager` | onde se mede o evento de conversão | não | Google Tag Manager | não |
| `mercado.idioma`, `mercado.moeda`, `mercado.fuso` | formatos de número, data e moeda no runtime | não | `es-MX`, `MXN`, `America/Mexico_City` | recomendado |
| `operacao.aprovacao` | quem autoriza publicar | não | responsável de produto | recomendado |

Sem `marca.json`: use a paleta neutra (primária `#2563EB`, texto `#111827`, fundo `#FFFFFF`, fonte `Inter`) e
avise que os tokens são provisórios. Sem `canais.ferramentas_publicacao`: construa e teste localmente e entregue
os passos de publicação para o usuário aprovar; não improvise comando de produção.

## Estrutura recomendada do repositório

```
ferramentas-html/
├── <slug>/                          # uma pasta por ferramenta
│   ├── <pfx>-<slug>.js              # comportamento, NÃO minificado — o que sobe para o servidor
│   ├── <pfx>-<slug>.css             # CSS próprio, escopado por #tool-<slug>
│   ├── widget.html                  # bloco HTML do widget no template do construtor (original)
│   ├── index.html                   # prévia local, gerada de widget.html (script de QA)
│   └── markup.html                  # opcional: HTML renderizado de uma página já publicada — referência, não fonte
├── _assets/
│   ├── <pfx>-ferramentas.css        # CSS compartilhado (tokens + componentes) — o mesmo que está no servidor
│   └── <pfx>-ferramentas.js         # runtime compartilhado: window.<PFX>
├── _qa/                             # testes, auditoria, scripts de publicação
│   ├── INSTRUCOES-AGENTES.md        # ciclo de correção, regras e formato da entrega
│   ├── harness.py                   # esteira de teste com Playwright (um harness só; ninguém edita em paralelo)
│   ├── tests/<slug>.py              # teste por ferramenta, com valor esperado de fonte independente
│   ├── auditoria/<slug>.json        # achados por ferramenta, com severidade
│   ├── originais/<slug>.js          # backup antes de editar
│   └── popups/README.md             # regra do popup de captação (quando abre, quais ferramentas são lead)
├── .github/workflows/ci.yml         # CI: sintaxe de JS, JSON e scripts + baterias de teste
├── URLS-FERRAMENTAS.md              # arquivo ↔ URL ↔ id do post ↔ data
└── CORRECOES-AAAA-MM-DD.md · VERIFICACAO-AAAA-MM-DD.md   # relatórios datados das rodadas
```

`widget.html` e `index.html` **não se editam à mão** (instruções de QA): se o HTML precisar mudar, descreva a
troca exata; o widget local é espelhado pelos scripts de publicação.

### Leia antes de tocar em qualquer arquivo

| Arquivo | Para quê |
| --- | --- |
| `_qa/INSTRUCOES-AGENTES.md` | **Obrigatório.** O ciclo de correção (backup → teste → corrigir → `--local` → `node --check`), as regras e o formato da entrega |
| `_qa/auditoria/<slug>.json` | o que a auditoria achou na ferramenta: esperado × obtido e anomalias com severidade — ponto de partida de qualquer conserto |
| `_qa/harness.py` (docstring) | como escrever `_qa/tests/<slug>.py`. Não edite o harness: outros agentes usam em paralelo |
| relatórios datados de correção e verificação | o que já foi corrigido e verificado — não refaça |
| `URLS-FERRAMENTAS.md` | slug ↔ URL ↔ post; slug ↔ id do template do construtor |

## Sistema compartilhado — o que registrar

**CSS** (`_assets/<pfx>-ferramentas.css`, tokens em `.<pfx>-tool{…}`): fonte (`marca.fontes.texto`), cor
primária e a versão mais escura do botão (por contraste, mínimo 4,5:1 do texto sobre o fundo do botão), raio
do card, raio do campo, **raio do botão** (token próprio), alvo de toque mínimo (44 px). Registre também o raio
que o kit do construtor impõe a todo botão: o CSS compartilhado o sobrepõe de propósito (ex.: `body .<pfx>-tool button`,
especificidade 0,1,2), e quem "corrige" para o valor do kit desfaz o design.

**Runtime** (`_assets/<pfx>-ferramentas.js`, `window.<PFX>`, carregado no widget **antes** de `<pfx>-<slug>.js`).
Funções esperadas: `parseNumero`/`formatarNumero` (no formato de `mercado.idioma`: separador decimal e de milhar),
`escapeHtml`, `createFormStorage('tool-<slug>')`, `toast`, `await avisar` (no lugar de `alert`), `await confirmar`
(no lugar de `confirm`), `copiar`, `debounce`, `hojeISO` (data local no fuso do projeto), `leadPopup`.

**Casca do widget:** dependências por `<link>` (framework de CSS, ícones, fontes, `<pfx>-ferramentas.css?v=…`,
`<pfx>-<slug>.css?v=…`) → `<div id="tool-<slug>" class="<pfx>-tool">` → scripts com `?v=…`.

**Título de card — não há tag única.** Siga o nível de título já usado na própria ferramenta (ou na vizinha mais
recente, se for nova); nunca `<h1>`. Meça com `grep` nos `widget.html` antes de padronizar.

**CTA de conversão:** `class="… <pfx>-tool-cta" data-<pfx>-tool="<slug>"` no botão de entrega. Ferramenta sem
botão de envio dispara `document.dispatchEvent(new CustomEvent('<pfx>:acao'))` quando o resultado fica pronto.
Liste em `_qa/popups/README.md` as ferramentas que ficam sem popup.

**Endpoints do servidor:** consultas a serviços externos (busca de HTML de uma URL, WHOIS, OCR, geocodificação)
passam por um endpoint do plugin do projeto, com bloqueio de rede interna (proteção contra SSRF) e limite por
IP. **As chaves de API ficam no servidor**; confira por `grep` que nenhum `<pfx>-*.js` tem chave embutida.

**Ícones:** biblioteca de ícones por CSS/SVG ou web component de licença livre, com versão fixa na casca
(ex.: `<script type="module" src="…@x.y.z/…">`); traço na cor do texto em botão e campo, camadas coloridas
só em 32 px ou mais. Registre a escolha para que as ferramentas novas sigam a mesma.

## Componente: select com busca (combobox acessível)

Combobox no padrão ARIA 1.2 (`combobox` + `listbox`) para listas longas (origem e mídia de um gerador de UTM,
país, moeda). Monte-o na **frente do `<select>` nativo**, que continua no DOM como fonte da verdade (escondido,
`aria-hidden`, `tabindex -1`).

- **Comportamento:** escolher grava no `<select>` e dispara `input` + `change`; mudanças feitas por fora no
  `<select>` voltam por `sincronizar()` (listener de `change` + `MutationObserver`); `.is-invalid` espelhado.
  Teclado completo (setas, Home/End, Enter, Esc, Tab, digitar abre filtrando), clique fora fecha, busca sem
  acento, alvo de 44 px no mobile, sem biblioteca de terceiros.
- **API sugerida:** `new Combo(select, { tipo, busca, vazio(termo), semItens, icone, itens: () => [{ value, rotulo, slug, grupo, icone, legado, nota, titulo, selo: { texto, alerta }, busca }] })`.
- **Onde mora:** na primeira ferramenta que o usa. Ao precisar de uma segunda, **promova a classe para o runtime**
  (`window.<PFX>`) e o CSS para `.<pfx>-tool .combo*` no CSS compartilhado, com bump de `?v=` em todas as
  ferramentas. Não copie a classe para a segunda ferramenta.

## Testar

- **Prévia local:** um servidor estático no repositório (`node _qa/serve.js` ou equivalente) servindo
  `http://127.0.0.1:<porta>/<slug>/index.html`. O painel de navegador não carrega arquivos relativos em `file://`.
- **Teste de navegador:** `python3 _qa/tests/<slug>.py` (contra a publicada) e `… --local` (página ao vivo com o
  JS e o CSS locais injetados). Use um Python que tenha Playwright instalado. Resultado em `_qa/results/`,
  captura em `_qa/shots/` (ambos no `.gitignore`).
- **Backup antes de editar:** `_qa/originais/<slug>.js`; o original do servidor fica em `_qa/originais-servidor/`.
- **Nunca `pkill`/`killall`** em Chrome ou Playwright: outros agentes testam em paralelo.
- **CI** (em PR e push na branch principal): `node --check` em `*/<pfx>-*.js` e `_assets/*.js`, JSON versionados
  válidos, compilação dos scripts de QA e as baterias de modelo (ex.: um modelo de container de tag manager).

## Publicar (pergunte antes — produção)

Preencha, no seu projeto, um quadro como este (campo `canais.ferramentas_publicacao`):

| Caso | Procedimento |
| --- | --- |
| JS/CSS de uma ou mais ferramentas | backup no servidor (`cp -p <pfx>-<slug>.* <pfx>-<slug>.*.bak-<data>`) → cópia dos arquivos para `$ASSETS_REMOTE_DIR` (scp/rsync/CI) → conferência de hash → troca de `?v=AAAAMMDDa` no widget |
| Atualizar widget HTML | enviar o `widget.html` e aplicá-lo pelo mecanismo do projeto (WP-CLI, API do construtor, conector MCP) guardando o HTML com hash imutável e o histórico para rollback |
| Ferramenta nova (post + widget) | criar o post do tipo de conteúdo das ferramentas (título, slug, meta, imagem destacada) → aplicar o HTML do widget → registrar |
| Sincronizar com agentes de IA (WebMCP) | se o plugin MCP expõe esse passo, rodar a ação de sincronização depois de atualizar o widget, para remapear campos e saídas |
| Limpeza dos dois caches | construtor (CSS gerado) e servidor/página/CDN |

Depois: **verifique no ar exercitando a ferramenta** (container, `data-<pfx>-tool`, resultado real, console limpo) e
**registre** — linha em `URLS-FERRAMENTAS.md`, ficha da página no espelho do site e um relatório datado na raiz do
repositório. Lote: dry-run → 1 → 5–10 → cheio.

## Guard-rails

Ler, construir, testar localmente e rodar teste contra a publicada: livre. **Cópia para o servidor, troca de versão,
comando no CMS, criação de post ou template, flush de cache: pergunte uma vez antes** — produção, aparece no site na
hora. Merge na branch principal e push: só quando pedido. Operação geral do WordPress (posts, mídia, MCP, REST):
[`site-wordpress`](../../site-wordpress/SKILL.md).
