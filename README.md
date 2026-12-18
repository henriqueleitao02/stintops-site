# StintOps — Website corporativo

Site estático (HTML + CSS + JS, sem dependências nem build). Abre-se com qualquer servidor estático ou pode ser publicado tal como está (GitHub Pages, Netlify, Vercel, Railway).

## Estrutura

```
index.html        Homepage
produto.html      Funcionalidades, ecrãs, como funciona, pensado para a box
sobre.html        História, missão, valores, equipa
faq.html          Perguntas frequentes
contactos.html    Formulário (demonstração / subscrição / outro)
privacidade.html  Política de privacidade
assets/css/style.css   Estilos de todas as páginas
assets/js/main.js      Cabeçalho, rodapé, menu móvel e formulários (editar aqui o que é comum)
assets/img/            Logótipo, favicon e capturas da app (app-*.jpg)
entrega/               Documento do exercício: site map, CTA e copy da homepage
```

## Ver localmente

```bash
python3 -m http.server 8080
```

Depois abrir http://localhost:8080. A porta 8080 é a que a API local aceita para o formulário de contacto. Para o formulário guardar pedidos, a API do MVP tem de estar a correr em `http://127.0.0.1:8000` (ver o README do `stintops-mvp`). Sem a API, o formulário diz que o pedido não foi guardado.

## Antes de publicar

- [ ] Domínio final: trocar `dominio-por-confirmar.invalid` em `sitemap.xml`, indicar o sitemap em `robots.txt` e voltar a pôr `canonical` e `og:image`.
- [ ] Formulário: definir `formEndpoint` de produção em `assets/js/main.js` e acrescentar a origem do site a `STINTOPS_SITE_ORIGINS` na API. A API publicada tem de ter o endpoint `/api/public/contact/`.
- [ ] Email da equipa, se for para mostrar (hoje não aparece em nenhuma página).
- [ ] Fotografias da equipa em `sobre.html` (hoje: iniciais).
- [x] Diagrama atualizado em `entrega/sitemap_2026-12-10.svg`.
- [ ] Trocar as capturas em `assets/img/app-*.jpg` se a interface mudar. São capturas da app local (1600×1000) com uma prova de exemplo.
