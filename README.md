# Espetinho Apólo — site

Site do **Espetinho Apólo** (restaurante e self-service em Cidade São Mateus – SP).
HTML puro: um único `index.html` com CSS e JS embutidos, sem build. Publicado no GitHub Pages.

## Onde editar (tudo no `index.html`)

| O quê | Onde |
|---|---|
| Cardápio da semana (prato do dia) | `<script>` → array `SEMANA` |
| Refeições (cards) | `<script>` → array `PRATOS` |
| Horário ("Aberto agora") | `<script>` → `ABRE` e `FECHA` |
| WhatsApp, Pix, endereço, links | bloco `<header class="topo">` e rodapé |
| Cores e fontes | `:root` no `<style>` |
| Título, descrição, Open Graph | `<head>` (imagem de compartilhamento: `og.png`) |

### Fotos
As fotos dos pratos ficam em `fotos/` (WebP, 720×720). Para trocar uma foto, substitua o arquivo
mantendo o mesmo nome, ou mude o campo `foto` do prato nos arrays `SEMANA` / `PRATOS`.
O card de Massas usa o campo `fotos` (lasanha, canelone e nhoque).
O logo está em `logo.webp` / `logo.png`.
