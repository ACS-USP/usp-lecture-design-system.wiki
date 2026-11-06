# Validador

O validador diz se uma aula **está certa**: roda as 65 regras de `contrato/contrato.json` sobre a aula e devolve achados em ordem estável, com o slide, a regra e o que fazer. O mesmo código (`validador/validar.js` e `validador/regras/*.js`) roda no painel dentro da aula (tecla V) e no terminal (`aula-usp validar`), porque só usa API padrão do DOM; no Node, `build/validar.mjs` é o único lugar com `node:fs` e `linkedom`.

## Os quatro grupos

| Grupo | Sobre o quê | Quando | Regras | Registro |
|---|---|---|---|---|
| `estatica` | o fonte do autor | antes de montar | 48 | `REGRAS_ESTATICAS` = `estrutura`, `conteudo`, `vocabulario`, `limites`, `recursos` |
| `carga` | o fonte, depois de bibliotecas, imagens, scripts, CSV e DOT carregarem | depois do `load` | 7 | `REGRAS_DE_CARGA` (`regras/carga.js`) |
| `composicao` | o documento montado e renderizado | no Chrome, **antes** de o motor iniciar | 6 | `REGRAS_DE_COMPOSICAO` (`regras/composicao.js`) |
| `saida` | o HTML e o PDF finais | dentro do `build`, sobre `<pasta>/dist/` | 4 | `REGRAS_DE_SAIDA` (`regras/saida.js`) |

A ordem do registro estático é a ordem das mensagens dentro de um slide: estrutura, conteúdo, vocabulário, limites, recursos.

### Regras por família

| Família | Exemplos |
|---|---|
| `estrutura.*` (13) | `primeiro-slide`, `ultimo-slide`, `layout`, `metadados`, `colunas`, `blocos`, `id-duplicado`, `passos-mistos`, `notas-ausentes` (aviso) |
| `vocabulario.*` (8) | `elemento`, `classe`, `atributo`, `style`, `script`, `cor-svg`, `amarelo-svg`, `azul-svg` |
| `limites.*` (20) | `titulo`, `segmentos-titulo`, `pergunta`, `lide`, `palavras-corpo`, `itens`, `codigo-linhas`, `tabela`, `metadado` |
| `matematica.*` (4) | `comando-proibido`, `simbolo-fora-do-tex`, `cifrao-suspeito` (aviso), `tex-invalido` (carga) |
| `recursos.*` (10) | `imagem-externa` (aviso), `alt`, `linguagem`, `grafico`, `imagem`, `demo-sem-registro`, `demo-sem-estatico`, `csv`, `dot`, `diagrama-grande` |
| `composicao.*` (6) | `transbordo`, `linhas-titulo`, `tamanho-minimo`, `azul-pequeno`, `texto-no-amarelo`, `canto-video` |
| `saida.*` (4) | `referencia-externa`, `tamanho` (aviso), `glifo-ausente`, `pdf-paginas` |

O prefixo é o nome da regra, não o grupo do contrato: as regras de carga se chamam `recursos.*` e `matematica.*`.

## Saída

```
AVISO · slide 3 #uma-ideia · estrutura.notas-ausentes · slide de layout "conteudo" sem notas do apresentador. Acrescente <aside class="notas"> com o que dizer neste slide.
ERRO · slide 3 #uma-ideia · limites.titulo · título com 80 caracteres num segmento (máx. 50). Corte o título ou divida o conteúdo em dois slides.
    Um título que é longo demais para caber em uma linha só do slide e segue adiante
Validador Aula USP: 1 erro, 1 aviso
```

O texto depois da regra é a `acao` do contrato. `--json` devolve a mesma lista como objetos, para um agente. Códigos de saída: 0 sem erros (avisos permitidos), 1 com erros, 2 com falha de ambiente.

## Os dois eixos do contexto

Toda regra recebe, pelo contexto de `validar()`:

- **`fase`**: decidida por `faseDaAula`, pela presença de qualquer marca de fase 2 do contrato (`seletoresDeFase2`, derivada do contrato, sem lista em código; as metas de fase 2, como `video`, são procuradas só no `<head>`). Uma aula que valida limpo na fase 1 nunca casa um desses seletores. Quem roda a composição tem de passar a fase: `build/composicao.mjs` a calcula na página, como `montar/entrada.js`. Até a 1.0.1 a CLI rodava a composição em fase 1 fixa, e `composicao.canto-video` teria ficado muda no terminal.
- **`modo`**: `'navegador'` (padrão) ou `'build'`. Hoje só `recursos.demo-sem-estatico` lê o modo: ela se cala no build porque `build/captura.mjs` fotografa exatamente as demos que ela acusaria. As duas pontas chamam `demoSemImagem` (`validador/regras/carga.js`); a foto que falha volta à regra por `falhasDeCaptura` (`build/build.mjs`, depois da etapa 5). Calar uma regra no build só vale enquanto quem a substitui falha alto.

## Peças auxiliares

- `validador/sequencia.js`: o casador que confere se os blocos de um slide formam uma sequência que o layout aceita. É também o que `aula-usp roteiro` usa para saber se um bloco cabe num layout, sem lista própria.
- `validador/cobertura.js` + `validador/cobertura.json` (gerado por `aula-usp dist`): os glifos cobertos pelas fontes, para `matematica.simbolo-fora-do-tex` e `saida.glifo-ausente`.
- `build/carregar.mjs`: o grupo de carga no Node (KaTeX, disco, scripts, Graphviz).
- `build/composicao.mjs`: sobe o servidor, abre a aula com `?folha` no Chrome e roda o grupo dentro da página, o único lugar onde geometria e cor existem. Sem Chrome, devolve `null` e a CLI avisa.
- `build/validar.mjs`: normaliza para minúsculas o nome dos atributos (e a grafia canônica dentro de SVG, como `viewBox`), como um navegador faz; o `linkedom` preserva a grafia do autor, e `<div Class="colunas">` deixaria de casar com `div.colunas`.

## `--slide`

`aula-usp validar <pasta> --slide <id|n>` valida a aula inteira, imprime só os achados daquele slide e uma linha "N achados em outros slides e M da aula, fora deste relatório", e sai com 1 só se houver erro nele. O alvo é resolvido por `resolverAlvo` (`build/secoes.mjs`), a mesma função de `aula-usp slide`: um id que existe ganha de um número.

## Acrescentar ou mudar uma regra

1. A entrada em `contrato.regras` — `severidade`, `grupo`, `fase`, `acao` — e o número em `contrato.limites`, se houver.
2. A implementação em `validador/regras/<grupo>.js`, registrada em `validador/regras/index.js`.
3. Para regra **estática**, um par `bom.html` / `ruim.html` em `tests/fixtures/validador/<nome-da-regra>/`. `tests/unit/validador.test.mjs` gera um teste por pasta e exige que toda estática implementada tenha a sua (hoje 61 pastas).
4. Carga, composição e saída não se provam por fixture de `linkedom`: as de carga precisam de recursos de verdade, as de composição só existem no Chrome (`tests/integracao/composicao.test.mjs`), e as `saida.*` medem o artefato construído.

Mudou o validador? Ele entra em `dist/aula-usp.js`: rode `aula-usp dist` e commite `dist/` junto (ver [Testes e Artefatos Gerados](Testes-e-Artefatos-Gerados)).

## Páginas relacionadas

- [Contrato e Tokens](Contrato-e-Tokens)
- [Avaliador e Rubrica](Avaliador-e-Rubrica)
- [Pipeline de Build](Pipeline-de-Build)
- [Testes e Artefatos Gerados](Testes-e-Artefatos-Gerados)
