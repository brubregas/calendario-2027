# Calendário 2027 para colorir — guia para agentes

Landing page de venda do calendário 2027 ilustrado da artista @brubregas (Bru Bregas Arts, Lisboa). Vende duas versões através de **Stripe Payment Links**. Não tem backend.

## Arquitetura
- Um único ficheiro, `index.html`, sem build nem dependências. CSS, JS e imagens (em base64) estão embutidos nele. O ficheiro tem cerca de 700 KB: **não o leia inteiro**. Procure com `grep -n -F` e leia só as linhas de que precisa.
- Publicado pelo GitHub Pages a partir da `main`, na raiz, com HTTPS obrigatório, no domínio próprio **https://bregasarts.com** (o `www` e o endereço antigo `brubregas.github.io/calendario-2027` redirecionam para ele). Cada merge na `main` vai para produção em cerca de 1 minuto.
- O ficheiro `CNAME` na raiz (conteúdo: `bregasarts.com`) liga o domínio ao site. **Não o apague** e não abra PRs de um fork desatualizado sem ele: sem este ficheiro o domínio deixa de funcionar.
- O DNS está na Wix (Domínios → Manage DNS Records): quatro registos A para `185.199.108.153`, `185.199.109.153`, `185.199.110.153` e `185.199.111.153`, um CNAME `www` → `brubregas.github.io` e o TXT `_github-pages-challenge-brubregas` que verifica o domínio na conta do GitHub. Não apague o TXT.
- Bilingue PT/EN. O PT está no HTML (`data-t="chave"`). O EN está no objeto de traduções dentro do `<script>`, com as mesmas chaves. Blocos longos (termos, privacidade) usam `data-lang="pt"` e `data-lang="en"`. **Qualquer mudança de texto tem de ser feita nas duas línguas.**
- Os links de pagamento estão em `STRIPE_LINKS`, no início do `<script>`. Se um link estiver vazio, o botão mostra o aviso `noLink`.

## Regras de negócio atuais
| | Impresso | Digital (PDF) |
|---|---|---|
| Preço | 26,90 € (no Brasil, R$ 120) | 12 € (no Brasil, R$ 48) |
| Envio | fixo: 4,80 € para PT e os 27 países da UE, R$ 30 para o Brasil (tarifa `shr_1Un07SHlx6fsePRQ69b07QE1`) | — |
| Entrega | em até 7 dias úteis (UE) ou 20 dias úteis (Brasil), a partir de 28/12/2026 (data de início dos envios) | link do Proton Drive com senha **só** na página de confirmação do Stripe (sem email automático nem manual); acesso garantido por 1 ano, a pedido por email |
| Payment Link | `plink_1Un07qHlx6fsePRQEJ2xcgkl` (`buy.stripe.com/6oUbJ1…`), preço `price_1Un03RHlx6fsePRQFMC97p82` | `plink_1UgSu9Hlx6fsePRQMu3fveZy` (`buy.stripe.com/4gM00j…`) |

- Desde 15/12/2026 o impresso também é enviado para o **Brasil**, por decisão da artista. O resto do mundo (EUA incluídos) compra **só o digital**.
- Quem compra do Brasil paga em **reais**, com Pix ou cartão: os preços têm `currency_options` em BRL e o Stripe escolhe a moeda pelo país do comprador. **Não há parcelamento**: o Stripe só o oferece a contas registadas no Brasil.
- O site mostra **reais a quem está no Brasil** e euros aos outros. A deteção é pelo fuso horário do aparelho (`BR_TZ`, sem rede nem cookies). Os preços mostrados estão em `SHOW` e são aplicados por `applyCurrency()` aos elementos com `data-price`, e ao `plusShip` em reais. Se mudar um preço, mude também `SHOW`. É só uma antecipação: quem decide a moeda do checkout é o Stripe, pelo país do comprador. O evento `buy_clicked` leva também `currency_shown` (`eur` ou `brl`).
- Um valor em `currency_options` **não pode ser alterado nem apagado** depois de gravado. Para mudar um preço em reais, crie um preço novo e um Payment Link novo, troque o link em `STRIPE_LINKS` e desative o link antigo. As tarifas de envio também não mudam: crie uma nova, com EUR como moeda principal e BRL como moeda extra. O conector do Stripe não lê nem cria tarifas de envio; isso faz-se no painel.
- No impresso, o comprador escolhe de **1 a 4 unidades** por pedido (era 1 a 20). O frete é fixo **por pedido**, não por unidade, e 4 calendários cabem no mesmo envio. O digital é sempre 1 unidade.
- O link antigo do impresso (`plink_1UgSIdHlx6fsePRQcHsfa83K`, 26,90 € + 4 €) foi substituído e está desativado. Os fretes antigos (`shr_1UgTBo…`, 4 €, e `shr_1Umzzt…`, só R$ 30) foram arquivados.
- Os dois Payment Links têm um campo obrigatório no checkout, `newsletter` ("Novidades por email? / News by email?", opções `sim` e `nao`, sem valor pré-escolhido). A resposta fica em cada sessão do Stripe (`custom_fields`). Só se envia newsletter a quem respondeu `sim`, com link para sair em cada email; a política de privacidade (PT e EN) explica isto. Se criar um Payment Link novo, copie este campo. Emails sobre a encomenda (envio, fatura, acesso ao PDF) não precisam deste consentimento.
- A frase de pagamento da secção "Como é" (`f6`) muda conforme o fuso horário do aparelho: quem está no Brasil (`BR_TZ`) vê cartão, Pix e Apple Pay; em Portugal (`PT_TZ`: Lisboa, Madeira, Açores) vê cartão, MB WAY e Apple Pay; os outros veem cartão e Apple Pay. Os textos estão em `PAY_TEXT` e são aplicados em `applyCurrency()`. O texto no HTML e em `EN.f6` é a versão "outros".
- Os chips de pagamento do site têm de corresponder ao que está ativo na conta: Cartão, MB WAY, Pix e Apple Pay. O Google Pay **não** está disponível.
- O preço, os países e o envio têm de estar iguais **no site e no Stripe**. Se mudar um, mude o outro.

## Conteúdo do site
- O calendário é todo em **português do Brasil**, em qualquer país de compra. O site diz isso nos dois cartões de compra (`lang1`, `lang2`), na dúvida `q5`/`a5` e na bolinha com a bandeira do Brasil da secção "Como é" (`f5`).
- A espiral do calendário impresso é **branca**. O mockup da secção "Como é" (imagem `.spread`, WebP com fundo transparente sobre a faixa preta) mostra a página de maio ("Cultivo"), tirada do PDF final, com os anéis redesenhados em branco.
- Os meses de junho a dezembro aparecem "bloqueados" na galeria de ilustrações. O mockup mostra maio (desde 27/12/2026; antes mostrava junho), para não revelar nenhuma palavra de junho a dezembro.

## Stripe
- Conta live: `acct_1UgRwWHlx6fsePRQ`. Existe também um sandbox com dados antigos, que não refletem a produção.
- Há um MCP do Stripe disponível (`claude mcp add --scope user --transport http stripe https://mcp.stripe.com`). Use `list_available_accounts_or_orgs` para confirmar se está em live ou em teste.
- **Escritas em live** (editar links, preços, reembolsos) só com pedido explícito do utilizador. Leia o estado antes de alterar.
- A senha e o link do PDF ficam **só** na mensagem de confirmação do Payment Link do digital. Nunca os ponha no repositório.
- Essa mensagem (`after_completion.hosted_confirmation.custom_message`) aceita no máximo **500 caracteres**, link e senha incluídos, e é texto simples: só as quebras de linha são respeitadas. Tem PT e EN no mesmo texto e promete acesso garantido por 1 ano.
- Reembolsos: pelo painel (Payments → Refund) ou pela API (`PostRefunds` com o `payment_intent`). A taxa do Stripe não é devolvida.

## Estatísticas (PostHog)
- Projeto PostHog na região EU (eu.posthog.com), id `373853`. A chave `phc_…` está no snippet do `<head>`. É **pública por natureza** (só envia eventos), por isso pode estar no repositório. Nunca ponha aqui uma `phx_…` (personal API key).
- **Sem cookies e sem banner:** `cookieless_mode: "always"`, IP descartado, session replay e surveys desligados. Não guarde nada no dispositivo do visitante além da preferência de língua (`cal-lang`) e do opt-out (`cal-analytics-off`). Se mudar isto, a política de privacidade (PT e EN) tem de mudar também, e pode passar a ser preciso um banner de consentimento.
- O PostHog não carrega em `file://`, em `localhost`, com "Do Not Track" ligado, nem se o visitante clicou em "Não quero ser medido" (botão `[data-analytics-toggle]` na política de privacidade).
- Use sempre `track(evento, props)`. Este helper não faz nada quando as estatísticas estão desligadas e nunca quebra o site.
- Eventos personalizados:
  - `buy_clicked` (product, price_eur, currency_shown, checkout_ref, source_section)
  - `cta_clicked` (hero_print / hero_digital / locked_tile)
  - `section_viewed`
  - `carousel_navigated`
  - `faq_opened`
  - `language_changed`
  - `legal_opened`
  - `checkout_returned` (voltou do Stripe com "voltar")
  - A super-propriedade `lang` acompanha todos os eventos. Pageview, pageleave (tempo e scroll) e autocapture são automáticos.
- Em cada clique de compra, o site gera um `checkout_ref` aleatório e envia-o ao Stripe como `client_reference_id`. Isso permite cruzar cliques com vendas quando a fonte Stripe for ligada no PostHog (ainda não está). Quem estiver em EN recebe também `locale=en` no checkout.
- Em testes headless, o PostHog descarta os eventos por detetar um bot. Para testar, injete `opt_out_useragent_filter: true` só no teste, nunca no site.

## Segurança
- O repositório é público e o site é estático: **tudo o que estiver aqui é visível para qualquer pessoa**. Os Payment Links são públicos por natureza.
- Nunca faça commit de chaves (`sk_`, `rk_`, `whsec_`), senhas, `.env` ou dados de clientes. Este projeto não precisa de chaves de API. Se um dia for preciso backend (por exemplo, entrega automática do PDF por webhook), ele tem de ficar fora do GitHub Pages, com as chaves em variáveis de ambiente desse serviço.
- O risco real está nas contas (Stripe, GitHub, email): alguém que entre numa delas pode trocar os links. Mantenha a 2FA ativa.

## Fluxo de trabalho
- A `main` é produção. Trabalhe num branch e abra um PR. A conta `vlsouza` não tem permissão de push no repositório da artista: use o fork `vlsouza/calendario-2027` e abra o PR contra `brubregas/calendario-2027`.
- Commits e textos do site em **português europeu/brasileiro**, como no resto do site. Termos de venda e privacidade são texto legal (PT, consumidor UE): não os altere sem pedido.
- Para testar localmente, abra `index.html` no navegador. Depois do merge, clique nos dois botões, em PT e em EN, e confirme o checkout.

## Pendências conhecidas (fora do código)
- A pessoa na conta Stripe aparece como "unverified" na API, mas em 15/12/2026 o painel (Configurações → Empresa → Status da conta) não tinha tarefas ativas e pagamentos, Pix, MB WAY e payouts estavam ativos. Só Cartes Bancaires e Scalapay estão suspensos, e não fazem falta. Se o Stripe abrir uma tarefa nessa página, trate-a logo.
- Os recibos do Stripe para o comprador estão ligados (Configurações → Empresa → E-mails de clientes). As notificações de venda para a artista também estão ligadas (perfil → Comunicações → Transactions and Balances → "Successful payment receipt" por e-mail).
- Cada venda precisa de uma fatura, emitida até 5 dias úteis após o pagamento. Até 50.000 €/ano pode ser no Portal das Finanças (Faturas e Recibos); acima disso, em software certificado pela AT. O recibo do Stripe não serve como fatura. A fatura não é enviada automaticamente: a artista envia o PDF ao comprador.
- A artista está isenta de IVA (art. 53.º do CIVA). **Não** adicione o cadastro de Portugal no Stripe Tax nem ative a cobrança de IVA sem pedido explícito: o Stripe começaria a cobrar IVA, e os preços em euros são tratados como finais.
