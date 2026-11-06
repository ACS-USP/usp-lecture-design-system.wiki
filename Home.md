# Aula USP Wiki

Última atualização: 2026-11-06 (branch de origem: `main`, versão `1.3.0`)

## O que é este projeto

O Aula USP é um design system de aulas em HTML para a USP, feito para ser **escrito por um agente** (Claude, GPT, Codex) e **conferido por um validador**, não diagramado à mão. Uma aula é um único arquivo HTML: o autor escreve `<section data-layout="conteudo">` com texto, matemática e código; o sistema monta o slide com a identidade visual da USP, o motor navega, e o validador acusa o que fugiu do contrato — no terminal e num painel dentro da própria aula. Atende o IME-USP, o IFUSP, o grupo Agentic Complex Systems (ACS) e o CIAAM. Esta wiki é a documentação técnica do sistema, para quem o desenvolve; quem só escreve aulas começa pelo `README.md` e pelo guia do autor em `guia/`.

- JavaScript puro em ES modules, sem framework; Node ≥ 20.6 para a CLI e o build
- Runtime de navegador publicado no npm (`aula-usp`) e servido pelo jsDelivr com versão exata e `integrity` (SRI), inclusive nos 11 scripts secundários, por import map
- Matemática com KaTeX 0.18.7, código com Shiki 4.4.3, gráficos com d3, diagramas com Graphviz em WebAssembly
- Contrato como dado: 7 layouts, 34 limites e 65 regras em `contrato/contrato.json`
- Build que gera um HTML autocontido (abre sem internet) e o PDF, pelo Google Chrome via `playwright-core`
- Avaliador de qualidade por rubrica (Naegle 2021 + UCSD), comando de correção de um slide byte a byte e gerador de aula a partir de roteiro em markdown
- Pacotes prontos para agentes: Projeto do claude.ai, GPT personalizado e quatro skills do Claude Code

> Nota de idioma: o formato desta wiki segue o padrão das wikis da tachyonlabs-ai, mas a prosa está em português, pela regra do próprio projeto (`AGENTS.md`, seção "Português").

## Páginas

| Página | O que cobre |
|---|---|
| [Visão Geral da Arquitetura](Visao-Geral-da-Arquitetura) | Os dois modos (navegador e build), a fronteira do Node, os módulos e o fluxo de uma aula |
| [Contrato e Tokens](Contrato-e-Tokens) | `contrato/contrato.json` e `tokens/aula-usp.tokens.json`: o que é permitido, com que cores e medidas |
| [Montagem e Motor](Montagem-e-Motor) | `montar/` e `motor/`: do fonte ao slide montado, palco, passos, teclado, apresentador e impressão |
| [Componentes](Componentes) | Matemática, código, gráficos, CSV, diagramas e controles, nos dois modos |
| [Validador](Validador) | Os quatro grupos de regras, a ordem, fase e modo, e como acrescentar uma regra |
| [Avaliador e Rubrica](Avaliador-e-Rubrica) | `avaliador/`: os 17 critérios, os 9 medidos e por que avaliar não é validar |
| [CLI e Comandos](CLI-e-Comandos) | Os nove comandos de `bin/aula-usp.mjs`, flags, códigos de saída e `slide`/`roteiro` |
| [Pipeline de Build](Pipeline-de-Build) | As sete etapas de `aula-usp build`, captura de demos e PDF |
| [Runtime, CDN e Pacotes](Runtime-CDN-e-Pacotes) | `dist/`, SRI dos satélites, publicação no npm/jsDelivr e `pacotes/` para agentes |
| [Testes e Artefatos Gerados](Testes-e-Artefatos-Gerados) | A suíte unitária e de integração, os sete artefatos gerados e o que uma guarda prova |
| [Solução de Problemas](Solucao-de-Problemas) | Sintomas comuns, causa e resolução |
| [Publicar na Wiki do GitHub](Publicar-na-Wiki-do-GitHub) | Como sincronizar `docs/wiki/` com o repositório da wiki |

## Rodar localmente

```bash
git clone https://github.com/ACS-USP/usp-lecture-design-system
cd usp-lecture-design-system
npm install
npm test                                  # unitários
npm run servir -- especime                # serve os sete decks do espécime
node bin/aula-usp.mjs validar especime/index.html
```

Precisa do Google Chrome instalado para a composição, o PDF e os testes de integração (`playwright-core` não baixa navegador; use `CHROME_PATH` para outro executável).

## Mapa do repositório

- `bin/`: a CLI `aula-usp.mjs` (único arquivo de Node fora de `build/`)
- `build/`: a camada de Node — servidor, validação, build, PDF, captura, empacotamento, guia e pacotes (23 arquivos)
- `montar/`: transforma o fonte do autor no slide montado; também o parser de roteiro (`montar/roteiro.js`)
- `motor/`: navegação, passos, notas, apresentador, painéis, demos e impressão
- `componentes/`: KaTeX, Shiki, gráficos, CSV, diagramas e controles
- `validador/`: `validar.js` e `regras/*.js`, que executam o contrato
- `avaliador/`: `rubrica.json` e os critérios medidos
- `contrato/`: `contrato.json`, o contrato como dado
- `tokens/`: fonte única de tokens (DTCG); `estilos/tokens.css` e `tokens/tokens.js` são gerados
- `estilos/`: base, layouts, componentes, motor, impressão e fontes
- `assets/`: marcas (logos) e fontes, com as licenças
- `dist/`: o runtime versionado, 14 arquivos gerados por `aula-usp dist`
- `modelos/aula/`: o esqueleto que `aula-usp novo` copia
- `exemplos/`: `descida-do-gradiente` e `regressao-linear`
- `especime/`: sete decks que exercitam todos os layouts e componentes
- `guia/`: o guia do autor (20 arquivos, com as fontes dos pacotes em `guia/pacotes/`)
- `pacotes/`: os pacotes para agentes e as skills, 62 arquivos gerados por `aula-usp pacotes`
- `tests/`: `unit/`, `integracao/`, `fixtures/` e o roteiro de aceite
- `docs/superpowers/`: as specs, os planos de cada marco e as revisões finais; `docs/wiki/` é o fonte desta wiki

## Política de manutenção da wiki

Quando o código mudar, atualize estas páginas no mesmo commit:

1. Novo layout, limite, regra ou token -> [Contrato e Tokens](Contrato-e-Tokens) e [Validador](Validador)
2. Mudança em `montar/` ou `motor/` (teclas, palco, cromo, apresentador) -> [Montagem e Motor](Montagem-e-Motor)
3. Componente novo ou dependência embutida trocada -> [Componentes](Componentes) e [Runtime, CDN e Pacotes](Runtime-CDN-e-Pacotes)
4. Critério novo ou limiar da rubrica -> [Avaliador e Rubrica](Avaliador-e-Rubrica)
5. Comando, flag ou código de saída -> [CLI e Comandos](CLI-e-Comandos)
6. Etapa do build, PDF ou captura -> [Pipeline de Build](Pipeline-de-Build)
7. Versão publicada, satélite novo ou pacote novo -> [Runtime, CDN e Pacotes](Runtime-CDN-e-Pacotes) e a linha de versão deste Home
8. Artefato gerado novo ou guarda nova -> [Testes e Artefatos Gerados](Testes-e-Artefatos-Gerados)
9. Defeito de campo com causa conhecida -> [Solução de Problemas](Solucao-de-Problemas)
