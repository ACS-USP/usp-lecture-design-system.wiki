# CLI e Comandos

A CLI `aula-usp` vive em `bin/aula-usp.mjs`. Instalada pelo npm (`npm install -g aula-usp` ou `npx aula-usp`), ou, num clone, por `npm link` ou `node bin/aula-usp.mjs <comando>`. São nove comandos: os seis da spec 8.1 e três da spec de 2026-09-28 (`avaliar`, `slide` e `roteiro`).

## Comandos

| Comando | Desde | Faz |
|---|---|---|
| `aula-usp novo <pasta> --unidade ime` | 1.0.0 | copia `modelos/aula/` preenchendo `unidade` (da opção) e `data` (de hoje); não sobrescreve pasta com conteúdo |
| `aula-usp servir <pasta> [--porta 8765]` | 1.0.0 | serve a aula com o runtime local; troca a tag do runtime pelo carregador de desenvolvimento e remove o `integrity` |
| `aula-usp validar <pasta> [--slide <id\|n>] [--json]` | 1.0.0 (`--slide` 1.2.0) | regras estáticas e de carga e, havendo Chrome, as de composição |
| `aula-usp build <pasta> [--sem-pdf]` | 1.0.0 | as sete etapas da spec 3.3; escreve só em `<pasta>/dist/` |
| `aula-usp avaliar <pasta> [--slide <id\|n>] [--minutos N] [--fotos <dir>] [--json]` | 1.1.0 | os critérios medidos da rubrica; só `ALERTA` e `CONSELHO` |
| `aula-usp slide <pasta> <id\|n> [--substituir <arquivo> [--dividir] [--forcar]]` | 1.2.0 | imprime o fonte de uma `section` byte a byte, ou troca só aquele intervalo |
| `aula-usp roteiro <arquivo.md> <pasta> [--substituir]` | 1.3.0 | converte um roteiro em markdown em `<pasta>/index.html` e roda `validar` |
| `aula-usp dist` | 1.0.0 | gera `validador/cobertura.json` e os 13 scripts de `dist/` + manifesto (manutenção) |
| `aula-usp pacotes` | 1.0.0 | fixa a tag do runtime, gera o guia e monta `pacotes/` (manutenção) |

## Códigos de saída (spec 8.1)

| Código | Significado |
|---|---|
| 0 | sem erros; avisos permitidos |
| 1 | erros de validação (ou recusa de conteúdo em `slide` e erro de roteiro em `roteiro`) |
| 2 | falha de ambiente ou de uso: arquivo inexistente, dependência ausente, flag inválida, `--fotos` sem Chrome |

Exceções deliberadas: `avaliar` **nunca** sai com 1; `roteiro` sai com o código do `validar` que roda no fim.

## Convenções da CLI

- **Cada comando aceita só as suas flags.** `--json` em `build` ou `--porta` em `validar` saem com o uso e código 2, como uma flag inexistente: melhor recusar que ignorar em silêncio. `--substituir` é booleana em `roteiro` e leva valor em `slide` (`booleanas`, em `lerArgumentos`).
- **Nada que leia disco ou dependência no escopo do módulo.** Todo módulo de `build/` entra por `import()` dentro do comando que precisa dele, para que uma dependência ausente vire "falha de ambiente" (saída 2) e não stack trace.
- **Falta de Chrome não é falha.** `validar` e `build` pulam composição e PDF, avisam no stderr e terminam com 0 se não houver erros. O executável é o canal `chrome` do `playwright-core`, ou `CHROME_PATH`.
- **`dist` e `pacotes` precisam do repositório** (`especime/` e as devDependencies, como o `esbuild`), que o pacote do npm não leva. No pacote instalado, `exigirRepositorio` os recusa antes de qualquer `import()`, com saída 2 e a mensagem "comando de manutenção do sistema".

## `servir`

`build/servir.mjs` serve a pasta da aula e, sob o prefixo `/_aula-usp/`, as pastas do sistema (`PASTAS_DO_SISTEMA`: `estilos`, `montar`, `motor`, `componentes`, `assets`, `tokens`, `contrato`, `validador`). Um import map leva os módulos de terceiros que o navegador importa pelo nome (`MODULOS_DO_NAVEGADOR`: KaTeX, Shiki e as gramáticas, d3 e a closure transitiva dele, Graphviz) a `/_aula-usp/modulos/`. É como se escreve uma aula: salvar e recarregar.

## `slide` — corrigir um slide sem tocar no resto

O localizador é `build/secoes.mjs`, que trabalha sobre o **texto** do fonte, por intervalo de bytes e sem DOM: um DOM não preserva os bytes do autor (aspas, espaços, grafia de atributos, entidades), e `--substituir` promete que fora do intervalo trocado o arquivo fica idêntico byte a byte. A troca é `texto.slice(0, inicio) + novo + texto.slice(fim)`, com escrita atômica. O percurso pula comentários e o conteúdo de `script`, `style`, `textarea` e `title`, e respeita aspas em atributos.

Recusas de conteúdo (alvo inexistente, arquivo sem exatamente uma `section` — duas com `--dividir` —, texto fora dela, id trocado sem `--forcar`, id repetido) saem com 1 sem mexer na aula; de uso, com 2. O comando **não valida**: depois dele, roda-se `validar --slide`.

O alvo é resolvido por `resolverAlvo`: um id que existe ganha de um número; um número sem id igual é a posição de 1 a N, a mesma numeração de `validar` e `avaliar` (`slidesDoFonte`).

## `roteiro` — do markdown à aula

````markdown
---
unidade: ifusp
data: 2026-10-05
professor: Prof. Renato Vicente
---

# Passeio aleatório | e difusão

## abertura: O passeio {#passeio curto="O passeio"}
? Onde para quem dá N passos ao acaso?

## conteudo: A variância cresce | linearmente com o tempo {#variancia}
> A variância depois de N passos é \( N a^2 \).
1. Os passos são independentes.
2. + Os termos cruzados somem na média.
nota: Pedir a um aluno que ande jogando uma moeda.

## encerramento: O que fica
- A variância cresce com N.
próxima: Equação de Fokker-Planck.
````

O parser e o gerador são `montar/roteiro.js` (lado do navegador); a cola de Node é `build/roteiro.mjs`. A conversão é determinística — o mesmo roteiro dá os mesmos bytes —, a tag do runtime é copiada de `modelos/aula/index.html`, e as figuras citadas são copiadas para `<pasta>/img/`. O `roteiro` não tem lista própria de layouts: o que cada bloco vira e se cabe onde está saem de `contrato.layouts`, conferidos pelo casador do validador (`validador/sequencia.js`). Erro de roteiro sai com 1, uma linha por erro com arquivo e linha, sem escrever nada; pasta com `index.html` sai com 2, salvo `--substituir`. A sintaxe completa está em `guia/80-avaliar-corrigir-gerar.md`.

## Páginas relacionadas

- [Pipeline de Build](Pipeline-de-Build)
- [Validador](Validador)
- [Avaliador e Rubrica](Avaliador-e-Rubrica)
- [Solução de Problemas](Solucao-de-Problemas)
