# Runtime, CDN e Pacotes

Como o sistema chega a quem escreve e apresenta aulas: o runtime de navegador versionado em `dist/`, publicado no npm como `aula-usp` e servido pelo jsDelivr com integridade conferida, e os pacotes de `pacotes/` que levam o sistema a agentes (claude.ai, ChatGPT, Claude Code, Codex).

## `dist/` — o runtime versionado

`dist/` tem **14 arquivos rastreados no git**, gerados por `aula-usp dist` (`build/bundle.mjs`, esbuild, alvo `chrome120`, minificado):

| Arquivo | Papel |
|---|---|
| `aula-usp.js` | o principal: script clássico com `montar/`, `motor/`, `validador/`, CSS, fontes do sistema, logos, contrato e cobertura embutidos |
| `aula-usp-motor.js` | só interação, para o HTML construído pelo `build` |
| `aula-usp-tex.js` | KaTeX com a sua CSS e as 20 fontes woff2 |
| `aula-usp-codigo.js` | Shiki (primitive + engine JavaScript) |
| `aula-usp-lang-{python,r,sql,javascript,bash,json,latex}.js` | uma gramática por linguagem do contrato |
| `aula-usp-graficos.js` | d3 para `figure.grafico` |
| `aula-usp-diagramas.js` | Graphviz em WebAssembly para `figure.diagrama` |
| `manifesto.json` | versão, bytes e `integrity` (sha384) de cada arquivo |

É a exceção do `.gitignore`, que ignora o `dist/` de cada aula construída e preserva o da raiz (`dist/` seguido de `!/dist/`). **Mexeu no empacotador, nos pontos de entrada (`montar/dist.js`, `motor/dist.js`), em qualquer fonte que entre no pacote ou numa dependência embutida: rode `aula-usp dist` e commite `dist/` junto com a mudança.** Duas guardas em `tests/unit/bundle.test.mjs` comparam o manifesto e os bytes de cada arquivo com o que `empacotar()` acabou de gerar.

## A tag do runtime e o SRI

```html
<script src="https://cdn.jsdelivr.net/npm/aula-usp@1.3.0/dist/aula-usp.js"
        integrity="sha384-…" crossorigin="anonymous"></script>
```

A versão é exata e o hash é o real, escrito por `aula-usp pacotes` em `modelos/`, `especime/` e `exemplos/`. Se o arquivo na CDN mudar, o navegador não o executa.

Os **11 satélites** (tex, código, gráficos, diagramas e as 7 gramáticas) entram por `import()` dinâmico, que não tem onde receber `integrity`. O mecanismo é o **import map**: `montar/dist.js` injeta, antes do primeiro `import()`, um `<script type="importmap">` só com a chave `integrity`, chaveada pela URL resolvida de cada satélite. Os hashes são o `define` `SATELITES_EMBUTIDOS` do empacotador — não declarado em lugar nenhum, de propósito, para que empacotar sem ele lance na carga em vez de entregar uma aula que carrega tudo sem conferir.

```mermaid
flowchart LR
  subgraph bundle["build/bundle.mjs (aula-usp dist)"]
    S1[satélites<br/>11 arquivos] -->|sha384| H[SATELITES_EMBUTIDOS]
    H --> P[aula-usp.js]
    S1 --> MF[manifesto.json]
    P --> MF
  end
  subgraph navegador["Navegador"]
    T[tag com integrity] --> P2[aula-usp.js]
    P2 -->|importmap integrity| IM[(mapa por URL)]
    P2 -->|import dinâmico| SAT[satélite]
    IM -.confere.-> SAT
  end
  MF --> T
```

Duas lições registradas em `AGENTS.md`:

- **O embutido primeiro.** Os satélites são empacotados **antes** de `aula-usp.js`, porque o principal embute o hash deles. Na ordem inversa, `aula-usp dist` sai com 0, sem aviso, e o mapa é injetado vazio — e o SRI de import map **falha aberto e calado** quando não acha chave para a URL pedida. Do mesmo modo, `validador/cobertura.json` é gerado antes de empacotar, porque `aula-usp.js` o embute.
- **Indicador de mão, com limite.** `grep -o 'sha384-' dist/aula-usp.js | wc -l` deve dar **11**. Mas nem isso basta: com o mapa chaveado pelo nome nu em vez da URL resolvida, os indicadores ficam idênticos e os satélites carregam sem conferência. O único lugar onde o mecanismo vivo se separa do morto é `tests/integracao/dist.test.mjs`, com Chrome de verdade.

## Publicação

O pacote do npm leva só o que está em `files` de `package.json`: `bin/`, `build/`, `montar/`, `motor/`, `componentes/`, `validador/`, `avaliador/`, `contrato/`, `tokens/`, `estilos/`, `assets/`, `dist/`, `modelos/`, `exemplos/`, `guia/` e o `README.md` — sem `pacotes/`, `especime/` nem as devDependencies. Do lado do Node, dependências se acham por `import.meta.resolve`, nunca montando `<raiz>/node_modules/…`: instalado por `npx`, o npm iça as dependências para o lado de `aula-usp`. `tests/integracao/instalacao.test.mjs` monta o tarball nesse arranjo.

Depois de publicar, `build/conferir-cdn.mjs` (`conferirCdn({ buscar: fetch })`) confere, arquivo por arquivo, que o que o jsDelivr serve em `/npm/aula-usp@<versão>/dist/` é o que `dist/manifesto.json` registra. O módulo nunca chama `fetch` por conta própria; no teste, `buscar` é um dublê que lê de `dist/`.

| Versão | O que trouxe |
|---|---|
| 1.0.0 | o sistema completo: layouts, componentes, gráficos, diagramas, demos, validador, build com PDF, pacotes |
| 1.0.1 | o canto do vídeo, o logo do CIAAM, metas `disciplina` e `aula` opcionais |
| 1.0.2 | o guia rápido no README (página do npm) |
| 1.1.0 | avaliar: a rubrica e `aula-usp avaliar` |
| 1.2.0 | corrigir: `aula-usp slide` e `validar --slide` |
| 1.3.0 | gerar: `aula-usp roteiro` e a skill de gerar |

## `pacotes/` — o sistema para agentes

Gerados por `aula-usp pacotes` (`build/pacotes.mjs`), 62 arquivos. Nada ali é texto novo: tudo vem de `guia/` (com as fontes de cada pacote em `guia/pacotes/`), `modelos/`, `exemplos/`, `contrato/` e `especime/`. O comando fixa a tag do runtime, gera o guia (`build/guia.mjs`) e monta os pacotes, nessa ordem, conferindo os limites da spec 11.1.

| Pacote | Para | Conteúdo |
|---|---|---|
| `pacotes/claude/projeto/` | Projeto do claude.ai | `instrucoes.md` + `conhecimento/` (guia, modelo, exemplos) |
| `pacotes/gpt/gpt-personalizado/` | GPT personalizado | `instrucoes.txt`, `iniciadores.txt`, `conhecimento/` |
| `pacotes/skill/aula-usp/` | Claude Code e Codex CLI | `SKILL.md`, `references/` (guia), `assets/` (modelo e exemplos), `contrato/`, espécime |
| `pacotes/skill/aula-usp-avaliar/` | Claude Code | julga a aula pela rubrica e escreve `avaliacao.md`, sem editar a aula |
| `pacotes/skill/aula-usp-corrigir/` | Claude Code | corrige um slide com `aula-usp slide`, com foto de antes e depois |
| `pacotes/skill/aula-usp-gerar/` | Claude Code | de artigos, apresentações ou roteiro à aula: escreve o roteiro, para e mostra ao autor, e com o "sim" gera, valida, avalia e corrige |
| `pacotes/repositorio-de-disciplina/` | repositório de uma disciplina | `AGENTS.md` e `CLAUDE.md` (com `@AGENTS.md`) |

Cada pacote é autossuficiente: toda citação entre crases de caminho ou capítulo dentro de um pacote existe dentro dele (`tests/unit/pacotes.test.mjs`). Essa guarda nasceu do aceite do marco 7, em que um agente com só o pacote relatou que os endereços do guia não existiam para ele.

## Páginas relacionadas

- [Pipeline de Build](Pipeline-de-Build)
- [Testes e Artefatos Gerados](Testes-e-Artefatos-Gerados)
- [Componentes](Componentes)
- [Solução de Problemas](Solucao-de-Problemas)
