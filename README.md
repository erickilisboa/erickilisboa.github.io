# erickilisboa.github.io

Site pessoal do Ericki, feito com [Astro](https://astro.build) e publicado no GitHub Pages pelo GitHub Actions a cada push na branch `main`.

## Como postar um texto novo

Crie um arquivo Markdown em `src/pages/posts/`, por exemplo `src/pages/posts/meu-texto.md`:

```markdown
---
layout: ../../layouts/Post.astro
title: Título do texto
slug: meu-texto
date: "2026-12-25"
description: Uma frase resumindo o texto.
---

Escreva aqui, em Markdown mesmo.
```

O nome do arquivo vira o endereço: `meu-texto.md` fica em `/posts/meu-texto/`. O campo `slug` precisa ser igual ao nome do arquivo, sem o `.md`. Ao fazer commit e push, o site se atualiza sozinho em um ou dois minutos.

## Rodando no seu computador

```sh
npm install
npm run dev
```

Isso abre o site em `http://localhost:4321` para você ver antes de publicar.
