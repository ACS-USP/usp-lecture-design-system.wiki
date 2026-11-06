# Contrato e Tokens

Os dois arquivos de dados que definem o que uma aula pode conter (`contrato/contrato.json`) e com que cores, fontes e medidas ela é desenhada (`tokens/aula-usp.tokens.json`). O código de `montar/`, `validador/` e `componentes/` lê esses arquivos; não repete o que está neles.

## `contrato/contrato.json`

Versão `1`. Chaves de topo:

| Chave | O que guarda |
|---|---|
| `idiomas` | idiomas aceitos no `lang` do documento: `pt-BR` e `en` |
| `metadados` | as seis metas do `<head>`, com tipo e máximo |
| `blocosDeCorpo` / `blocosDeCorpoFase2` | os blocos que um corpo de slide aceita (`p`, `ul`, `ol.passos`, `aside.destaque`, `aside.quadro`, `aside.alerta`, `div.exercicio`, `table`, `pre`, `figure`, `tex-destaque`; fase 2: `figure.grafico`, `figure.diagrama`) |
| `sempreOpcional` | o que é aceito em qualquer layout: `aside.notas` |
| `layouts` | os 7 layouts: `capa`, `abertura`, `conteudo`, `afirmacao`, `figura`, `demo`, `encerramento`, cada um com a sequência de filhos que admite |
| `filhos` | regras de filhos por elemento |
| `grades` | as grades de colunas e quantas colunas cada uma tem: `12`, `6-6`, `8-4`, `4-8`, `4-4-4` |
| `limites` | 34 chaves numéricas (caracteres, palavras, itens, linhas, megabytes) |
| `papeis` | papéis tipográficos: `precedencia`, `leitura`, `codigo`, `legenda`, `rotulo`, `excecoes` |
| `classesDoSistema` | classes que só o sistema escreve (o autor não pode usá-las) |
| `html` / `svg` / `proibidos` | vocabulário de elementos, classes e atributos permitidos e o que é proibido |
| `tex` | o subconjunto de TeX aceito |
| `linguagens` | as 7 linguagens de código: `python`, `r`, `sql`, `javascript`, `bash`, `json`, `latex` |
| `regras` | as 65 regras, cada uma com `severidade`, `grupo`, `fase` e `acao` |

### Metas do `<head>`

| Meta | Obrigatória | Tipo |
|---|---|---|
| `unidade` | sim | chave de `assets/marcas/unidades.json` (`ime`, `ifusp`, `acs`, `ciaam`) |
| `data` | sim | data ISO |
| `professor` | sim | texto, até 40 caracteres |
| `disciplina` | não (desde 1.0.1) | texto, até 60 caracteres |
| `aula` | não (desde 1.0.1) | texto, até 12 caracteres |
| `video` | não, fase 2 | único valor `canto` |

### Limites (amostra)

| Chave | Valor |
|---|---|
| `titulo.caracteresPorSegmento` | 50 |
| `capa.h1.caracteresPorSegmento` | 23 |
| `corpo.palavras` | 90 |
| `coluna.palavras` | 60 |
| `lista.itens` | 5 |
| `codigo.linhas` / `codigo.colunas` | 16 / 64 |
| `tabela.linhasDeDados` / `tabela.colunas` | 8 / 6 |
| `diagrama.nos` | 15 |
| `grafico.series` | 3 |
| `blocos.maxFileira` | 8 (máximo de aberturas por aula) |
| `saida.megabytes` | 10 |

As regras de limite leem `contrato.limites[chave]` e só sabem contar. Um número mágico no código que já existe no contrato é defeito.

### Regras por grupo e fase

| Grupo | Regras |
|---|---|
| `estatica` | 48 |
| `carga` | 7 |
| `composicao` | 6 |
| `saida` | 4 |
| **Total** | **65** (60 de fase 1, 5 de fase 2) |

As cinco de fase 2 são `recursos.grafico`, `recursos.csv`, `recursos.dot`, `recursos.diagrama-grande` e `composicao.canto-video`. A fase de uma aula é decidida por presença: `faseDaAula` (`validador/validar.js`) procura qualquer marca de fase 2 derivada do próprio contrato (`seletoresDeFase2`), sem lista em código. O comportamento de cada grupo está em [Validador](Validador).

### Guardas

- `tests/unit/contrato.test.mjs` confere o contrato contra a spec: cores, tipografia, grid, limites, severidade, grupo e fase de cada regra, e a lista de linguagens valor a valor.
- `tests/unit/validador.test.mjs` confere o contrato contra o código, um registro por grupo, sem escrever nenhum nome de grupo nem número de regras no teste.

## `tokens/aula-usp.tokens.json`

Fonte única dos tokens, no formato DTCG. `npm run tokens` (`build/tokens.mjs`) gera `estilos/tokens.css` e `tokens/tokens.js`, ambos com o cabeçalho "Gerado por build/tokens.mjs … Não editar à mão." e guardados por `tests/unit/tokens.test.mjs`.

| Grupo | Conteúdo |
|---|---|
| `cor` | `papel` `#FFFFFF`, `tinta` `#0A0A0A`, `cinza` `#666666`, `linha` `#D9D9D9`, `azul` `#1094AB` (o sinal da USP), `amarelo` `#FCB421` |
| `fonte` | `sans` Geist, `mono` Geist Mono |
| `palco` | 1280 × 720 px, margem 64, coluna 74, calha 24, largura útil 1152 |
| `minimo` | tamanhos mínimos no palco: leitura 24, código 20, legenda 18, rótulo 14 px |
| `video` | o canto do vídeo: 3 colunas da direita, proporção 0,5625 (16:9), `aberturaTopoMin` 312 px |
| `tipo`, `zona`, `espaco`, `regua`, `contraste`, `mapa`, `marca` | escala tipográfica, zonas do slide, espaçamentos, réguas, contraste, mapa de blocos e faixa de marca |

`componentes/graficos.js` e `componentes/diagramas.js` importam `tokens/tokens.js` para pintar séries, eixos e nós com as mesmas cores do CSS. `npm run mplstyle` gera `assets/aula-usp.mplstyle` com as três cores do ciclo (`tinta`, `azul`, `cinza`) para quem faz figuras em matplotlib.

### O canto do vídeo

Com `<meta name="video" content="canto">`, o canto inferior direito, 334 × 188 px no palco de 1280 × 720 (de x = 946 a 1280 e de y = 532 a 720), fica reservado para a câmera do ministrante sobreposta no OBS, Zoom ou Meet. O rodapé e os logos terminam antes dele, a abertura sobe e figuras e demos perdem a faixa da direita; `composicao.canto-video` acusa todo bloco que entrar ali, com quantos pixels entrou.

## Logos (`assets/marcas/`)

A capa e o encerramento trazem a assinatura da USP e um segundo logo, escolhido pela meta `unidade`. `assets/marcas/unidades.json` registra `nome`, `arquivo`, `integraUSP`, `altura`, `protecao` e `alturaMinima` de cada um. Todos são pretos, exceto o do CIAAM (`ciaam-azul.png`), exceção nomeada na spec 4.5. Acrescentar um logo exige também o `import` em `montar/dist.js` (que embute as marcas no runtime), a lista de `tests/unit/marcas.test.mjs`, regerar `dist/` e `pacotes/` e publicar uma versão nova.

## Páginas relacionadas

- [Validador](Validador)
- [Montagem e Motor](Montagem-e-Motor)
- [Componentes](Componentes)
