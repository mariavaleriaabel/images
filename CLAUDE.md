# Mava Studio — site (contexto para continuar o trabalho)

Site pessoal/hub de **Maria Valéria Abel** — Mava Studio: moda, pesquisa de tendências e IA aplicadas ao desenvolvimento de produto.
Idioma principal: **português (PT-BR)**, com botão **PT / EN** que traduz a página inteira.

---

## 1. Onde está tudo

| O quê | Onde |
|---|---|
| Repositório (fonte oficial) | `github.com/mariavaleriaabel/images` |
| Branch que vai para o ar (**Production Branch** na Vercel) | `claude/tender-ramanujan-GKxxk` (também é o branch padrão do repo) |
| Site no ar | https://mavastudio.vercel.app (projeto Vercel "mava.studio") |
| Branches de trabalho | `claude/mava-site-novo` e `claude/mava-portfolio` — hoje iguais ao de produção |
| `main` | versão antiga do site (junho/2026), não é usada pela Vercel |

**Como publicar uma mudança:** editar `index.html` (e/ou `assets/`), fazer commit e push para `claude/tender-ramanujan-GKxxk`. A Vercel publica sozinha em ~1–2 min.
**Para testar antes:** push para outro branch (ex.: `claude/mava-portfolio`) → a Vercel gera um deploy de *Preview* com link próprio, sem mexer no site no ar.

O site é **HTML estático, arquivo único** (`index.html` com CSS e JS embutidos). Não há build, framework nem dependências.

---

## 2. Arquivos

```
index.html              ← o site inteiro (CSS no <head>, script de tradução no fim do <body>)
vercel.json             ← { "cleanUrls": true }  (não usar a config antiga que redirecionava tudo para index.html: quebra as imagens)
.vercelignore           ← impede que este CLAUDE.md seja publicado
favicon.png             ← ícone da aba (marca "MaVA")
assets/
  logo-light.png        ← logo "MaVA / STUDIO" off-white, sem tagline (topo e rodapé)
  logo-dark.png         ← mesmo logo em preto
  logo-full-light.png   ← logo com "moving.artistic.visions.ahead." (não usado hoje; rodapé usa texto)
  icone.png             ← apple-touch-icon
  compartilhar.jpg      ← imagem de prévia ao compartilhar o link (og:image)
  capa.jpg              ← foto da abertura (figura em organza rosa/lilás com flores)
  retrato.jpg           ← retrato P&B da Maria Valéria
  servico-1/2/3.jpg     ← fotos dos serviços (silhuetas com flores)
  senso.png             ← marca "senso / before the obvious" em lavanda, fundo transparente
  projeto-porous.mp4    ← vídeo do Porous (720px, sem som, com marca d'água)
  projeto-porous.jpg    ← poster do vídeo
  projeto-dimora.jpg    ← foto do Dimora (1400px, com marca d'água)
DNA_farm.md, *.png/*.jpg na raiz ← restos do site antigo, não usados (mantidos por segurança)
```

---

## 3. Identidade visual (decisões aprovadas)

**Cores (tokens no `:root`)**
- Fundo principal taupe `#BDB6AE` · blocos off-white `#F2EEE8` · texto `#141210` · texto suave `#4A443F`
- **Acento: berry `#8A2D51`** (hover `#651E3A`). No CSS a variável ainda se chama `--tomato` por histórico — o valor é o berry.
- `--berry` = mesmo `#8A2D51`, usado nas anotações à mão.
- Senso: marrom `#401B13` + lavanda `#9195C1`.

**Tipografia (Google Fonts)**
- Títulos, menu, rótulos: **Hanken Grotesk** (grotesca estilo Helvetica), rótulos em caixa alta espaçada.
- Textos corridos, manifesto, citações: **EB Garamond** (serifa).
- Anotações à mão: **Reenie Beanie**.
- Tagline do rodapé: **Montserrat itálico** (`moving.artistic.visions.ahead.`), para combinar com o logo.

**Elementos**
- Logo: "MaVA / STUDIO" (geométrico, o "a" pequeno no alto). No topo, sem tagline e pequeno (40px desktop / 32px mobile).
- Estilo "caderno de sketch": setas e traços desenhados à mão (SVG), círculos rabiscados, sublinhado à mão — **todos em berry**, exceto o círculo em "Visions" e o sublinhado de "adiante." (off-white, porque ficam sobre fundo escuro/colorido).
- Formas orgânicas: fotos dos serviços em forma de "blob" (a mesma forma nas três); divisões de seção em ondas (SVG).
- Botões em pílula.
- Índices de seção no formato `(001)`, `(002)`…

**O que a Maria Valéria NÃO gostou (não repetir)**
- Polaroids/molduras com fita na abertura e na foto dela (foto dela: retângulo simples, sem fita).
- Fontes Cormorant e monoespaçada.
- Montserrat no manifesto (testado e revertido — manifesto fica em EB Garamond).
- Roxo do Canva Code / roxo da capa como acento geral (testado e revertido). Laranja/vermelho original foi substituído por berry.
- Anotação à mão atrás do título da abertura ("luz difusa" — removida).
- Seção "Como funciona" (removida).
- Logo antigo (M em pincelada) — substituído pelo "MaVA STUDIO".

---

## 4. Estrutura da página e textos atuais

Menu: Sobre · Portfólio · Serviços · Reports · FAQ · Contato · botão EN/PT

1. **Abertura** — foto `capa.jpg` em tela cheia; rótulo "MAVA STUDIO — MODA · PESQUISA · IA"; título "Moving Artistic Visions Ahead." ("Visions" circulado); botões "Conheça os serviços" e "Fale comigo". Anotações: "prompt → render", "organza translúcida" (com seta).
2. **(002) Manifesto** — "Toda coleção começa com uma visão. *Tecnologia não substitui o design. Ela amplia o que ele pode ser.*" + acrônimo M·A·V·A circulado (Moving / Artistic / Visions / Ahead).
3. **(003) Quem fala** — Maria Valéria · "Design, pesquisa e IA aplicada ao produto." · bio curta (escrita pelo Claude, ainda não aprovada formalmente) · retrato · números: 5 anos em desenvolvimento de produto / +12 coleções auxiliadas com inovação / +15 marcas / +100 designers treinados em IA · marcas: UDESC, Audaces, Grupo Soma, Cris Barros, Farm, Animale, Maria Filó, CSM, Universidade do Minho.
4. **(004) Portfólio** — "Projetos recentes."
   - **Porous** — (01) · Central Saint Martins · Coleção · "CORPO. CIDADE. MEMÓRIA." · "Camadas translúcidas e superfícies táteis que absorvem os vestígios do tempo, da paisagem e da memória, a partir de mapas." · capa em vídeo.
   - **Dimora** — (02) · Projeto autoral · Coleção · citação de Gladys Taber ("Old houses, I thought, do not belong to people ever, not really; people belong to them.") · "Uma coleção sobre deixar a casa: as rendas, colchas e roupas de cama da família transformadas em matéria de memória."
   - Botão "Pedir case completo" → WhatsApp com mensagem pronta. Aviso de direitos autorais (Lei 9.610/98) abaixo.
5. **(005) Serviços** — "Do conceito ao produto, com IA."
   - IA no desenvolvimento de produto → WhatsApp
   - Treinamento de IA para times de estilo → WhatsApp
   - Pesquisa de tendências sob medida → botão "Conheça a consultoria →" (hoje abre o WhatsApp; falta o link da consultoria)
6. **(006) Reports** — "Conhecimento pronto para aplicar."
   - Report de Prompts de Moda → Hotmart: https://hotmart.com/pt-br/marketplace/produtos/prompts-de-moda-essenciais-para-designers-criativos/F108520786B
   - **Senso — Report de Tendências**: capa no branding da Senso (marrom + lavanda), selo "Em breve". Texto: "A Senso é um observatório de tendências, uma empresa parceira. O report mensal é produzido pela Senso, não pela Mava Studio."
7. **(007) Perguntas frequentes** — 6 perguntas (contratação, porte das marcas, formato do treinamento, prazo, entrega dos reports, report mensal da Senso).
8. **(008) Contato** — "Vamos mover sua visão adiante." (fundo berry).
9. **Rodapé** — logo · "moving.artistic.visions.ahead." · "© 2026 Mava Studio · Todos os direitos reservados".

**Contatos (públicos no site)**
- WhatsApp: +55 48 99910-4584 → `https://wa.me/5548999104584`
- E-mail: mariavaleriaabel@gmail.com
- LinkedIn: https://www.linkedin.com/in/maria-val%C3%A9ria-abel/
- Instagram e TikTok: @mariavaleriabel

---

## 5. Tradução PT / EN — como funciona

- O HTML é escrito em português.
- No fim do arquivo há um `<script>` com `var EN = { "texto em português": "English text", ... }`.
- O script percorre os textos da página e troca os que estão no dicionário; também troca `alt` e `aria-label`. A escolha fica salva no `localStorage` (`mava-lang`).
- **Ao adicionar ou mudar qualquer texto, acrescente a tradução no `EN`** com a chave exatamente igual ao texto em português (sem espaços extras). Texto dividido por tags (ex.: `<em>`, `<span>`) é traduzido pedaço por pedaço.

---

## 6. Contexto do negócio (importante)

- **Mava Studio** é da Maria Valéria. A frase-assinatura é "Moving Artistic Visions Ahead" (as iniciais formam MAVA).
- **Senso** ("before the obvious") é um **observatório de tendências, empresa parceira** (que ela tem com uma sócia). O report de tendências é da Senso, **não é um report da Maria Valéria**. A sócia não aparece no site.
- Os serviços são vendidos por conversa no **WhatsApp**.
- Trabalhos para marcas são internos/confidenciais → não aparecem no portfólio.
- **Porous** é projeto da **Central Saint Martins (CSM)**. **Dimora** é **projeto pessoal/autoral**.

---

## 7. Proteção de direitos (abordagem combinada)

- Imagens e vídeo do portfólio em **resolução de tela** (nunca o original) e com **marca d'água discreta** "© Maria Valéria Abel · Mava Studio" no canto.
- `draggable="false"`, menu do botão direito desativado e `controlslist="nodownload"` no vídeo (só dificulta, não impede).
- Aviso legal (Lei 9.610/98) na seção Portfólio e "Todos os direitos reservados" no rodapé.
- **Case completo só sob pedido** (botão → WhatsApp); o documento completo nunca fica público.

---

## 8. Pendências

- [ ] Ano de cada projeto do portfólio (hoje sem ano).
- [ ] Link da consultoria / Senso (site ou Instagram) para o botão "Conheça a consultoria →".
- [ ] Link de venda do report da Senso quando sair (hoje "Em breve").
- [ ] Aprovação final da bio em "Quem fala".
- [ ] Opcional: domínio próprio (ex.: mavastudio.com.br no Registro.br, ligar na Vercel em Settings → Domains).
- [ ] Opcional: limpar arquivos do site antigo na raiz do repo.

---

## 9. Histórico resumido

1. Começou no Canva (sites gerados pela IA do Canva vêm como "Canva Code" e não eram editáveis) → migrado para código.
2. Visual evoluiu: P&B editorial → taupe + vermelho com colagem → abertura com foto em tela cheia, formas orgânicas e sketches → acento berry.
3. Site novo publicado em dez/2026 substituindo o antigo no mesmo endereço.
4. Adicionados: PT/EN, card da Senso, novo logo, portfólio (Porous e Dimora).

Ao trabalhar neste site: responder em português, mostrar a mudança antes de publicar quando for algo visual grande, e publicar no branch de produção só com o "ok" da Maria Valéria.
