# ferramentas-html

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Web e WordPress**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Construir, corrigir, testar e publicar ferramentas web embutidas num CMS (calculadoras, geradores, validadores) como widget HTML com JS e CSS próprios servidos à parte: pasta por ferramenta num repositório git, runtime e CSS compartilhados, componentes prontos (select com busca, avisos), classe de conversão no botão, teste de navegador na página no ar, publicação com backup, hash, versão no widget e limpeza dos dois caches.

**Quando usar.** Use para "nova ferramenta", "cria uma calculadora/gerador/validador", "a ferramenta X está quebrada", "publica a ferramenta", "widget HTML", "CSS das ferramentas" ou um slug.

**Quando não usar.** NÃO use para a ficha SEO da página (`redacao-editorial`) nem app com backend.

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Diga o que a ferramenta calcula ou valida e quem a usa.
2. Peça a ferramenta como widget com JS e CSS próprios; ela vem com pasta por ferramenta e testes.
3. Confira acessibilidade, estados vazio e erro, celular e movimento reduzido antes de publicar.

## Exemplo

**Pedido ao agente:**

> Cria uma calculadora de margem de lucro para pequenos lojistas de Luanda, que aceite custo, preço e imposto.

**O que você recebe:**

Widget com campos rotulados, cálculo de margem e markup, validação de entrada, mensagens de erro claras, layout para celular, moeda configurável e uma lista de casos de teste (custo zero, imposto acima de 100%). Passos para publicar no CMS.

## O que vem no repositório

```
SKILL.md
references/
  catalogo-prompts.md
  contexto-do-projeto.md
  interface.md
  piloto-interface.md
  receitas-gsap-web.md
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
| `marca.config_visual` | caminho do `marca.json` (paleta, fontes, logo) |
| `canais.cms` | ex.: WordPress, Webflow, Ghost, Shopify, site estático |
| `canais.cms_conector` | nome do conector MCP ou API do CMS, se houver |
| `canais.ferramentas_repositorio` | ver `references/contexto-do-projeto.md` da skill |
| `canais.ferramentas_prefixo` | ver `references/contexto-do-projeto.md` da skill |
| `canais.ferramentas_publicacao` | ver `references/contexto-do-projeto.md` da skill |
| `canais.cms_caches` | ver `references/contexto-do-projeto.md` da skill |
| `dados.tag_manager` | ex.: Google Tag Manager, server-side |
| `mercado.idioma` | ex.: pt-BR, pt-PT, es-MX, en-US |
| `mercado.jurisdicao_privacidade` | ex.: LGPD, GDPR, CCPA/CPRA, nenhuma específica |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

| Variável | Obrigatória | Segredo | Para que serve | Como preencher |
| --- | --- | --- | --- | --- |
| `ASSETS_REMOTE_DIR` | não | não | pasta de assets no servidor | publicar Ex.: `wp-content/uploads/ferramentas/`. |
| `FERRAMENTAS_PREFIXO` | sim | não | prefixo curto de arquivos, classe e runtime | padrão sugerido ft Ex.: `ex`. |
| `FERRAMENTAS_REPO` | sim | não | raiz do repositório das ferramentas | sem padrão Ex.: `~/projetos/ferramentas-html`. |
| `SITE_URL` | sim | não | domínio | sem padrão Ex.: `https://exemplo.com`. |
| `WP_PATH` | não | não | pasta WordPress | publicar Ex.: `~/public_html`. |
| `WP_SSH_HOST` | não | não | alias SSH | publicar Ex.: `meusite-prod`. |

## Identidade visual (`marca.json`)

Os scripts e modelos visuais leem cores, fontes e logo do `marca.json` (caminho em `MARCA_CONFIG`; padrão
`marca.json` na raiz do projeto). Sem ele, usam uma paleta neutra e avisam. Partida: `marca.exemplo.json`
deste repositório. Para criar a identidade do zero, use a skill
[`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca).

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-ferramentas-html
cd skill-ferramentas-html
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Em terminal interativo, o `instalar.sh` pergunta cada variável do `.env.example` e grava em
`~/.config/skills/skills.env` (permissão 600); as chaves de API que os scripts sabem ler do Keychain do macOS
podem ir para lá. Para carregar as variáveis em todo terminal:

```bash
echo '[ -f "$HOME/.config/skills/skills.env" ] && source "$HOME/.config/skills/skills.env"' >> ~/.zshrc
```

Prefere à mão? `cp .env.example .env`, preencha e rode `set -a; source .env; set +a` antes dos scripts.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `ferramentas-html` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`componentes-visuais-layout`](https://github.com/clubmartech/skill-componentes-visuais-layout)
- [`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca)
- [`infra-web`](https://github.com/clubmartech/skill-infra-web)
- [`padrao-de-utm`](https://github.com/clubmartech/skill-padrao-de-utm)
- [`plugin-mcp-wordpress`](https://github.com/clubmartech/skill-plugin-mcp-wordpress)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`seo-e-geo`](https://github.com/clubmartech/skill-seo-e-geo)
- [`site-wordpress`](https://github.com/clubmartech/skill-site-wordpress)
- [`threejs-componentes`](https://github.com/clubmartech/skill-threejs-componentes)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
