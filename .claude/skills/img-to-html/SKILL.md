---
name: img-to-html
description: Recria em HTML + CSS puro uma tela a partir de uma imagem de referência (mock gerado por IA de imagem como GPT Image 2 / Nano Banana, screenshot, Dribbble etc.), em etapas bottom-up com gate de aprovação do usuário em cada uma — wireframe SVG tipado → background → nav + cards → ícones/imagens/gifs → tipografia. Use quando o usuário pedir "transforma essa imagem em HTML", "recria essa tela", "image to code", "img → html", ou mandar um mock de interface para virar código. Não use para criar design do zero sem imagem de referência, nem para converter Figma (use as ferramentas do Figma).
---

# Img → HTML

## O que é

Pipeline para transformar uma **imagem de interface** (`reference`) em uma página **HTML + CSS** fiel à referência.
A ideia é trocar o fluxo `prompt → código` por `prompt → imagem → código`: a IA de imagem tem liberdade criativa
total (composição, elementos inclinados, texturas), e esta skill cuida da parte em que os modelos erram —
reproduzir aquela imagem em código com assertividade.

Entrada: caminho da imagem + `<slug>`.
`<slug>` = nome curto do mock em kebab-case (ex.: `chatgpt-glass-dash`). Se o usuário não indicar, derive do nome do arquivo ou pergunte.

## Por que em etapas

Recriar a tela inteira de uma vez falha (cores, glass, ícones e fontes misturam erros). O fluxo é **bottom-up**:
cada camada só começa depois da anterior **aprovada** pelo usuário. O wireframe define *o que* existe; o HTML implementa *como* fica.

## Pipeline

```
1. reference → wireframe.svg            → [usuário aprova]
2. index.html + styles.css: só o bg     → [usuário aprova]
3. nav + cards (pixel-perfect)          → [usuário aprova]
4. ícones / imagens / gifs (gpt2)       → [usuário aprova]
5. fontes (família + peso)              → [usuário aprova]
```

## Gate de aprovação (vale para todas as etapas)

Ao terminar uma etapa:

1. Mostre o resultado (path + `open` no macOS / `xdg-open` no Linux e/ou screenshot no browser).
2. Pergunte se está correto / se mudaria algo.
3. **Pare.** Não inicie a etapa seguinte.

Só avance com confirmação explícita ("aprovado", "pode seguir", "ok"). Se o usuário pedir correção: edite, mostre de novo, aguarde nova aprovação.

Sempre que possível, mostre **lado a lado** a `reference` e o resultado da etapa (screenshot do `index.html` no
mesmo tamanho de viewport da referência) — comparar contra a referência é o que segura a fidelidade.

## Layout da pasta

```
design-systems/<slug>/
  reference.(ext)      # cópia da imagem de entrada
  wireframe.svg        # planta tipada (etapa 1)
  index.html           # markup — só estrutura, sem <style>/<script> inline
  assets/
    styles.css         # todo o CSS
    app.js             # todo o JS (só se o mock precisar de comportamento)
    crops/             # recortes da reference
    *.png / *.mp4 …    # imagens, ícones, vídeos gerados
```

### Stack: HTML + CSS + JS separados

**Sem build, sem bundler, sem framework, sem `node_modules`, sem dev server** — abre com `open index.html` e funciona.

- `index.html` carrega os outros dois: `<link rel="stylesheet" href="assets/styles.css">` no `<head>` e `<script src="assets/app.js" defer></script>`.
- **Nada de `<style>` ou `<script>` inline** no HTML, e nada de `style="…"` nos elementos. Todo CSS vive em `assets/styles.css`.
- Um `styles.css` só. Se ele passar de ~1500 linhas, aí sim quebre por região (`assets/nav.css`, `assets/cards.css`) e adicione os `<link>` correspondentes — mas o default é um arquivo.
- `assets/` é a única pasta auxiliar: CSS, JS, imagens, ícones, vídeos e os crops moram todos lá.
- Sem Tailwind, sem CDN de framework. CSS puro, com **custom properties** no `:root` para o design system (cores, radius, sombras, tipografia).
- Cada região do wireframe vira uma **classe CSS** (`.nav`, `.hero`, `.card`, `.card2`, …) e cada tag tipada vira uma classe utilitária (`.h1`, `.t2`, `.btn`, `.lnk`, …). Mesmo id no wireframe = mesma classe.
- Conteúdo repetido (lista de cards, itens de nav) é escrito direto no HTML. Só crie `app.js` se o mock exigir comportamento real; não gere markup por loop de JS.
- Paths sempre relativos: `assets/{id}.png`.

Se o usuário pedir React/Vite explicitamente, aí sim mude a stack.

---

## Etapa 1 — Wireframe SVG tipado

Objetivo: a **planta estrutural** da tela — quais regiões existem e que texto tem dentro delas. Nada além disso.

O wireframe é o **contrato** com o HTML: cada região e cada tag tipada vira depois uma **classe CSS** (mesmo id = mesmo visual).
O que importa aqui é **completude**, não fidelidade geométrica — omissão vira bloco faltando; caixa 20px fora do lugar não custa nada.

### Rápida e leve (regra da etapa)

- Wireframe é **cinza**: fundo claro, caixas com contorno cinza, texto cinza escuro. Sem cor da referência, sem gradiente, sem sombra, sem imagem embutida.
- `viewBox` com a **mesma proporção** da reference (ex.: `0 0 1080 1920` para um mock 9:16). Posições aproximadas bastam.
- Uma passada. Não refine geometria — se faltou algo, adicione; se está 20px fora, deixe.

### Como montar

1. Copie a imagem para `design-systems/<slug>/reference.(ext)`.
2. Olhe a reference inteira e liste as **regiões** de cima para baixo, de fora para dentro. Cada região é um `<rect>` com um rótulo pequeno no canto superior esquerdo (o nome da região).
3. Dentro de cada região, escreva **todo texto visível** e cada elemento como uma **tag tipada** entre colchetes.
4. Aninhe regiões quando a reference aninha (ex.: `nav` dentro de `media`, `section` dentro de `rail`).

### Vocabulário de regiões

`card` (container da tela/janela), `nav`, `hero`, `media`, `section`, `rail` (coluna lateral), `form`, `bar` (tab bar / dock / rodapé), `list`, `modal`, `chip`.
Regiões repetidas e diferentes entre si ganham sufixo numérico: `card`, `card2`, `section3`.

### Tags tipadas

| Tag | Significado | Exemplo |
|---|---|---|
| `[h1: …]` `[h2: …]` `[h3: …]` | títulos por hierarquia visual (h1 = maior) | `[h1: Reuid]`, `[h2: 380]` |
| `[t1: …]` `[t2: …]` `[t3: …]` | texto corrido / labels, por tamanho (t3 = menor) | `[t3: TV8]` |
| `[btn: …]` `[btn2: …]` `[btn3: …]` | botões; o número diferencia estilos visuais | `[btn3: [ico: círculo esquerdo]]` |
| `[lnk: …]` | link / item de navegação textual | `[lnk: AA1]` |
| `[ico: …]` | ícone, descrito em poucas palavras | `[ico: engrenagem]` |
| `[img: …]` | imagem/ilustração, descrita em poucas palavras | `[img: montanhas, neblina e floresta]` |
| `[gif: …]` / `[vid: …]` | elemento animado | `[gif: chama tremulando]` |
| `[inp: …]` | campo de input, com placeholder | `[inp: Buscar…]` |

Regras das tags:
- Texto **literal** como aparece na reference (mesmo ilegível/inventado pela IA de imagem — copie o que dá para ler).
- Texto longo/ilegível vira `[t2: …]` — a linha existe, o conteúdo se resolve depois.
- Tags podem aninhar: botão com ícone = `[btn3: [ico: folha]]`.
- Mesmo estilo visual = mesmo número. Se dois botões parecem iguais na reference, os dois são `btn3`.

Exemplo completo aprovado: `references/wireframe-example.svg`.

### Revisão única (antes do gate)

Antes de mostrar ao usuário, compare wireframe × reference **uma vez**, região por região, e responda:
- Todo texto visível está em alguma tag?
- Todo ícone, imagem e botão virou tag?
- Nenhuma região da reference ficou sem `<rect>`?

Corrija o que faltou e vá para o gate. Não faça uma segunda rodada de polimento.

---

## Etapa 2 — `index.html` + `styles.css`: só o bg

Objetivo: a **camada de fundo** idêntica à reference. Só isso.

- Crie `index.html` com a **estrutura completa** do wireframe (todas as regiões como elementos com suas classes, todas as tags com seu texto), mas **sem estilizar** os componentes ainda — eles podem aparecer crus.
- Em `styles.css`, estilize apenas: `html/body`, o background da página (cor, gradiente, textura, imagem, vinheta) e o container raiz (tamanho/proporção da tela, padding externo).
- Se o fundo é uma foto/ilustração difícil de reproduzir em CSS: recorte da reference para `assets/crops/bg.png` (ffmpeg / ImageMagick / Python PIL) ou gere com IA de imagem (etapa 4 faz o mesmo para outros assets). Gradiente simples → CSS.
- Comece o `:root` com as custom properties de cor que você já consegue extrair (use conta-gotas: leia pixels da reference com PIL em vez de chutar hex).
- Gate: screenshot lado a lado com a reference, focando só no fundo.

---

## Etapa 3 — nav + cards (pixel-perfect)

Objetivo: **forma e posição** de cada região e componente — é aqui que a tela "aparece".

- Trabalhe região por região, na ordem do wireframe, de fora para dentro.
- Para cada região: tamanho, posição, `border-radius`, borda, fundo (sólido, gradiente, **glass**: `backdrop-filter: blur()` + fundo translúcido + borda de 1px clara), sombra, espaçamentos internos, grid/flex.
- Medidas vêm da reference: meça em pixels (PIL / crop) e converta para a escala do viewport. Declare radius, sombras e espaçamentos recorrentes como custom properties (`--radius-card`, `--shadow-card`, `--gap`…).
- Elementos inclinados/rotacionados/sobrepostos da reference: `transform`, `position: absolute`, `z-index` — não "endireite" a composição.
- Ícones e imagens nesta etapa ainda são **placeholders** (caixa do tamanho certo, cor neutra). Fontes ainda são as do sistema — só acerte **tamanho e line-height**.
- Gate: screenshot lado a lado; se o usuário apontar diferença, ajuste só aquela região.

---

## Etapa 4 — ícones / imagens / gifs (gpt2)

Objetivo: preencher cada `[ico]`, `[img]`, `[gif]`/`[vid]` com o asset certo, salvo em `assets/{id}.png` (ou `.svg`, `.mp4`, `.gif`).

Escolha a fonte nesta ordem:
1. **Ícone simples/linear** → SVG inline-free: arquivo `assets/ico-{nome}.svg` desenhado à mão ou de um set (Lucide, Phosphor, Heroicons) copiado para `assets/` — sem CDN.
2. **Recorte da reference** quando o asset já está limpo na imagem → `assets/crops/{id}.png`.
3. **Geração por IA de imagem** (GPT Image 2 "gpt2", Nano Banana, ou a ferramenta de imagem disponível) para fotos, ilustrações, objetos 3D e texturas. Prompt = descrição da tag + estilo da reference (paleta, luz, material) + "fundo transparente" quando for objeto isolado. Use a `reference` (ou o crop) como imagem de referência quando a ferramenta aceitar.
4. **Animação** (`[gif]`/`[vid]`) → gere vídeo curto em loop ou faça em CSS (`@keyframes`) se for simples (brilho, pulso, rotação).

- Nomeie pelo id do wireframe e referencie com path relativo (`assets/{id}.png`).
- Ajuste `object-fit`, `object-position` e máscaras para encaixar no placeholder da etapa 3 — não mexa no layout aprovado.
- Gate: screenshot lado a lado.

---

## Etapa 5 — fontes (família + peso)

Objetivo: tipografia idêntica — é o último passo porque fonte errada mascara todos os outros erros.

- Para cada classe tipográfica (`.h1`, `.h2`, `.t2`, `.btn`, `.lnk`…), identifique: **família** (serifada? geométrica? grotesca? mono? display?), **peso**, estilo (itálico), `letter-spacing`, caixa (uppercase) e cor.
- Proponha 1–3 candidatas por família (Google Fonts ou fontes do sistema) e baixe os arquivos `.woff2` para `assets/fonts/` com `@font-face` no `styles.css` — sem `<link>` para CDN. Se o usuário preferir CDN, aí pode.
- Declare em custom properties: `--font-display`, `--font-body`, `--font-mono`.
- Gate final: screenshot lado a lado + lista das fontes escolhidas. Depois de aprovado, entregue o resumo: pasta, arquivos, como abrir (`open design-systems/<slug>/index.html`).

---

## Não fazer

- Não pular o wireframe nem juntar etapas "para ganhar tempo".
- Não avançar sem aprovação explícita.
- Não "melhorar" o design da reference (trocar cores, endireitar elementos inclinados, padronizar espaçamentos): o alvo é **fidelidade**, não opinião.
- Não usar Tailwind, framework, bundler, dev server ou CDN de framework (a menos que o usuário peça React/Vite).
- Não colocar `<style>`, `<script>` ou `style="…"` inline no HTML.
- Não gerar markup em loop no JS.
- Não usar paths absolutos.
