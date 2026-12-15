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

Os links de pagamento são públicos por natureza e podem ficar no código. Nunca coloque chaves da API do Stripe (`sk_`, `rk_`, `whsec_`) neste repositório: num site estático, tudo o que está aqui fica visível para qualquer pessoa.

## Vendas

- **Impresso:** envio para Portugal, os países da União Europeia (4,80 €, até 7 dias úteis) e o Brasil (R$ 30, até 20 dias úteis). Os países permitidos e o frete são configurados no Payment Link do impresso, no Stripe.
- **Brasil:** os dois produtos são cobrados em reais, com Pix ou cartão: R$ 48 o digital e R$ 120 o impresso. Não há parcelamento.
- **Digital (PDF):** a página de confirmação do Payment Link mostra o link de download do PDF e a senha. Não há envio por email: quem perder o acesso escreve para bregas.arts@gmail.com, e o acesso fica garantido por 1 ano após a compra.

## Publicação

O site é publicado pelo GitHub Pages a partir da branch `main` (pasta raiz), no endereço **https://bregasarts.com**. Cada commit na `main` atualiza o site em cerca de um minuto.

O domínio é configurado pelo ficheiro `CNAME` na raiz do repositório e pelos registos de DNS na Wix. Não apague o `CNAME`.

Para ver localmente, basta abrir `index.html` no navegador.
