# Identidade visual do Catálogo de lotes — como manter

> Para quem atualiza o catálogo (`index.html` do repositório Lucas-Santa/catalogo-leilao).
> Aprovado pelo dono do catálogo em 10/12/2026. **Atualizar dados não pode mudar o visual.**

## Regra principal
O visual atual é uma **camada de CSS** chamada `IDENTIDADE VISUAL v2`, que fica no **fim do `<style>`** do `index.html`, entre os comentários:

```
/* ===== IDENTIDADE VISUAL v2 — NÃO REMOVER ===== ... */
...
/* ===== FIM IDENTIDADE VISUAL v2 ===== */
```

Na atualização de 10/12 o site voltou ao visual antigo porque o `index.html` foi regenerado a partir de um modelo que não tinha esse bloco. Para não acontecer de novo:

1. **Edite o `index.html` que já está no repositório** (lotes, lances, textos), em vez de recriar o arquivo do zero.
2. Se precisar regenerar o arquivo inteiro, **copie o bloco `IDENTIDADE VISUAL v2` do arquivo atual** (ou da seção "Bloco completo" abaixo) e cole-o logo antes do `</style>`, depois do CSS base.
3. Mantenha o link da fonte com os **quatro pesos**:
   `https://fonts.googleapis.com/css2?family=Schibsted+Grotesk:wght@500;600;700;800&display=swap`
4. **Não renomeie as classes** do HTML. A camada depende delas:
   `band, sum (div.p), tabs, tab-b, flt, #wd, grid, card, ph, rank, nota, kind, bd, meta, need (nl, b, ns), nums, mkt, obs, vist, warn, details/summary, sm, tags, tag (tag.cap), go, notes, empty, pane`.
   Lotes novos devem usar **a mesma marcação** dos cartões existentes.
5. Não coloque cor ou estilo inline (`style="..."`) nos cartões. Se um elemento novo precisar de estilo, use as variáveis abaixo.
6. Antes de publicar, confira no celular (cerca de 390 px de largura): fundo off-white, cartões brancos com borda, bloco verde-claro "VOCÊ PRECISA DE", aviso em âmbar e botão verde "Abrir lote ↗" na largura toda.

## Tokens (variáveis no `:root`)
| Variável | Claro | Escuro | Uso |
|---|---|---|---|
| `--bg` | #f5f6f3 | #0b1210 | fundo da página |
| `--card` | #ffffff | #121c18 | cartões, selects, aba ativa |
| `--soft` | #f1f4f1 | #18241f | caixas internas, detalhes, etiquetas |
| `--ink` | #14181a | #e8efeb | texto principal |
| `--mut` | #5d666b | #9fb0a8 | texto secundário |
| `--line` | #e3e7e3 | #24332c | bordas |
| `--acc` | #00a86b | #00a86b | destaque (marcadores, borda do bloco "precisa") |
| `--acc-solid` | #00804f | #00a86b | fundos verdes com texto branco (resumo, nota, botão) |
| `--acc-strong` | #007a4e | #2fd394 | texto verde (lucro, rótulo "VOCÊ PRECISA DE") |
| `--acc-bg` | #e6f5ee | #0f2a1f | fundo do bloco "Você precisa de" |
| `--warn-bg / --warn-ink / --warn-line` | #fff5e0 / #7a4b00 / #f2d39a | #2b2212 / #f3c97a / #4a3a1c | avisos (`.warn`) |

Regras de cor: texto branco só sobre `--acc-solid` (nunca sobre #00a86b no modo claro, que tem pouco contraste). Rosa não é mais usado. Aviso é sempre âmbar.

## Tipografia
Schibsted Grotesk: 800 para títulos (h1, h2, valores grandes), 700 para números e botão, 600 para abas, rótulos e resumos de detalhes, 500 para o texto corrido. No celular, o h1 fica em ~25 px (`clamp(25px,4.2vw,44px)`).

## Componentes
- **Topo:** resumo em grade 2+1 no celular (o bloco `.p` ocupa a linha toda), abas como seletor segmentado e filtros com o rótulo à esquerda.
- **Cartão:** branco, raio de 16 px, borda `--line` e sombra suave. Foto 16:10, com `#rank` escuro translúcido à esquerda e nota verde à direita.
- **"Você precisa de":** fundo `--acc-bg` e valor em 28 px/800. Nunca usar bloco preto.
- **Números:** lucro (2º item de `.nums`) em verde; `.mkt` em caixinhas `--soft` abaixo de uma linha tracejada.
- **Oficina / Conta completa:** `details` em caixa com seta, linha de toque de 46 px.
- **Abrir lote:** botão verde `--acc-solid`, largura total no celular, com "↗" posto via CSS. Não escreva a seta no texto.

## Bloco completo (copiar e colar antes de `</style>`)
```css
/* ===== IDENTIDADE VISUAL v2 — NÃO REMOVER =====
   Camada visual aprovada pelo dono do catálogo (10/12/2026).
   Ao regenerar este arquivo, mantenha este bloco inteiro no fim do <style>
   e o link da fonte com os pesos 500;600;700;800. Guia: IDENTIDADE-VISUAL.md */

:root{
  --bg:light-dark(#f5f6f3,#0b1210);
  --card:light-dark(#ffffff,#121c18);
  --soft:light-dark(#f1f4f1,#18241f);
  --ink:light-dark(#14181a,#e8efeb);
  --mut:light-dark(#5d666b,#9fb0a8);
  --line:light-dark(#e3e7e3,#24332c);
  --acc:#00a86b;
  --acc-strong:light-dark(#007a4e,#2fd394);
  --acc-bg:light-dark(#e6f5ee,#0f2a1f);
  --acc-solid:light-dark(#00804f,#00a86b);
  --warn-bg:light-dark(#fff5e0,#2b2212);
  --warn-ink:light-dark(#7a4b00,#f3c97a);
  --warn-line:light-dark(#f2d39a,#4a3a1c);
  --pink:var(--soft);
  --shadow:light-dark(0 1px 2px rgba(20,24,26,.06),0 0 0 rgba(0,0,0,0));
  --shadow-lg:light-dark(0 6px 24px -10px rgba(20,24,26,.18),0 0 0 rgba(0,0,0,0));
  --r:16px;
}
body{background:var(--bg)}

/* ---------- Cabeçalho ---------- */
header.band{padding-bottom:18px}
h1{font-size:clamp(25px,4.2vw,44px);line-height:1.12;letter-spacing:-.015em;max-width:24ch}
@media (min-width:760px){h1{max-width:30ch}}
.lead{font-size:15.5px;line-height:1.6;margin-top:6px}
.sum{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;margin-top:18px;max-width:640px}
.sum div{background:var(--acc-solid);border-radius:12px;padding:12px 14px}
.sum div.p{grid-column:1/-1;background:var(--card);color:var(--ink);border:1px solid var(--line)}
.sum b{font-size:22px;font-weight:800}
.sum span{display:block;font-size:13px;line-height:1.35;opacity:.92;margin-top:2px}
@media (min-width:760px){.sum{grid-template-columns:repeat(3,auto);justify-content:start}.sum div.p{grid-column:auto}}

/* Abas como controle segmentado */
.tabs{display:grid;grid-template-columns:1fr 1fr;gap:4px;padding:4px;background:var(--soft);border:1px solid var(--line);border-radius:14px;max-width:460px;margin-top:20px}
.tab-b{border:0;background:transparent;border-radius:10px;font-size:14.5px;white-space:nowrap;font-weight:600;padding:10px 8px;color:var(--mut)}
.tab-b[aria-selected=true]{background:var(--card);color:var(--ink);box-shadow:0 1px 3px rgba(0,0,0,.12)}

/* Filtros: rótulos alinhados numa coluna, campos largos */
.flt{display:grid;grid-template-columns:auto 1fr;gap:8px 12px;margin-top:16px;align-items:center;max-width:520px}
#wd{display:contents}
.flt label{font-size:13.5px;font-weight:600;color:var(--mut)}
.flt select{width:100%;font-size:14.5px;font-weight:500;border-radius:12px;background-color:var(--card);border:1px solid var(--line);box-shadow:var(--shadow);padding:10px 12px}
@media (min-width:760px){.flt{display:flex;max-width:none}#wd{display:inline-flex}.flt select{width:auto}}

/* ---------- Grade e cartões ---------- */
.grid{gap:20px}
.card{background:var(--card);border-radius:var(--r);border:1px solid var(--line);box-shadow:var(--shadow-lg)}
.ph{aspect-ratio:16/10}
.rank,.nota{top:12px;border-radius:10px;font-size:15px;padding:4px 10px;box-shadow:0 2px 8px rgba(0,0,0,.25)}
.rank{left:12px;background:rgba(10,12,14,.82);backdrop-filter:blur(4px)}
.nota{right:12px;background:var(--acc-solid);font-size:19px}
.kind{left:12px;bottom:12px;border-radius:8px;padding:3px 9px;backdrop-filter:blur(4px)}
.bd{padding:16px 18px 18px;gap:10px}
h2{font-size:20px;font-weight:800;letter-spacing:-.01em}
h2 small{display:inline-block;font-size:14px;font-weight:500;margin-left:2px}
.meta{font-size:13.5px;line-height:1.45}
.meta+.meta{margin-top:-6px}

/* Bloco "Você precisa de" — destaque sem peso de bloco preto */
.need{background:var(--acc-bg);color:var(--ink);border:1px solid color-mix(in srgb,var(--acc) 30%,transparent);border-radius:12px;padding:12px 14px;margin:4px 0 0}
.need .nl{font-size:12.5px;font-weight:600;letter-spacing:.04em;text-transform:uppercase;color:var(--acc-strong);opacity:1}
.need b{font-size:28px;font-weight:800;color:var(--ink)}
.need .ns{color:var(--mut);opacity:1}

/* Números principais */
.nums{gap:8px;margin:2px 0 0}
.nums div{border-top:0;background:transparent;padding:0}
.nums b{font-size:17px;font-weight:700}
.nums div:nth-child(2) b{color:var(--acc-strong)}
.nums span,.mkt span{display:block;font-size:12.5px;line-height:1.3;margin-top:2px}
.mkt{gap:8px;padding-top:10px;border-top:1px dashed var(--line)}
.mkt div{background:var(--soft);border-radius:10px;padding:8px 10px}
.mkt b{font-size:15.5px;font-weight:700}

.obs,.vist{font-size:14.5px;line-height:1.55}
.warn{background:var(--warn-bg);color:var(--warn-ink);border:1px solid var(--warn-line);border-radius:10px;padding:8px 12px;font-size:13.5px;line-height:1.45}

/* Detalhes recolhíveis com cara de botão */
details{border:1px solid var(--line);border-radius:12px;background:var(--soft)}
details+details{margin-top:-2px}
summary{list-style:none;display:flex;align-items:center;justify-content:space-between;gap:10px;min-height:46px;padding:0 14px;font-weight:600;font-size:14.5px}
summary::-webkit-details-marker{display:none}
summary::after{content:"";width:8px;height:8px;border-right:2px solid var(--mut);border-bottom:2px solid var(--mut);transform:rotate(45deg);margin-top:-4px;transition:transform .15s;flex:none}
details[open] summary::after{transform:rotate(225deg);margin-top:4px}
details table,details .sm{margin:0 14px 12px;width:calc(100% - 28px)}
td{padding:7px 0;font-size:14px}
tr:last-child td{border-bottom:0}

.tags{gap:6px}
.tag{background:var(--soft);border:1px solid var(--line);color:var(--ink);font-weight:500;padding:3px 10px}
.tag.cap{border-style:dashed;color:var(--mut)}

/* Botão principal */
.go{align-self:stretch;text-align:center;background:var(--acc-solid);color:#fff;border-radius:12px;font-weight:700;padding:13px 18px;margin-top:6px}
.go::after{content:" \2197"}
@media (min-width:760px){.go{align-self:flex-start}}

/* Notas finais */
.notes{border-top:0}
.notes>*{max-width:760px}
.notes h3{font-size:19px}
.notes ul{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:16px 18px 16px 34px;font-size:14.5px;line-height:1.6;color:var(--ink)}
.notes li{margin:6px 0}
.notes li::marker{color:var(--acc)}
/* ===== FIM IDENTIDADE VISUAL v2 ===== */
```
