# Calendário 2027 Ilustrado para colorir

Landing page do calendário 2027 desenhado à mão por @brubregas: 12 ilustrações para colorir, uma palavra de intenção por mês.

A página é um único ficheiro, `index.html`, sem dependências nem passo de build. As imagens estão embutidas no próprio HTML.

## Links de pagamento

Os botões de compra usam links de pagamento do Stripe, configurados no início do `<script>` em `index.html`:

```js
const STRIPE_LINKS = {
  impresso: "https://buy.stripe.com/...",
  digital: "https://buy.stripe.com/..."
};
```

Para trocar um link, edite esse bloco e faça commit.

## Publicação

O site é publicado pelo GitHub Pages a partir da branch `main` (pasta raiz). Cada commit na `main` atualiza o site em cerca de um minuto.

Para ver localmente, basta abrir `index.html` no navegador.
