# Visão Geral da Arquitetura

Como as peças do Aula USP se encaixam: os dois modos de execução, a fronteira entre código de navegador e código de Node, e o caminho de uma aula do fonte do autor até o slide projetado ou o PDF. A autoridade sobre tudo isto é a spec `docs/superpowers/specs/2026-09-14-aula-usp-design.md` (seções 3.1 a 3.5); a de avaliar, corrigir e gerar é `docs/superpowers/specs/2026-09-28-aula-usp-skills-design.md`.

```mermaid
flowchart LR
  subgraph Autor
    A["index.html<br/>sections + metas"]
    R["roteiro.md"]
  end
  subgraph Navegador["Lado do navegador (sem node:)"]
    M["montar/"]
    MO["motor/"]
    C["componentes/"]
    V["validador/"]
    AV["avaliador/"]
  end
  subgraph Dados
    CT["contrato/contrato.json"]
    TK["tokens/aula-usp.tokens.json"]
    RB["avaliador/rubrica.json"]
  end
  subgraph Node["Lado do Node"]
    CLI["bin/aula-usp.mjs"]
    B["build/"]
  end
  subgraph Saidas["Saídas"]
    D["dist/ runtime<br/>14 arquivos"]
    HTML["&lt;pasta&gt;/dist/&lt;slug&gt;.html"]
    PDF["&lt;pasta&gt;/dist/&lt;slug&gt;.pdf"]
    P["pacotes/"]
  end
  CDN[("jsDelivr<br/>aula-usp@versão")]
  R -->|aula-usp roteiro| A
  A -->|tag do runtime| CDN --> M
  CT --> V
  CT --> M
  TK --> M
  RB --> AV
  M --> C --> MO
  V --> MO
  CLI --> B
  B -->|linkedom| M
  B -->|linkedom| V
  B -->|esbuild| D --> CDN
  B -->|Chrome| HTML --> PDF
  B --> P
```

## Princípios de design na implementação atual

1. **Uma aula é um arquivo HTML.** Sem framework e sem passo de build para abrir: a tag do runtime no `<head>` basta. Quem não roda nada (chat na web, Projeto do claude.ai, GPT personalizado) usa o modo navegador; quem tem terminal usa a CLI.
2. **Vocabulário fechado.** O validador recusa elemento, classe ou atributo fora do contrato, e recusa `style` inline. É o que mantém a aula consistente quando quem escreve é um modelo de linguagem.
3. **O contrato é dado, não código.** Limites, regras, layouts e vocabulário vivem em `contrato/contrato.json`; o código só os executa. Mudar um limite é editar um número em JSON (ver [Contrato e Tokens](Contrato-e-Tokens)).
4. **A mesma regra roda nos dois lados.** `montar/`, `motor/`, `componentes/`, `validador/` e `avaliador/` não importam nada de `node:`; usam só a API padrão do DOM. No navegador o DOM é o real; no Node, o do `linkedom`. É o que permite o painel do validador dentro da aula e o `aula-usp validar` no terminal darem os mesmos achados.
5. **Dependências chegam por parâmetro.** KaTeX, Shiki, d3 e Graphviz são passados aos módulos de `componentes/` por quem chama (o runtime no navegador, `build/embutir.mjs` no Node), em vez de importados por eles.
6. **Falta de Chrome não é falha na CLI.** `validar` e `build` pulam composição e PDF, avisam no stderr e terminam com 0 se não houver erros (spec 8.1). Os testes de integração não têm essa tolerância.
7. **Cada aula fica presa à versão do runtime.** A tag aponta para `aula-usp@<versão exata>` com `integrity`; atualizar é trocar a tag. Se o arquivo na CDN mudar, o navegador não o executa.
8. **Todo recurso vai dentro dos scripts.** Os artifacts do Claude só carregam scripts de CDNs permitidas (jsDelivr, em `/npm/`) e bloqueiam folhas de estilo externas; por isso CSS, fontes, logos, contrato e cobertura são embutidos em `dist/aula-usp.js` (spec 3.2).

## Fronteiras dos módulos

- `montar/`: `montar.js` (seções viram slides, com ids, área e cromo), `cromo.js` (cabeçalho, rodapé, faixa de marca), `blocos.js`, `corpo.js`, `metadados.js`; entradas `entrada.js` (desenvolvimento), `carregador.js` e `navegador.js` (modo `servir`) e `dist.js` (pacote); `roteiro.js` (parser e gerador do roteiro, fora do `dist/`)
- `motor/`: `motor.js` (palco 1280 × 720, um slide por vez), `navegacao.js`, `passos.js`, `paineis.js`, `apresentador.js`, `sincronia.js`, `demos.js`, `impressao.js`, `rotulos.js`, `copias.js`, `dom.js`; `dist.js` é a entrada de `aula-usp-motor.js`
- `componentes/`: `tex.js`, `codigo.js`, `graficos.js`, `csv.js`, `diagramas.js`, `controles.js`
- `validador/`: `validar.js`, `sequencia.js` (casador de sequências de blocos), `cobertura.js`, `regras/*.js` por grupo
- `avaliador/`: `avaliar.js`, `criterios/slide.js`, `criterios/aula.js`, `rubrica.json`
- `bin/aula-usp.mjs`: CLI; carrega cada módulo de `build/` por `import()` dentro do comando, para que uma dependência ausente vire falha de ambiente (saída 2), não stack trace
- `build/`: `servir.mjs`, `validar.mjs`, `carregar.mjs`, `composicao.mjs`, `build.mjs`, `construir.mjs`, `embutir.mjs`, `fontes-embutidas.mjs`, `captura.mjs`, `pdf.mjs`, `bundle.mjs`, `cobertura.mjs`, `secoes.mjs`, `roteiro.mjs`, `avaliar.mjs`, `guia.mjs`, `pacotes.mjs`, `conferir-cdn.mjs` e os geradores `tokens.mjs`, `fontes.mjs`, `fontes-css.mjs`, `marcas.mjs`, `mplstyle.mjs`

Não há teste que varra imports: a fronteira se mantém à mão. Quem se vê precisando de `node:` num dos cinco diretórios de navegador quer, na verdade, receber o dado já lido por parâmetro — é assim que o validador recebe o contrato, as unidades e a cobertura.

## Os dois modos

| | Modo navegador | Modo build |
|---|---|---|
| Quem usa | chat na web, Projetos, GPTs, autor abrindo o arquivo | autor e agentes com terminal |
| Entrada | tag `dist/aula-usp.js` da CDN, ou `aula-usp servir` | `aula-usp build <pasta>` |
| Validação | estática, carga e composição no painel (tecla V) | estática, carga, composição e saída no terminal |
| Saída | a própria página | `<pasta>/dist/<slug>.html` autocontido, `<slug>.pdf`, `validacao.json` |
| Rede | precisa de internet para o runtime | o HTML construído abre offline |

## Fluxo típico: abrir uma aula no navegador

```mermaid
sequenceDiagram
  participant N as Navegador
  participant R as dist/aula-usp.js
  participant S as Satélites (CDN)
  participant V as validador/
  participant M as montar/ + componentes/
  participant MO as motor/
  N->>R: executa a tag do <head> (com integrity)
  R->>N: esconde o body, cria AulaUSP.demo, injeta import map de integrity
  N->>R: DOMContentLoaded
  R->>R: guarda cópia do fonte
  R->>V: regras estáticas sobre o fonte
  R->>M: injeta CSS e fontes, roda montar
  alt aula tem \( ou \[, pre[data-lang], figure.grafico, figure.diagrama
    R->>S: import() de aula-usp-tex/codigo/graficos/diagramas.js
    S-->>M: KaTeX, Shiki, d3, Graphviz
  end
  M->>V: regras de carga e de composição (antes do motor)
  V-->>N: painel do validador abre se houver erro
  R->>MO: iniciarMotor
```

A ordem do último passo não é detalhe: a composição mede o documento montado **antes** de o motor iniciar, porque depois disso todo slide que não é o atual mede 0 × 0 e o transbordo deixa de existir para o validador.

## Páginas relacionadas

- [Montagem e Motor](Montagem-e-Motor)
- [Validador](Validador)
- [Pipeline de Build](Pipeline-de-Build)
- [Runtime, CDN e Pacotes](Runtime-CDN-e-Pacotes)
