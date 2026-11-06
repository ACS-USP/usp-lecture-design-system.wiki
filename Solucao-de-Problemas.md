# Solução de Problemas

Sintomas como quem usa ou desenvolve o Aula USP os vê, a causa e a resolução prevista pelo sistema.

## A aula abre "crua", sem cor e sem grade

O runtime não carregou. O sistema foi desenhado para isso: o estilo que esconde o corpo só é injetado pelo próprio runtime, então sem ele o texto de todos os slides continua legível (spec 3.2, passo 1).

- **Sem internet:** a tag busca o runtime no jsDelivr. Use `aula-usp servir <pasta>` (runtime local) ou o HTML de `<pasta>/dist/` depois do `build`, que leva tudo dentro.
- **A tag foi alterada:** o `<script>` do `<head>` precisa chegar exatamente como o modelo o escreveu, com endereço, versão e `integrity`. Um hash trocado faz o navegador recusar o script. É comum quando um modelo de chat "arruma" o HTML.
- O console mostra "Aula USP: o runtime não carregou." com o erro (`montar/dist.js`).

## Um satélite não carrega: "Failed to find a valid digest in the 'integrity' attribute"

O satélite servido não bate com o hash que `aula-usp.js` traz no import map. Em desenvolvimento, quase sempre é um `dist/` regenerado pela metade ou servido de outra versão: rode `aula-usp dist` e confira `grep -o 'sha384-' dist/aula-usp.js | wc -l` (11). Ver [Runtime, CDN e Pacotes](Runtime-CDN-e-Pacotes).

## `aula-usp validar` avisa que pulou a composição

Falta o Google Chrome. O `playwright-core` usa o Chrome instalado e não baixa navegador. Instale o Chrome ou aponte `CHROME_PATH` para o executável (`abrirChrome`, em `build/composicao.mjs`). Sem Chrome, `validar` e `build` rodam, mas sem as regras de composição e sem o PDF, e saem com 0 se não houver erros.

## O painel do validador (tecla V) acusa algo que o terminal não acusa

As regras de composição medem o slide desenhado, e o desenho depende do navegador e do ambiente; num artifact do claude.ai já apareceu um transbordo de 1 px que o Chrome local não mostrava. Rode `aula-usp validar`, que usa o Chrome, e compare. Se só o ambiente acusar, e por 1 ou 2 px, registre numa issue.

## `recursos.csv` no painel, mas o gráfico funciona no terminal

O gráfico aponta um CSV por caminho relativo, e dentro de um artifact do Claude arquivos relativos não existem. Ali o gráfico precisa trazer os dados inline (spec 3.2 e 7.2). Ver [Componentes](Componentes).

## `composicao.canto-video`: "entrou N px no canto"

A aula tem `<meta name="video" content="canto">`, e um bloco invade o retângulo de x = 946 a 1280 e y = 532 a 720. O sistema arruma rodapé, logos, abertura, figura e demo sozinho; o corpo dos slides de `conteudo` é do autor. Encurte a coluna da direita, use uma grade `8-4` com destaque curto na coluna estreita, ou divida o slide.

## `aula-usp: comando não encontrado`

O diretório global do npm não está no PATH. Use `npx aula-usp …` ou inclua `$(npm prefix -g)/bin` no PATH.

## `aula-usp dist` ou `pacotes` sai com 2: "comando de manutenção do sistema"

São comandos que precisam do repositório (`especime/`, `esbuild`), e o pacote do npm não leva nenhum dos dois. Rode-os num clone (`exigirRepositorio`, em `bin/aula-usp.mjs`).

## `tests/unit/bundle.test.mjs` falha: "rode `aula-usp dist` de novo"

Alguma fonte que entra no pacote mudou e `dist/` ficou para trás. Rode `aula-usp dist` e commite `dist/` junto com a mudança. O mesmo vale para as outras guardas de regerar e comparar ([Testes e Artefatos Gerados](Testes-e-Artefatos-Gerados)) — nunca edite o gerado à mão. E lembre: uma guarda dessas verde não prova que o gerador está certo.

## `aula-usp build` gera dois decks com o mesmo nome

Não deveria mais: o `<slug>` é o nome da pasta para `index.html` e o nome do arquivo para os outros (`slugDaAula`, em `build/construir.mjs`). Se aparecer, `tests/integracao/slug.test.mjs` é o ponto de partida.

## O PDF falha com "a montagem terminou em …"

`build/pdf.mjs` espera `document.body.dataset.montado` e lê o estado; qualquer valor diferente de `sim` é falha de montagem com nome, em vez de 30 s de timeout mudo. Abra o `<slug>.html` construído no Chrome e leia o console.

## `aula-usp avaliar` responde "valide primeiro"

A aula tem erro estático, e avaliar é para aula válida. Rode `aula-usp validar`, corrija, e avalie de novo. A saída é 0 de propósito: avaliar nunca sai com 1.

## `aula-usp slide --substituir` recusa com saída 1

O arquivo de substituição precisa ter exatamente uma `section` (duas com `--dividir`), nenhum texto fora dela e o mesmo id do alvo (salvo `--forcar`). A aula não é tocada. Depois de trocar, rode `aula-usp validar --slide <id>`.

## Publicação no npm e CDN (manutenção)

- **`npm publish` dá 404 no `PUT`:** o login expirou; `npm login` e publique de novo.
- **A confirmação de dois fatores pela web expira depressa:** aprove logo que o npm mostrar o link.
- **A CDN responde 404 logo depois de publicar:** o jsDelivr guarda uma resposta 404 por até 10 minutos. Não consulte os arquivos antes de a versão aparecer no registro e de a API do jsDelivr listar os arquivos dela; depois, confira com `build/conferir-cdn.mjs`.

## Páginas relacionadas

- [CLI e Comandos](CLI-e-Comandos)
- [Pipeline de Build](Pipeline-de-Build)
- [Runtime, CDN e Pacotes](Runtime-CDN-e-Pacotes)
