# Gasoline Burger — Cardápio digital

Site estático (HTML, CSS e JS puros) com o cardápio da Gasoline Burger. Na abertura, o emblema se monta como um motor, dá a partida e solta fumaça pelos escapamentos.

## Publicar
Repositório ligado à Vercel: cada commit na branch `main` republica o site sozinho. Não há build (preset **Other**, Root Directory `./`).

## Estrutura
- `index.html` — página inteira. Os itens e preços ficam no `<script>` do fim do arquivo, nas listas `B` (burgers), `P` (porções) e `R` (bebidas, drinks e sobremesas).
- `assets/` — emblema em peças (`p-*.webp`), fotos dos itens (`t/`), faixas das categorias (`ban-*.webp`), logo e imagem de compartilhamento (`og.jpg`).
- `vercel.json` — URLs limpas e cache longo para `assets/`.

## Trocar preços ou itens
Edite as listas no fim do `index.html`. Cada item é `['Nome','Descrição','29,50','nome-da-foto','Selo opcional']`.
