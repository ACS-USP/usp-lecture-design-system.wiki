# Pipeline de Build

`aula-usp build <pasta>` transforma o fonte da aula num HTML autocontido, que abre sem internet, e no PDF. Lê o fonte e escreve só em `<pasta>/dist/`; o fonte nunca é alterado. As sete etapas são da spec 3.3; `build/build.mjs` orquestra as transições entre elas, e nenhum achado nasce ali — todos vêm de `validar()` ou das próprias etapas.

## As sete etapas

| Etapa | O que faz | Onde |
|---|---|---|
| 1 | analisa o HTML e roda as regras estáticas e as de carga que não precisam de navegador | `build/validar.mjs` (`lerERodarEstatica`, `validarCarga`), `build/carregar.mjs` |
| 2 | roda `montar` | `build/embutir.mjs` → `montar/montar.js` |
| 3 | pré-renderiza matemática (KaTeX), código (Shiki), gráficos e diagramas em SVG | `build/embutir.mjs` → `componentes/*.js` |
| 4 | troca a tag do runtime por `aula-usp-motor.js` e embute CSS, fontes (só as famílias do KaTeX que a aula usa), marcas, imagens e scripts de demos; grava `<slug>.html` | `build/embutir.mjs`, `build/fontes-embutidas.mjs`, `build/construir.mjs` |
| 5 | abre o resultado no Chrome headless e roda as regras de composição; captura a imagem estática das demos sem imagem própria | `build/composicao.mjs`, `build/captura.mjs` |
| 6 | chama `AulaUSP.prepararImpressao()` na página e gera o PDF | `build/pdf.mjs` |
| 7 | roda as regras de saída e grava `<slug>.pdf` e `validacao.json` | `build/build.mjs` |

```mermaid
sequenceDiagram
  participant CLI as bin/aula-usp.mjs
  participant B as build/build.mjs
  participant V as build/validar.mjs
  participant C as build/construir.mjs
  participant CH as Chrome (playwright-core)
  participant FS as pasta/dist/
  CLI->>B: build(pasta)
  B->>V: etapa 1 — estáticas + carga
  alt erros
    B->>FS: validacao.json
    B-->>CLI: saída 1
  end
  B->>C: etapas 2–4 — montar, pré-renderizar, embutir
  C->>FS: slug.html (+ regras de saída do HTML)
  alt sem Chrome
    B-->>CLI: aviso, saída 0 se não houver erros
  end
  B->>CH: etapa 5 — composição + captura de demos
  alt erros de composição
    B->>FS: validacao.json (sem PDF)
    B-->>CLI: saída 1
  end
  B->>CH: etapa 6 — prepararImpressao() + page.pdf()
  CH-->>FS: slug.pdf
  B->>B: etapa 7 — saida.pdf-paginas
  B->>FS: validacao.json
  B-->>CLI: 0, ou 1 com erros de saída
```

## Os quatro finais

- **Erro estático ou de carga (etapa 1):** grava só `validacao.json`, saída 1.
- **Erro de composição (etapa 5):** grava `<slug>.html` e `validacao.json`, não gera PDF, saída 1.
- **Erro de saída (etapa 7):** mantém os arquivos gravados, saída 1.
- **Sem Chrome:** grava o HTML, pula as etapas 5 e 6, emite aviso explícito e sai com 0 se não houver erros. `--sem-pdf` pula a etapa 6 por escolha.

## Decisões de projeto

- **O `<slug>`** é o nome da pasta quando o alvo resolve para `index.html`, e o nome do arquivo sem `.html` nos outros casos (`slugDaAula`, em `build/construir.mjs`). A segunda forma existe porque seis decks lado a lado em `especime/` produziam o mesmo nome e se sobrescreviam em silêncio (`tests/integracao/slug.test.mjs`).
- **Regras de saída divididas por artefato.** `saida.referencia-externa`, `saida.tamanho` e `saida.glifo-ausente` falam do HTML e rodam em `construir()`, que tem os bytes; `saida.pdf-paginas` fala do PDF e roda na etapa 7. Rodar as quatro de novo no fim duplicaria achados.
- **A captura regrava o HTML.** Depois da etapa 5, o `<slug>.html` ganha as fotos das demos como `img.estatico` em `data:`; por isso `saida.tamanho` roda de novo sobre ele (`SO_TAMANHO`).
- **Onde a foto é tirada.** No `<slug>.html` construído, onde o próprio motor monta e inicia a demo ao navegar até o slide, exatamente como na sala — e não no fonte aberto com `?folha`, onde nenhuma demo foi iniciada. Espera-se `data-captura-ms` (padrão `CAPTURA_MS_PADRAO = 3000`). O conjunto fotografado é o complemento exato do que `recursos.demo-sem-estatico` acusaria (`demoSemImagem`), e a demo que falha na captura volta a ser acusada pela regra, com o motivo.
- **Fontes de produção.** `estilos/fontes.css` é o `@font-face` de desenvolvimento (URLs relativas a `assets/fontes/`); no build ele é substituído pelo de `build/fontes-embutidas.mjs`, em data URI. Manter os dois fazia o Chrome tentar a última declaração, relativa, que falha fora do repositório.
- **PDF.** `build/pdf.mjs` abre o HTML por `pathToFileURL` (um `#` no nome da pasta cortaria a URL), espera `document.body.dataset.montado`, falha com nome se a montagem não terminou em `sim`, espera `document.fonts.ready`, chama `AulaUSP.prepararImpressao()` explicitamente e gera o PDF com estrutura marcada e marcadores (`tagged` + `outline`); o `pdf-lib` grava os metadados. Uma abertura de Chrome por build, não uma por deck (`abrirChrome`, em `build/composicao.mjs`).

## Saída

```
minha-aula/dist/
  minha-aula.html     # autocontido: runtime do motor, CSS, fontes, marcas e imagens embutidos
  minha-aula.pdf      # um slide por página, com os passos revelados e as demos como imagem
  validacao.json      # todos os achados, de todos os grupos
```

O HTML construído tem limite de `saida.megabytes` = 10 (aviso) e não pode ter referência externa (erro).

## Páginas relacionadas

- [Validador](Validador)
- [CLI e Comandos](CLI-e-Comandos)
- [Runtime, CDN e Pacotes](Runtime-CDN-e-Pacotes)
- [Solução de Problemas](Solucao-de-Problemas)
