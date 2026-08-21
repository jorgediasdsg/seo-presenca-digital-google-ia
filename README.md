# Checklist de Presenca Digital, Google, SEO e IA

Tutorial pratico para preparar um site comercial para ser encontrado por Google, Google Maps, redes sociais e sistemas baseados em IA.

Este projeto nasceu como um roteiro reutilizavel para lancamento de sites. Ele cobre SEO tecnico, SEO local, Search Console, sitemap, robots, dados estruturados, Google Business Profile, Analytics, Open Graph, acessibilidade, performance e `llms.txt`.

## Para quem serve

- Sites institucionais de negocios locais.
- Landing pages comerciais.
- Sites estaticos publicados em Cloudflare Pages, GitHub Pages, Netlify ou hospedagens similares.
- Projetos que precisam sair do "site no ar" para uma presenca digital mensuravel.

## O que voce encontra aqui

- [Tutorial passo a passo](docs/tutorial-seo-google-ia.md)
- [Checklist completo](docs/checklist-presenca-digital.md)
- [Prompt base reutilizavel](docs/prompt-base.md)
- [Exemplos de arquivos tecnicos](examples/)

## Principio central

Nao queremos apenas colocar um site no Google.

Queremos construir um fluxo em que:

**Cliente pesquisa -> Google entende -> site aparece -> cliente confia -> cliente entra -> cliente chama -> conseguimos medir a conversao.**

E, em paralelo:

**Conteudo estruturado -> mecanismos compreendem melhor a empresa -> Google e sistemas baseados em IA encontram informacoes claras e consistentes sobre o negocio.**

## Privacidade e seguranca

Este repositorio e publico e usa apenas exemplos genericos.

Nao inclua aqui:

- IDs reais de GA4, GTM, Google Ads ou Meta Pixel.
- Token de Cloudflare, GitHub ou qualquer servico.
- Account ID de Cloudflare.
- Telefone, e-mail, endereco ou dominio de cliente real sem autorizacao.
- Dados de acesso ao Search Console, Analytics ou Google Business Profile.

Use placeholders como:

```text
https://example.com
G-XXXXXXXXXX
GTM-XXXXXXX
+55 (00) 00000-0000
Nome da Empresa
Cidade e Regiao
```

## Ordem recomendada

1. Definir identidade, servicos, regiao atendida e proposta principal.
2. Revisar title, meta description, H1/H2/H3 e conteudo visivel.
3. Criar `robots.txt`, `sitemap.xml` e `llms.txt`.
4. Adicionar dados estruturados JSON-LD.
5. Configurar Open Graph, favicon e imagem de compartilhamento.
6. Preparar CTA, WhatsApp, telefone clicavel e provas de confianca.
7. Instalar GA4/GTM e medir conversoes.
8. Publicar, validar HTTPS e testar mobile.
9. Configurar Search Console e enviar sitemap.
10. Criar/revisar Google Business Profile.

## Licenca

MIT. Use, adapte e melhore.
