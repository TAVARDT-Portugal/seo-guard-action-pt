<p align="center">
  <a href="https://tools.tavardt.com/pt/verificador-meta-tags-seo/">
    <img src="https://ag.tavardt.com/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# SEO Guard Action: Prevenção de Regressões de SEO em CI/CD

[![Technical Audit](https://img.shields.io/badge/TAVARDT-Diagn%C3%B3stico%20T%C3%A9cnico-5b3cf5.svg)](https://tools.tavardt.com/pt/verificador-meta-tags-seo/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

***

Auditor estático de HTML pronto para produção e guardião automatizado de SEO em pipelines CI/CD desenvolvido pela **TAVARDT Portugal**, concebido para proteger publicações web (Next.js SSG, Astro, Hugo, Gatsby, Nuxt, Vite) contra quebras silenciosas de tráfego orgânico.

Para evitar desindexação catastrófica nos motores de pesquisa, integre esta Action diretamente no workflow de publicação antes do envio dos ficheiros. A verificação automática bloqueia fugas de `noindex` de testes, ligações canonical partidas e metadados em falta.

***

## Capacidades Centrais e Arquitetura Defensiva

* **Defesa contra Noindex Acidental**: Trava a publicação imediatamente se `<meta name="robots" content="noindex">` passar para o HTML de produção.
* **Integridade da Etiqueta Canonical**: Verifica a existência e o atributo `href` válido em `<link rel="canonical">` em todas as páginas exportadas.
* **Controlo de Title e Meta Description**: Valida comprimentos recomendados (10 a 70 carateres para `<title>`, 40 a 165 para descrições) e rejeita etiquetas vazias.
* **Validação OpenGraph e Partilha Social**: Audita `og:title` e `og:image` para garantir pré-visualizações corretas no LinkedIn, WhatsApp e X.
* **Acessibilidade de Imagens e Schema.org**: Sinaliza elementos `<img>` sem atributo `alt` e valida a sintaxe JSON de dados estruturados (`application/ld+json`).

***

## Vetores de Risco e Impacto Operacional

Publicar builds estáticos sem barreiras automatizadas de SEO expõe as organizações a quedas súbitas de posicionamento e falhas em partilhas sociais. O SEO Guard mitiga quatro riscos críticos:

* **Fuga de Noindex de Testes**: Diretivas de pré-produção enviadas para produção removem o domínio do Google e do Bing silenciosamente.
* **Canonical em Falta ou Partido**: Indexação duplicada e diluição de autoridade orgânica entre URLs com e sem barra final.
* **Perda de Metadados em Refatorações**: Atualizações de modelos que removem `<title>` ou `<meta name="description">`, prejudicando o CTR orgânico.
* **Dados Estruturados JSON-LD Inválidos**: Erros de sintaxe em blocos Schema.org que invalidam resultados enriquecidos na pesquisa.

***

## Guia de Implementação e Integração

Adicione o passo de verificação em `.github/workflows/deploy.yml` logo após o comando de compilação estática:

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

### Execução Local via CLI

```bash
node guard.js ./out
node --test test.js
```

***

## Perguntas Técnicas Frequentes

### Por que razão o SEO Guard trata meta robots noindex como falha crítica?

Uma única diretiva noindex de ambiente de testes publicada por engano pode remover páginas principais ou todo o domínio do índice do Google em poucos dias.

### Esta Action funciona com Next.js static export, Astro e Hugo?

Sim. O SEO Guard analisa qualquer pasta HTML exportada (como ./out, ./dist ou ./build) sem extensões específicas de framework nem chamadas externas.

### Como são tratadas páginas 404 e redirecionamentos na auditoria?

Páginas 404 padrão, ficheiros _not-found, ficheiros de verificação e redirecionamentos meta-refresh são excluídos automaticamente para evitar falsos positivos.

### Posso executar o SEO Guard sem bloquear o pipeline por avisos?

Sim. Erros críticos (title em falta, noindex acidental, JSON-LD inválido) travam o build quando fail-on-error é true, enquanto recomendações ficam registadas como avisos.

### Como verificar os metadados das páginas publicadas após a entrega?

Combine esta verificação de CI/CD com a ferramenta online Verificador de Meta Tags SEO da TAVARDT Portugal para auditar respostas HTTP em tempo real.

***

## Ligações Úteis

* **Portal Corporativo:** https://ag.tavardt.com/pt/
* **Verificador de Meta Tags SEO:** https://tools.tavardt.com/pt/verificador-meta-tags-seo/
* **Suite de Diagnósticos:** https://tools.tavardt.com/pt/
* **Contacto Técnico:** https://ag.tavardt.com/pt/contactos/

***

### Licença
Distribuído sob a Licença MIT. Consulte [LICENSE](LICENSE) para mais detalhes.

***

© 2026 TAVARDT. Todos os direitos reservados.
