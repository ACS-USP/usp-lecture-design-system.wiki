# Testes e Artefatos Gerados

A suíte do Aula USP, os artefatos que o repositório gera e versiona, e o que cada tipo de guarda prova — e não prova. Não há CI: quem roda os testes antes de commitar é quem commita.

## Stack

- `node --test`, sem framework de teste.
- `linkedom` para os testes de DOM sem navegador.
- `playwright-core` com o Google Chrome instalado (canal `chrome`, ou `CHROME_PATH`); não baixa navegador.
- `pixelmatch` e `pngjs` para a comparação visual.

```bash
npm test                                         # 53 arquivos em tests/unit/
npm run test:integracao                          # 28 arquivos em tests/integracao/
node --test tests/integracao/composicao.test.mjs # na prática, um arquivo por vez
```

## Mapa da suíte

| Área | Arquivos |
|---|---|
| Contrato, tokens e rubrica contra a spec | `tests/unit/contrato.test.mjs`, `tokens.test.mjs`, `rubrica.test.mjs` |
| Validador contra o contrato e fixtures bom/ruim | `tests/unit/validador.test.mjs` (+ `tests/fixtures/validador/`, 61 pastas), `vocabulario.test.mjs`, `limites.test.mjs`, `recursos.test.mjs`, `carga.test.mjs`, `saida.test.mjs` |
| Avaliador | `tests/unit/avaliador.test.mjs` (+ `tests/fixtures/avaliador/`), `avaliar-cli.test.mjs`, `tests/integracao/avaliar-fotos.test.mjs` |
| Montagem e motor | `tests/unit/montar.test.mjs`, `blocos.test.mjs`, `passos.test.mjs`, `navegacao.test.mjs`, `sincronia.test.mjs`, `copias.test.mjs`; `tests/integracao/motor.test.mjs`, `layouts.test.mjs`, `paineis.test.mjs`, `apresentador.test.mjs` |
| Componentes | `tests/unit/tex.test.mjs`, `codigo.test.mjs`, `graficos.test.mjs`, `csv.test.mjs`, `diagramas.test.mjs`, `controles.test.mjs`; `tests/integracao/matematica.test.mjs`, `graficos-csv.test.mjs`, `diagramas.test.mjs`, `demos.test.mjs` |
| CLI | `tests/unit/validar-cli.test.mjs`, `novo.test.mjs`, `slide-cli.test.mjs`, `roteiro-cli.test.mjs`, `pacotes-cli.test.mjs`, `servir.test.mjs` |
| Build, PDF e saída | `tests/integracao/build.test.mjs`, `construido.test.mjs`, `construido-propriedades.test.mjs`, `pdf.test.mjs`, `captura.test.mjs`, `slug.test.mjs`, `impressao.test.mjs` |
| Runtime e distribuição | `tests/unit/bundle.test.mjs`, `publicacao.test.mjs`, `conferir-cdn.test.mjs`; `tests/integracao/dist.test.mjs`, `tamanhos.test.mjs`, `instalacao.test.mjs` |
| Visual | `tests/integracao/visual.test.mjs` (teto de diferença como constante nomeada, com a seção da spec) |
| Guia e pacotes | `tests/unit/guia.test.mjs`, `pacotes.test.mjs` |

**"Falta de Chrome não é falha" é regra da CLI, não dos testes.** Os de integração chamam `chromium.launch()` direto (`tests/integracao/utilitarios.mjs`) e falham sem Chrome. Os quatro arquivos de `tests/unit/` que sobem Chrome seguem a regra da CLI e **pulam anunciando**; nenhum pulo é mudo.

**Os testes são offline, de propósito.** Quem responde pela CDN é `rotearCdn` (`tests/integracao/utilitarios.mjs`): o Chrome intercepta a rota do jsDelivr e devolve os bytes do `dist/` desta árvore, que é o que está sob teste. O espécime é servido cru, por um servidor que não reescreve nada, para provar que a tag escrita pelo autor chega ao navegador como está — com o `integrity` conferido por um navegador de verdade.

## Os artefatos gerados

Todos rastreados no git e, quando o formato permite, com o cabeçalho "Gerado por … Não editar à mão". Editar um à mão quebra a guarda; a correção é sempre editar a fonte e regerar.

| Gerado | Por | Guarda |
|---|---|---|
| `estilos/tokens.css`, `tokens/tokens.js` | `npm run tokens` | `tests/unit/tokens.test.mjs` |
| `estilos/fontes.css` | `npm run fontes:css` | `tests/unit/fontes-css.test.mjs` |
| `validador/cobertura.json` | `aula-usp dist` | `tests/unit/cobertura.test.mjs` |
| `dist/` (13 scripts + manifesto) | `aula-usp dist` | `tests/unit/bundle.test.mjs` (igualdade e propriedade) |
| blocos `<!-- gerado:… -->` de `guia/10-estrutura.md`, `20-layouts.md`, `30-componentes.md`, `60-validador.md`, `80-avaliar-corrigir-gerar.md` | `npm run guia` | `tests/unit/guia.test.mjs` |
| `pacotes/` e a tag do runtime em `modelos/` e `exemplos/` | `aula-usp pacotes` | `tests/unit/pacotes.test.mjs` |
| `assets/aula-usp.mplstyle` | `npm run mplstyle` | `tests/unit/mplstyle.test.mjs` |

`npm run fontes` e `npm run marcas` **baixam da rede** e só rodam com autorização do autor (spec 8.3); os resultados já estão no repositório.

## O que uma guarda de "regerar e comparar" não prova

Uma guarda dessa forma prova que o **arquivo** está em dia com o **gerador**, e nada sobre o gerador. Quebre o gerador, regere, e a guarda volta a ficar verde — e a mensagem dela ("rode … e commite") manda commitar a regressão. Por isso cada uma vem acompanhada de **guardas de propriedade do resultado**:

- no guia, todo exemplo publicado é trecho literal de um deck pt-BR que valida limpo, e o capítulo de regras tem uma linha por regra do contrato;
- nos pacotes, as propriedades da spec 11.1, medidas contra a spec, o `package.json` e o `dist/manifesto.json`, e toda citação entre crases resolve dentro do pacote;
- no `dist/`, todo satélite tem o seu `integrity` embutido no principal.

Três cuidados que o projeto aprendeu medindo:

1. **O título de uma guarda é uma promessa.** O alcance dela tem de caber no título; uma guarda que certifica o que não olha é pior que uma modesta.
2. **A fonte da busca não pode conter o gabarito.** A conferência do bloco de regras essenciais procurava em "algum arquivo do pacote", e a cópia do guia dentro do pacote continha o bloco; hoje procura no arquivo de instrução declarado.
3. **De onde vem o "todo".** Uma guarda de propriedade que tira o universo dela da mesma fonte que alimenta o gerador volta a ser uma guarda de igualdade. Dos 11 satélites, só 4 têm origem independente (literais em `montar/dist.js`); as 7 gramáticas saem de `contrato.linguagens` nas duas pontas, e quem as cobre de verdade é `tests/unit/contrato.test.mjs`.

## Páginas relacionadas

- [Runtime, CDN e Pacotes](Runtime-CDN-e-Pacotes)
- [Validador](Validador)
- [Avaliador e Rubrica](Avaliador-e-Rubrica)
