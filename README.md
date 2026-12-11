# Blog de fargonemaciel

Blog estático feito com [Quarto](https://quarto.org/) e publicado no GitHub Pages.

## Publicar um post

Crie `posts/AAAA-MM-DD-titulo/index.qmd`, por exemplo `posts/2026-12-11-meu-post/index.qmd`, com este cabeçalho:

```yaml
---
title: "Título do post"
date: 2026-12-11
categories:
  - categoria
---
```

Escreva o conteúdo abaixo do cabeçalho e envie as alterações para `main`. A GitHub Action em `.github/workflows/publish.yml` renderiza o site e publica automaticamente.

Para visualizar localmente, instale o Quarto e execute `quarto preview` na raiz do repositório.

## Configuração do GitHub Pages

Em **Settings → Pages**, selecione **GitHub Actions** como origem de publicação.
