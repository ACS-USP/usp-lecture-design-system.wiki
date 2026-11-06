# Componentes

Os renderizadores de `componentes/`: matemática, código, gráficos, CSV, diagramas e controles de demo. Todos seguem a mesma forma — só API padrão do DOM, e a biblioteca pesada chega **por parâmetro** — para que o mesmo módulo rode no navegador (modo navegador e `servir`) e no Node (o `build` pré-renderiza sobre o `linkedom`, em `build/embutir.mjs`). No navegador, cada biblioteca vem num satélite próprio de `dist/`, carregado só quando a aula precisa dele.

## Visão geral

| Módulo | O autor escreve | Biblioteca | Satélite de `dist/` | Fase |
|---|---|---|---|---|
| `tex.js` | `\( … \)` e `\[ … \]` no texto | KaTeX 0.18.7 | `aula-usp-tex.js` | 1 |
| `codigo.js` | `<pre data-lang="python">` | Shiki 4.4.3 (`@shikijs/primitive`, engine JavaScript) | `aula-usp-codigo.js` + uma gramática `aula-usp-lang-<linguagem>.js` | 1 |
| `graficos.js` | `figure.grafico` com especificação JSON | `d3-scale`, `d3-shape`, `d3-array` | `aula-usp-graficos.js` | 2 |
| `csv.js` | campo `dados` do gráfico apontando um `.csv` | nenhuma | (dentro do principal) | 2 |
| `diagramas.js` | `figure.diagrama` com DOT | `@hpcc-js/wasm-graphviz` | `aula-usp-diagramas.js` | 2 |
| `controles.js` | nada: a demo cria os controles | nenhuma | (dentro do principal) | 2 |

## Matemática — `componentes/tex.js`

Acha `\(` `\)` (inline) e `\[` `\]` (destaque) no texto e troca cada trecho pelo HTML do KaTeX. Nunca procura TeX dentro de `pre, code, script, style, textarea, svg` nem no que já foi renderizado (`[data-tex]`). Detalhes de projeto:

- `COR_DE_ERRO = '#010203'`: o KaTeX pinta com `errorColor` o que o `trust` recusa (`\href`, `\includegraphics`…); uma cor que ninguém escreve permite transformar esse texto num erro de validação (`matematica.tex-invalido`).
- A macro `\passo{n}{…}` vira `\htmlData{passo=n}{…}`, para revelar partes de uma fórmula passo a passo com a mesma regra de `motor/passos.js`.
- A CSS do KaTeX, com as 20 fontes woff2 como data URI, vem dentro de `aula-usp-tex.js`, não do principal: uma aula sem matemática não paga por ela. No build, `build/fontes-embutidas.mjs` embute só as famílias do KaTeX que a aula usa.
- `validador/cobertura.json` (gerado) lista os glifos cobertos pelas fontes, e `matematica.simbolo-fora-do-tex` acusa símbolo matemático digitado fora do TeX.

## Código — `componentes/codigo.js`

Troca o texto de cada `pre[data-lang]` por linhas com palavras-chave e comentários marcados. O tema `TEMA` é monocromático e gerado dos tokens: tinta no texto, cinza nos comentários, negrito nas palavras-chave. As 7 linguagens vêm de `contrato.linguagens` (`python`, `r`, `sql`, `javascript`, `bash`, `json`, `latex`), e cada uma tem a sua gramática como satélite, para que uma aula de Python não baixe a de SQL. Limites: `codigo.linhas` 16 e `codigo.colunas` 64; o código começa na primeira coluna do arquivo.

## Gráficos — `componentes/graficos.js`

A especificação JSON de `figure.grafico` vira SVG desenhado aqui, com as cores dos tokens. Tipos (`TIPOS_DE_GRAFICO`): `linha`, `barras`, `dispersao` e `histograma`. Regras da spec 7.2 aplicadas no código:

- marcas e rótulos em Geist Mono 14 (`tokens.minimo.rotulo`), eixos de 2 px em tinta;
- uma série sai em tinta; com duas ou três, a de foco (campo `foco`, ou a última de `y`) sai em azul, e as outras em tinta e cinza tracejada (`coresDasSeries`), com rótulo na ponta da linha em vez de legenda;
- no máximo `grafico.series` = 3 séries; `recursos.grafico` recusa antes de desenhar um `foco` fora de `y`, um `tipo` desconhecido ou séries demais.

Os dados vêm inline ou de um CSV (`componentes/csv.js`). O leitor é propositalmente pequeno: cabeçalho na primeira linha, vírgula como separador, colunas inteiramente numéricas saem como números; campo entre aspas e vírgula decimal **não** são tratados. O mesmo módulo lê o CSV no build (disco) e no navegador (`fetch`). Dentro de um artifact do Claude, arquivos relativos não existem: o gráfico precisa dos dados inline, e um CSV que não carrega vira `recursos.csv` no painel.

## Diagramas — `componentes/diagramas.js`

"O layout é do Graphviz; o estilo é imposto depois" (spec 7.2). O Graphviz em WebAssembly entrega só a geometria, pela saída `json`; o SVG é escrito do zero aqui, com texto Geist 20 px, contornos e setas de 2 px e as cores dos tokens. O SVG que o próprio Graphviz escreveria não entra: traria `<title>`, comentários, ids que colidiriam entre diagramas e com os do autor, Times e preto. O padrão é `rankdir=LR`, porque o palco é 16:9; um `rankdir` escrito pelo autor vence. As únicas classes que o autor escreve no DOT são `foco` (nó) e `ativo` (aresta) — `CLASSES_DO_DOT`; qualquer outra é erro de `recursos.dot`. Mais de `diagrama.nos` = 15 nós é `recursos.diagrama-grande`.

## Demos e controles

Uma demo é uma `div.demo[data-demo="nome"]` no slide `demo` e um registro em script do autor:

```html
<div class="demo" data-demo="soma" data-opcoes='{"passo": 3}' data-captura-ms="500"></div>
<script>AulaUSP.demo('soma', { montar(raiz, opcoes) { … }, iniciar() { … }, parar() { … } });</script>
```

O ciclo de vida (`montar`, `iniciar`, `parar`), preso à navegação, é de `motor/demos.js`. `componentes/controles.js` oferece às demos `AulaUSP.controles` — botão, controle deslizante e leitura formatada no idioma da aula — com as classes que o CSS desenha (`controle`, `leitura`, `ativo`, em `contrato.classesDoSistema`). O que a demo cria dentro da sua `div.demo` fica fora do contrato de vocabulário.

No PDF, a demo sai como imagem, nesta ordem de preferência: a `img.estatico` escrita pelo autor; o resultado de `capturar()`, se o registro o definir; ou a foto que o build tira depois de `iniciar()` e de `data-captura-ms` (padrão `CAPTURA_MS_PADRAO = 3000` ms, em `build/captura.mjs`). Ver [Pipeline de Build](Pipeline-de-Build).

## Páginas relacionadas

- [Montagem e Motor](Montagem-e-Motor)
- [Runtime, CDN e Pacotes](Runtime-CDN-e-Pacotes)
- [Validador](Validador)
