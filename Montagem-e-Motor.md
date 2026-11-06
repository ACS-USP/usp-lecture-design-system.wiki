# Montagem e Motor

Do fonte que o autor escreveu ao slide que o aluno vê: `montar/` transforma as `section`s em slides com cromo (cabeçalho, rodapé, logos, mapa de blocos), e `motor/` os apresenta num palco escalado, com passos, teclado, painéis, janela do apresentador e impressão. Os dois diretórios são do lado do navegador e não importam nada de `node:`; o build os roda sobre o `linkedom`.

## O fonte do autor

```html
<section data-layout="conteudo" id="variancia">
  <h2>A variância cresce<br><span class="sinal">linearmente com o tempo.</span></h2>
  <p class="lide">Depois de N passos de tamanho a, \( \langle x^2 \rangle = N a^2 \).</p>
  <ol class="passos">
    <li>Os passos são independentes.</li>
    <li data-passo>Os termos cruzados somem na média.</li>
  </ol>
  <aside class="notas">O que dizer em voz alta e não está no slide.</aside>
</section>
```

Cada slide é uma `section` filha direta do `body` com `data-layout`. A primeira é sempre `capa`, a última `encerramento`; as `abertura`s abrem blocos (de 2 a 8 por aula, `blocos.min` e `blocos.maxFileira`) e `data-curto` dá o nome do bloco no mapa.

## Entradas do runtime

Há três pontos de entrada, e todos convergem em `iniciar()` de `montar/entrada.js`:

| Entrada | Quando | O que faz |
|---|---|---|
| `montar/dist.js` → `dist/aula-usp.js` | tag da CDN, modo navegador | script **clássico** (IIFE): esconde o corpo, instala `window.AulaUSP.demo` antes do `<script>` do autor, injeta o import map de `integrity` e chama `iniciar()` com CSS, contrato, cobertura e logos já embutidos |
| `montar/carregador.js` → `montar/navegador.js` | `aula-usp servir`, que troca a tag do runtime pelo carregador | mesmo papel em desenvolvimento: tudo vem por URL sob `/_aula-usp/` |
| `motor/dist.js` → `dist/aula-usp-motor.js` | HTML construído pelo `build` | só interação (navegação, passos, notas, visão geral, apresentador, impressão); a aula já vem montada e pré-renderizada |

`montar/dist.js` é clássico, não módulo, de propósito: precisa rodar durante a leitura do `<head>`, antes de o script do autor chamar `AulaUSP.demo(...)`. Por isso não há `await` de nível superior e a raiz do sistema vem de `document.currentScript.src`, lido antes de qualquer `await` (depois ele já é `null`).

## Sequência de `iniciar()` (spec 3.2)

1. injeta um estilo que esconde o corpo até o fim da montagem; se o runtime não carregar, nada é escondido e o HTML aparece cru, mas legível;
2. no `DOMContentLoaded`, guarda uma cópia do corpo: é o **fonte** sobre o qual rodam as regras estáticas;
3. roda as regras estáticas;
4. injeta CSS e fontes e roda `montar`;
5. carrega sob demanda os satélites (`aula-usp-tex.js` se houver `\(` ou `\[`, `aula-usp-codigo.js` se houver `pre[data-lang]`, `aula-usp-graficos.js` e `aula-usp-diagramas.js` para `figure.grafico` e `figure.diagrama`);
6. depois de scripts, imagens e fontes, roda as regras de carga e de composição;
7. inicia o motor.

Com `?folha` na URL, o motor **não** inicia e todos os slides ficam dispostos com tamanho: é o estado que `build/composicao.mjs` abre no Chrome para medir a composição. O fim da montagem é sinalizado em `document.body.dataset.montado`, que o build e os testes esperam antes de ler o resultado.

## `montar/`

- `montar.js`: `secoesDaAula` (as `section`s com `data-layout`), `atribuirIds` (id ausente vira o slug do título, até 40 caracteres, ou `capa`/`encerramento`, com sufixo `-2`, `-3` em colisão), envolve o corpo numa `.area` e acrescenta o cromo.
- `cromo.js`: cabeçalho, rodapé ("disciplina · Aula N" quando as metas existem), metadados da capa, fileira de blocos, faixa de marca com a assinatura da USP e o logo da unidade, "Bloco N de M".
- `blocos.js`: deriva os blocos das aberturas e o estado de cada quadrado do mapa; `textoDeTitulo` tira o TeX de títulos para rótulos e slugs.
- `corpo.js`: rotula exercícios e marca células numéricas de tabelas.
- `metadados.js`: lê e formata as metas do `<head>`.
- `roteiro.js`: o parser e o gerador do roteiro em markdown (ver [CLI e Comandos](CLI-e-Comandos)). Mora aqui, e não em `build/`, para um dia rodar num artifact; não entra em `dist/`.

## `motor/`

- `motor.js`: palco de `LARGURA_DO_PALCO = 1280` por `ALTURA_DO_PALCO = 720`, escalado à janela; um slide por vez; cliques nas faixas laterais (`FAIXA_DE_CLIQUE = 0.12`) avançam e voltam; o endereço é `#id` ou `#id/n` (passo).
- `navegacao.js`: o mapa de teclas e a lógica de avanço com passos.
- `passos.js`: elementos com `data-passo` dentro de `.area`, revelados em grupos pelo número; também `\passo{n}{…}` dentro do TeX.
- `paineis.js`: notas (N), visão geral (Esc), ajuda (?) e validador (V), fora do palco. O painel do validador abre sozinho só quando há erros e a página não está em tela cheia, e tem o botão "copiar para o chat".
- `apresentador.js` + `sincronia.js`: a janela do apresentador (P), com miniaturas fiéis, notas, cronômetro, relógio, posição e mapa; sincroniza com a janela da aula por `postMessage`, o que funciona também em `file://`.
- `copias.js`: copia slides para miniaturas e impressão, com sufixo nos ids e as referências internas (`href`, `clip-path`, marcadores, `fill`, `stroke`) reescritas.
- `demos.js`: registro de demos por nome e ciclo de vida `montar`/`iniciar`/`parar` preso à navegação.
- `impressao.js`: `AulaUSP.prepararImpressao()` revela os passos, gera uma cópia por estado onde o autor pediu, troca demos pela imagem estática e esconde os painéis; é idempotente e restaurável.
- `rotulos.js`: os textos visíveis do sistema por idioma (`lang` do documento).

### Teclas

| Tecla | Ação |
|---|---|
| → , espaço, PageDown | avança (passo a passo) |
| ← , PageUp | volta |
| Home / End | primeiro / último slide |
| 1 a 8 | pula para o bloco |
| Esc | visão geral |
| N | notas |
| P | janela do apresentador |
| F | tela cheia |
| V | painel do validador |
| ? | ajuda |

Teclas com Ctrl, Cmd ou Alt são ignoradas, salvo AltGr (Ctrl+Alt com caractere), para não roubar atalhos do navegador.

## Páginas relacionadas

- [Visão Geral da Arquitetura](Visao-Geral-da-Arquitetura)
- [Componentes](Componentes)
- [Validador](Validador)
