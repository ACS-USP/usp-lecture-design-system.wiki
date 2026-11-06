# Avaliador e Rubrica

Validar diz se a aula **está certa**; avaliar diz se ela **está boa**. O avaliador (desde a 1.1.0) aconselha sobre a qualidade de uma aula já válida, pela rubrica de `avaliador/rubrica.json`. A spec é `docs/superpowers/specs/2026-09-28-aula-usp-skills-design.md`, seções 3 e 4.

## Fontes da rubrica

- **N1 a N10**: as dez regras de K. M. Naegle, "Ten simple rules for effective presentation slides" (*PLOS Comput Biol*, 2021).
- **U**: as recomendações de design de apresentação da UC San Diego.

Quando as duas discordam, Naegle decide o alerta, e a UCSD, mais estrita, só dá conselho.

## A rubrica é dado

`avaliador/rubrica.json` está para o avaliador como o contrato está para o validador: os 17 critérios, com `fonte`, `tipo`, `alcance`, nível máximo, limiares, listas e a `acao` de cada medido ou a `pergunta` de cada julgado. `avaliador/criterios/` só sabe contar; nenhum limiar mora no código.

### Os 9 critérios medidos (`aula-usp avaliar`)

| Critério | Fonte | Alcance | Nível | O que acusa |
|---|---|---|---|---|
| `titulo-rotulo` | N3 | slide | alerta | título que é rótulo ("Resultados", "Introdução") e não afirma a conclusão |
| `elementos` | N7 | slide | alerta | blocos demais no slide |
| `so-texto` | N6, U | aula | alerta | mais da metade dos slides de conteúdo, figura e demo sem figura, gráfico, diagrama, demo, fórmula ou código |
| `tempo` | N2 | aula | alerta | com `--minutos N`, mais slides do que cabem a cerca de 1 minuto cada |
| `palavras-slide` | N4, N7 | slide | conselho | palavras demais no corpo |
| `itens` | U | slide | conselho | lista longa |
| `revelacao` | U | slide | conselho | lista longa sem revelação passo a passo |
| `paineis` | N6 | slide | conselho | mais de uma figura no slide |
| `credito` | N5 | slide | conselho | imagem ou gráfico com dados sem linha de fonte nem legenda que diga a origem |

Os limiares de cada um estão em `avaliador/rubrica.json`; o `README.md` e o capítulo 80 do guia os citam, e uma guarda de `tests/unit/guia.test.mjs` exige que o guia traga cada critério com os números da rubrica.

### Os 8 critérios julgados (skill `aula-usp-avaliar`)

`uma-ideia` (N1), `titulo-conclusao` (N3), `essencial` (N4), `grafico-eficaz` (N6), `distraido` (N8), `redundancia` (U), `decorativa` (U) e `fluxo` (N9). Não há código para eles: a skill olha as fotos de cada slide produzidas por `aula-usp avaliar --fotos <dir>` e responde à `pergunta` de cada critério.

## Implementação

- `avaliador/avaliar.js`: `avaliar()`, o registro `CRITERIOS` e `indiceDoAlvo`. Um critério medido da rubrica sem implementação faz `avaliar()` estourar, em vez de pulá-lo calado.
- `avaliador/criterios/slide.js` e `avaliador/criterios/aula.js`: os critérios por alcance.
- `build/avaliar.mjs`: a cola de Node — lê a aula como `validar` lê, recusa avaliar se houver erro estático ("valide primeiro", saída 0), roda os medidos e, com `--fotos`, abre o Chrome e grava um PNG de `LARGURA_DA_FOTO = 1280` × `ALTURA_DA_FOTO = 720` por slide, com os passos revelados, e um `indice.json`.

`avaliador/` fica do lado do navegador (nenhum `node:`), mesmo sem estar em painel nenhum ainda: é o que deixa o caminho aberto para um. Por isso `indiceDoAlvo` repete a regra de `resolverAlvo` de `build/secoes.mjs` em vez de importá-la, e o teste "os três comandos escolhem o mesmo slide" (`tests/unit/secoes.test.mjs`) prende as duas escritas uma à outra.

## Avaliar não é validar

Regra, não gosto:

- nenhum critério tem nível `erro` — só `ALERTA` e `CONSELHO`;
- `aula-usp avaliar` nunca sai com 1: 0 com ou sem achados, 2 só em falha de ambiente (por exemplo, `--fotos` sem Chrome);
- nem o contrato, nem o validador, nem o `build` leem a rubrica.

```
ALERTA · slide 5 #desvio · titulo-rotulo (N3) · o título "Desvio típico" é rótulo, não conclusão (2 palavras, sem afirmar nada). Troque o rótulo por uma frase que diga a conclusão do slide: não "Resultados", mas o que os resultados mostram.
    <h2>Desvio típico</h2>
Avaliação Aula USP: 1 alerta, 0 conselhos
```

## Guardas

- `tests/unit/rubrica.test.mjs` prega a rubrica à spec com uma tabela escrita no teste: o universo não sai do JSON, e um critério apagado ou inventado cai citando o `id`.
- `tests/unit/avaliador.test.mjs` gera um caso por pasta de `tests/fixtures/avaliador/<criterio>/` (uma por medido): o `ruim` tem exatamente um achado do seu critério, o `bom` nenhum de nenhum, e todos os arquivos validam com 0 erros e 0 avisos — avaliar é para aula válida.

## Páginas relacionadas

- [Validador](Validador)
- [CLI e Comandos](CLI-e-Comandos)
- [Runtime, CDN e Pacotes](Runtime-CDN-e-Pacotes)
