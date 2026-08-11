# Distrital 1950 — Painel de resultados

Painel de acompanhamento comercial da Distrital 1950 (Linha Dinâmica).
Fechamento de **Julho/2026** e proposta de meta para **Agosto/2026**.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | Painel interativo — filtro por setor, tabelas ordenáveis, campo de busca |
| `compativel.html` | Mesma informação sem JavaScript — para aparelhos antigos ou navegadores restritos |
| `robots.txt` | Pede aos buscadores que não indexem a página |
| `logo-eurofarma.png` | Logotipo oficial — **você precisa adicionar este arquivo** |

## Logotipo

Os dois painéis procuram um arquivo chamado `logo-eurofarma.png` na raiz do
repositório. Pegue o arquivo oficial no manual de marca da empresa (fundo
transparente, altura mínima de 70 px) e suba com esse nome exato.
Enquanto ele não existir, o painel exibe uma marca provisória no lugar —
o restante do layout funciona normalmente.

## Link direto por setor

Cada rep pode salvar um endereço que já abre no setor dele — basta acrescentar
`#s=` mais o código do setor ao final do link:

| Setor | Final do link |
|---|---|
| Distrital inteira | `#s=todos` |
| Deborah | `#s=1177` |
| Donizete | `#s=2157` |
| Erika | `#s=1187` |
| Fanny | `#s=4808` |
| Jefferson | `#s=4127` |
| Narriman | `#s=2117` |
| Nathália | `#s=1155` |
| Nathany | `#s=4851` |
| Thiago | `#s=1136` |
| Viviane | `#s=1137` |

Exemplo: `.../euro/#s=1136` abre direto no setor do Thiago.

## Como atualizar no mês seguinte

1. Substituir `index.html` e `compativel.html` pelos arquivos novos.
2. Fazer commit na branch `main`.
3. O GitHub Pages republica sozinho em 1 a 2 minutos. O endereço não muda.

## Conteúdo

Venda do mês, meta de agosto por setor, ranking da equipe, PPR ESC/ODT,
franquias de produto, marcas que puxam e derrubam, YTD, provedores,
lojas das grandes redes e bricks.

Fonte: base MDTR (sell-out), valores em R$ PPP.

---
Uso interno. Não divulgar fora da equipe.
