# Terra Axial — Tela de Carregamento

Estrutura estática preparada para hospedagem no GitHub Pages e incorporação em iframe.

## Estrutura

```text
terra-axial-loading-github/
├── index.html
├── .nojekyll
├── iframe-tumblr.html
├── README.md
└── assets/
    ├── css/
    │   ├── axial-core.css
    │   └── axial-loading.css
    └── js/
        ├── axial-routes.js
        └── axial-loading.js
```

## Publicar no GitHub Pages

1. Crie um repositório público no GitHub.
2. Envie todos os arquivos desta pasta para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`.
6. Salve e use o endereço exibido pelo GitHub Pages.

Formato esperado:

```text
https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/
```

## Incorporar no Tumblr

Abra `iframe-tumblr.html`, substitua `USUARIO` e `REPOSITORIO`, e copie o iframe para o local permitido pelo tema do Tumblr.

## Arquivos compartilhados

- `axial-core.css`: paleta, fontes, variáveis e reset reutilizáveis.
- `axial-routes.js`: rotas oficiais compartilhadas por todas as páginas.
- `axial-loading.css`: aparência exclusiva da abertura.
- `axial-loading.js`: vídeos, frases, recuperação, áudio e transições.

## Comportamento em iframe

O botão de acesso usa `target="_top"` e uma rotina de navegação superior. Assim, a página oficial da Terra Axial é aberta fora do iframe, evitando que o Tumblr seja carregado dentro do próprio quadro.

## Observação sobre mídia

Os vídeos e o logo continuam hospedados externamente no Imgur. Para máxima estabilidade futura, eles podem ser baixados e movidos para uma pasta local `assets/media/`, atualizando os caminhos no `index.html`.
