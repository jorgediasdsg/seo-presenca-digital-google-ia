# Tutorial SEO para Google, Presenca Digital e IA

Este tutorial transforma um checklist de SEO em um processo completo de lancamento e presenca digital para sites comerciais.

O objetivo e deixar o site pronto para:

- Ser rastreado por mecanismos de busca.
- Ser compreendido por Google e sistemas baseados em IA.
- Aparecer corretamente quando compartilhado em redes sociais.
- Gerar oportunidades comerciais por WhatsApp, telefone ou formulario.
- Medir conversoes importantes.

## 1. Comece pela identidade do negocio

Antes de mexer em meta tags ou Search Console, defina:

- Nome da empresa.
- O que ela faz.
- Servicos ou produtos principais.
- Cidade e regiao atendida.
- Publico atendido.
- Diferencial real.
- Prova de confianca disponivel.

Exemplo de frase ruim para H1:

```text
Transformando sonhos em realidade.
```

Exemplo melhor:

```text
Construcao e reformas residenciais e comerciais em Florianopolis e regiao.
```

O H1 deve explicar o negocio de forma direta. Frases abstratas podem funcionar em campanha, mas atrapalham a compreensao por mecanismos de busca e por visitantes.

## 2. Otimize cada pagina

Cada pagina importante deve ter:

- Um unico H1.
- `title` unico e descritivo.
- `meta description` clara.
- URL amigavel.
- Headings organizados.
- Conteudo visivel com servicos, regiao e chamada para acao.
- Imagens com `alt` descritivo.

Exemplo:

```html
<title>Construcao e Reformas em Florianopolis | Nome da Empresa</title>
<meta name="description" content="Construcao, reformas residenciais e comerciais em Florianopolis e regiao. Solicite seu orcamento pelo WhatsApp.">
```

Use palavras-chave naturalmente. Nao repita termos artificialmente.

## 3. Crie arquivos de descoberta

### `robots.txt`

Arquivo em `https://example.com/robots.txt`:

```text
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap.xml
```

Ele informa que o site pode ser rastreado e aponta o sitemap.

### `sitemap.xml`

Arquivo em `https://example.com/sitemap.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/</loc>
    <lastmod>2026-08-21</lastmod>
    <changefreq>monthly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://example.com/politica-de-privacidade/</loc>
    <lastmod>2026-08-21</lastmod>
    <changefreq>yearly</changefreq>
    <priority>0.3</priority>
  </url>
</urlset>
```

Inclua apenas paginas canonicas e relevantes.

### `llms.txt`

`llms.txt` e uma convencao emergente para resumir o site para ferramentas de IA. Ele nao substitui sitemap, robots, Schema.org ou Search Console.

Arquivo em `https://example.com/llms.txt`:

```markdown
# Nome da Empresa

> Empresa de servicos em Cidade e Regiao, especializada em servico principal, servico secundario e atendimento comercial pelo WhatsApp.

Site oficial: https://example.com/

## Servicos

- Servico principal.
- Servico secundario.
- Consultoria ou atendimento especializado.

## Regiao atendida

- Cidade principal.
- Regiao metropolitana.

## Paginas importantes

- Home: https://example.com/
- Contato: https://example.com/contato/
- Politica de Privacidade: https://example.com/politica-de-privacidade/
```

## 4. Adicione dados estruturados JSON-LD

Para negocios locais, use tipos como:

- `LocalBusiness`
- `ProfessionalService`
- `HomeAndConstructionBusiness`
- `GeneralContractor`
- `Service`
- `FAQPage`
- `BreadcrumbList`

Exemplo generico:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Nome da Empresa",
  "url": "https://example.com/",
  "telephone": "+5500000000000",
  "image": "https://example.com/assets/og-cover.jpg",
  "logo": "https://example.com/assets/logo.png",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Cidade",
    "addressRegion": "UF",
    "addressCountry": "BR"
  },
  "areaServed": ["Cidade", "Regiao atendida"],
  "makesOffer": [
    {
      "@type": "Offer",
      "itemOffered": {
        "@type": "Service",
        "name": "Servico principal"
      }
    }
  ]
}
</script>
```

Use apenas informacoes verdadeiras. Dados estruturados devem refletir o conteudo visivel da pagina.

## 5. Crie conteudo que responda duvidas reais

Perguntas frequentes ajudam usuarios, mecanismos tradicionais e sistemas de IA.

Exemplos:

- Quanto custa contratar este servico?
- Quanto tempo leva?
- Quais cidades sao atendidas?
- A empresa atende clientes residenciais e comerciais?
- Como pedir orcamento?

Quando fizer sentido, marque a secao com `FAQPage`.

## 6. Prepare redes sociais e compartilhamento

Configure Open Graph:

```html
<meta property="og:type" content="website">
<meta property="og:locale" content="pt_BR">
<meta property="og:site_name" content="Nome da Empresa">
<meta property="og:title" content="Titulo de compartilhamento">
<meta property="og:description" content="Descricao curta do negocio.">
<meta property="og:url" content="https://example.com/">
<meta property="og:image" content="https://example.com/assets/og-cover.jpg">
<meta name="twitter:card" content="summary_large_image">
```

Tambem adicione:

- Favicon.
- Imagem de compartilhamento 1200 x 630.
- Links para redes oficiais.

## 7. Prepare conversao

O site precisa transformar visita em oportunidade.

Itens minimos:

- CTA principal acima da dobra.
- WhatsApp configurado com mensagem inicial.
- Telefone clicavel.
- CTA visivel no mobile.
- Regiao atendida clara.
- Servicos principais claros.
- Provas de confianca: fotos reais, projetos, depoimentos, avaliacoes, tempo de mercado ou certificacoes.

Exemplo de link rastreavel:

```html
<a href="https://wa.me/5500000000000?text=Ola,%20vim%20pelo%20site" data-track="click_whatsapp">
  Falar pelo WhatsApp
</a>

<a href="tel:+5500000000000" data-track="click_phone">
  Ligar agora
</a>
```

## 8. Instale Analytics e mensure conversoes

Use GA4 e, se quiser flexibilidade futura, Google Tag Manager.

IDs devem ficar no projeto privado ou em variaveis de ambiente, nunca em tutorial publico real de cliente.

Exemplo com placeholders:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

Para medir cliques:

```js
document.querySelectorAll("[data-track]").forEach(function (el) {
  el.addEventListener("click", function () {
    var eventName = el.getAttribute("data-track");
    if (typeof window.gtag === "function") {
      window.gtag("event", eventName, {
        event_category: "conversion",
        event_label: el.getAttribute("href") || el.textContent.trim()
      });
    }
    window.dataLayer = window.dataLayer || [];
    window.dataLayer.push({ event: eventName });
  });
});
```

Depois, no GA4:

1. Acesse Realtime.
2. Clique no WhatsApp e telefone do site.
3. Confirme os eventos `click_whatsapp` e `click_phone`.
4. Marque os eventos importantes como Key events.

## 9. Cuide da privacidade e LGPD

Inclua uma Politica de Privacidade com:

- Quem e a empresa.
- Quais dados podem ser tratados.
- Finalidades de uso.
- Ferramentas externas usadas, como WhatsApp, Analytics e Tag Manager.
- Direitos do titular pela LGPD.
- Canal de contato.

Se usar cookies de publicidade, remarketing ou rastreamento nao essencial, avalie banner/gestao de consentimento.

## 10. Publique e valide

Checklist de validacao pos-deploy:

```bash
curl -I https://example.com/
curl -I https://example.com/robots.txt
curl -I https://example.com/sitemap.xml
curl -I https://example.com/llms.txt
curl -I https://example.com/politica-de-privacidade/
```

Verifique tambem:

- HTTPS ativo.
- `www` redirecionando ou canonico definido.
- Sitemap carregando.
- Robots apontando para sitemap.
- Links internos sem 404.
- Mobile sem texto quebrado ou sobreposto.
- Imagens carregando.
- Eventos GA4 aparecendo.

## 11. Configure Google Search Console

1. Acesse Google Search Console.
2. Adicione propriedade do tipo Dominio.
3. Valide por registro DNS TXT.
4. Envie `https://example.com/sitemap.xml`.
5. Use Inspecao de URL nas paginas principais.
6. Solicite indexacao.

Paginas iniciais:

- Home.
- Paginas de servico.
- Pagina de contato.
- Politica de privacidade.

## 12. Configure Google Business Profile

Para negocio local, isso pode ser tao importante quanto o site.

Revise:

- Nome da empresa.
- Categoria principal.
- Categorias secundarias.
- Telefone.
- Site.
- Endereco ou area atendida.
- Horarios.
- Fotos reais.
- Servicos.
- Avaliacoes.

Mantenha nome, telefone e endereco consistentes entre site, Google Business Profile e redes sociais.

## 13. Evite erros comuns

- H1 generico demais.
- Title igual em todas as paginas.
- Meta description ausente.
- Sitemap com URLs erradas.
- `robots.txt` bloqueando o site.
- Dados estruturados com informacoes que nao aparecem na pagina.
- FAQ marcado com Schema mas invisivel ao usuario.
- Criar dezenas de paginas quase iguais trocando apenas o nome da cidade.
- Publicar IDs, tokens ou dados de cliente em repositorios publicos.
- Instalar GA4 direto e tambem outra Google tag igual dentro do GTM, duplicando pageviews.

## 14. Resultado esperado

Um site tecnicamente preparado para ser encontrado, compreendido e mensurado:

**Pesquisa -> compreensao -> aparicao -> confianca -> contato -> mensuracao.**
