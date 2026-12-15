# TAVARDT Portugal SEO Guard Action: Prevenção de Regressões de SEO em CI/CD

[![TAVARDT](https://img.shields.io/badge/TAVARDT-Diagn%C3%B3stico%20T%C3%A9cnico-5b3cf5.svg)](https://tools.tavardt.com/pt/meta-tags/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

***

Auditor estático de HTML e prevenção automatizada de regressões de pesquisa em pipelines CI/CD desenvolvida pela **TAVARDT Portugal**, concebida para proteger publicações em produção (Next.js SSG, Astro, Hugo, Gatsby, Nuxt, Vite) contra quebras silenciosas de tráfego orgânico.

Em pipelines de entrega contínua, diretivas `noindex` de ambiente de testes, ligações canonical em falta ou meta descrições vazias podem chegar a produção sem aviso. O SEO Guard inspeciona todos os ficheiros HTML antes da publicação e trava o processo perante erros críticos.

***

## Capacidades Principais e Controlos de Auditoria

* **Defesa contra Noindex Acidental**: Trava a publicação imediatamente se `<meta name="robots" content="noindex">` passar para o HTML de produção.
* **Integridade da Etiqueta Canonical**: Verifica a existência e o preenchimento válido de `href` em `<link rel="canonical">`.
* **Controlo de Title e Meta Description**: Valida comprimentos recomendados (10 a 70 carateres para `<title>`, 40 a 165 para descrições) e bloqueia etiquetas vazias.
* **Validação OpenGraph e Partilha Social**: Audita `og:title` e `og:image` para pré-visualizações corretas no LinkedIn, WhatsApp e X.
* **Acessibilidade de Imagens e Dados Estruturados**: Sinaliza elementos `<img>` sem atributo `alt` e valida a sintaxe JSON de blocos Schema.org (`application/ld+json`).

***

## Guia de Implementação e Utilização em CI/CD

### 1. Workflow no GitHub Actions (`.github/workflows/deploy.yml`)

```yaml
name: Production Build & SEO Audit

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run TAVARDT SEO Guard
        uses: TAVARDT-Portugal/seo-guard-action-pt@v1
        with:
          html-dir: './out'
          fail-on-error: 'true'
```

### 2. Execução Local via CLI

```bash
node guard.js ./out
node --test test.js
```

***

[Mantido pela Engenharia da TAVARDT Portugal.](https://ag.tavardt.com/pt/)
