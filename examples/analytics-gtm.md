# Exemplo generico de GA4, GTM e eventos de conversao

Use placeholders. Nunca publique IDs reais de clientes em repositorio publico.

## GA4 direto

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

## GTM

```html
<script>
(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','GTM-XXXXXXX');
</script>
```

```html
<noscript>
  <iframe src="https://www.googletagmanager.com/ns.html?id=GTM-XXXXXXX"
    height="0" width="0" style="display:none;visibility:hidden"></iframe>
</noscript>
```

## Links rastreaveis

```html
<a href="https://wa.me/5500000000000?text=Ola,%20vim%20pelo%20site" data-track="click_whatsapp">
  Falar pelo WhatsApp
</a>

<a href="tel:+5500000000000" data-track="click_phone">
  Ligar agora
</a>
```

## JavaScript de eventos

```js
document.querySelectorAll("[data-track]").forEach(function (el) {
  el.addEventListener("click", function () {
    var eventName = el.getAttribute("data-track");
    var eventLabel = el.getAttribute("href") || el.textContent.trim();

    if (typeof window.gtag === "function") {
      window.gtag("event", eventName, {
        event_category: "conversion",
        event_label: eventLabel
      });
    }

    window.dataLayer = window.dataLayer || [];
    window.dataLayer.push({
      event: eventName,
      event_category: "conversion",
      event_label: eventLabel
    });
  });
});
```

## Cuidado com duplicacao

Se voce instalar GA4 direto no codigo e tambem criar uma Google tag com o mesmo Measurement ID dentro do GTM, pode duplicar pageviews.

Escolha um dos caminhos:

- GA4 direto no codigo + GTM para eventos futuros.
- GTM gerenciando tambem a Google tag principal.

Documente a escolha no projeto privado.
