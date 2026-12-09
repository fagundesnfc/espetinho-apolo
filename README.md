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

### Trocar emojis por fotos
Os espaços com classe `.foto` (prato do dia e cards) estão prontos para receber uma imagem:
coloque o arquivo numa pasta `fotos/` e troque o emoji por `<img src="fotos/prato.jpg" alt="...">`
(nos cards, adicione um campo `foto` no array `PRATOS` e use-o no `innerHTML`).
