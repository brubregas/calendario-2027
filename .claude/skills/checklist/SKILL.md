---
name: checklist
description: Revê com a Bru tudo o que tem de estar de pé para o site do calendário 2027 continuar a vender e a entregar (domínio, Stripe, Proton Drive, contas, envios, fiscal). Use quando ela pedir o checklist, perguntar "o que me estou a esquecer" ou quiser rever se está tudo bem.
---

# Checklist do calendário 2027

Faça o checklist **com** a Bru, em português, como no resto do projeto. Primeiro, faça as verificações automáticas e diga o resultado. Depois, percorra os pontos manuais por blocos, um bloco de cada vez, e pergunte o que ela já confirmou. No fim, mostre a tabela do que está ✅, ⚠️ ou ❌ e o que fazer a seguir.

Regras:
- **Só leia.** Nada de escritas no Stripe live, commits ou mudanças no site sem pedido explícito dela.
- Não escreva no repositório o link do PDF nem a senha. Se for preciso comparar, leia-os no Stripe e diga só se batem certo.
- Datas: compare com a data de hoje e avise do que está perto de vencer.

## 1. Verificações automáticas (faça-as você)

1. **Site no ar:** `curl -sI https://bregasarts.com` → 200. `https://www.bregasarts.com` e `https://brubregas.github.io/calendario-2027/` redirecionam para `https://bregasarts.com`.
2. **Ficheiro CNAME:** existe na raiz da `main` com `bregasarts.com` (`git fetch` e `git show origin/main:CNAME`).
3. **Repositório:** `git status` limpo e `main` igual a `origin/main`.
4. **Links do site = links ativos no Stripe:** leia `STRIPE_LINKS` no `index.html` (com `grep`, nunca o ficheiro inteiro) e confirme com o MCP do Stripe (conta `acct_1UgRwWHlx6fsePRQ`, live) que os dois Payment Links estão `active: true`:
   - Impresso: `plink_1Un07qHlx6fsePRQEJ2xcgkl`, preço `price_1Un03RHlx6fsePRQFMC97p82` (26,90 € / R$ 120), frete `shr_1Un07SHlx6fsePRQ69b07QE1` (4,80 € / R$ 30), países PT + 26 UE + BR.
   - Digital: `plink_1UgSu9Hlx6fsePRQMu3fveZy`, 12 € / R$ 48.
   - Os IDs certos estão sempre no CLAUDE.md. Se não baterem, o CLAUDE.md manda.
5. **Preços iguais no site e no Stripe:** compare `SHOW`, os cartões, as dúvidas (a1, a2) e os termos, em PT e EN, com o que o Stripe devolve.
6. **Mensagem de confirmação do digital:** existe, tem um link `drive.proton.me` e a palavra "Senha"/"Password", e tem no máximo 500 caracteres.
7. **Link antigo do impresso** (`plink_1UgSIdHlx6fsePRQcHsfa83K`) continua desativado.
8. **Datas no site:** procure datas (`grep -n -E '[0-9]{2}/[0-9]{2}/20[0-9]{2}'`) e avise se alguma já passou e o texto ainda fala dela no futuro (por exemplo, "envios a partir de 28/12/2026").

## 2. Pontos manuais (pergunte à Bru)

### Domínio e site
- [ ] O domínio **bregasarts.com** está pago na Wix e com **renovação automática** ligada. Ver a data de expiração.
- [ ] Na Wix, os registos DNS continuam lá: 4 registos A (185.199.108–111.153), CNAME `www` → `brubregas.github.io`, TXT `_github-pages-challenge-brubregas`.
- [ ] No GitHub (Settings → Pages), o domínio está verificado e "Enforce HTTPS" está ligado.

### Contas (o risco real)
- [ ] **2FA ligada** no Stripe, no GitHub, no Gmail (bregas.arts@gmail.com) e no Proton.
- [ ] Os códigos de recuperação da 2FA estão guardados num sítio seguro, fora do computador.
- [ ] A chave SSH do Mac (`brubregas-mac`) continua na conta do GitHub. Se trocar de computador, crie uma nova.

### Stripe
- [ ] Em Configurações → Empresa → **Status da conta**, não há tarefas ativas, e Pagamentos e Payouts aparecem como ativos.
- [ ] A conta bancária dos pagamentos (payouts) está certa e os pagamentos estão a chegar.
- [ ] Os recibos para o comprador continuam ligados (Empresa → E-mails de clientes) e as notificações de venda estão ligadas para o email dela (Configurações pessoais → Comunicações).
- [ ] Os métodos de pagamento ativos batem com os chips do site: Cartão, MB WAY, Pix e Apple Pay. Se algum sair ou entrar, mude os chips.
- [ ] Em Tarifas de envio, o único frete ativo é o `shr_1Un07S…` (4,80 € / R$ 30). Os antigos foram arquivados em 15/12/2026.

- [ ] Os dois Payment Links continuam com o campo `newsletter` no checkout. A newsletter só vai para quem respondeu `sim`, e cada email tem link para sair.

### Entrega do digital (Proton Drive)
- [ ] O link abre numa **janela privada**, a senha funciona e o PDF baixa.
- [ ] É a **versão final** do PDF. Se substituiu o ficheiro, foi como nova versão, para o link não mudar.
- [ ] O link **não tem data de expiração** nem limite de downloads (acesso garantido por 1 ano).
- [ ] A conta Proton continua ativa, com espaço e, se for paga, com a subscrição em dia.
- [ ] Se mudou o link ou a senha no Proton, mudou também na mensagem de confirmação do Stripe.

### Email
- [ ] Ela lê o **bregas.arts@gmail.com** com regularidade: pedidos de acesso perdido, problemas de entrega e reembolsos chegam lá.

### Impresso e envios
- [ ] Há calendários impressos em stock para as encomendas.
- [ ] Os envios cumprem os prazos do site: até 7 dias úteis (PT e UE) e até 20 dias úteis (Brasil).
- [ ] Os custos reais dos Correios/CTT continuam cobertos por 4,80 € e R$ 30. Se mudarem, é preciso uma tarifa de envio nova (ver CLAUDE.md).

### Fiscal
- [ ] A atividade está aberta nas Finanças (Portal → Atividade Exercida, sem data de cessação), com IVA isento pelo art. 53.º.
- [ ] Cada venda tem **fatura**, emitida no Portal das Finanças até 5 dias úteis após o pagamento, e o PDF foi enviado ao comprador. O recibo do Stripe não serve como fatura.
- [ ] O total vendido no ano está abaixo de 15.000 € (limite da isenção de IVA). Se passar, ver as regras do art. 53.º.
- [ ] Na Segurança Social Direta: confirmar a isenção de contribuições ou entregar a declaração trimestral.
- [ ] Vendas para outros países da UE abaixo de 10.000 €/ano (acima disso entra o regime OSS). Não fazer o cadastro no Stripe Tax enquanto estiver isenta de IVA.

### Estatísticas (PostHog)
- [ ] O projeto PostHog (EU, id `373853`) continua a receber visitas. Se parou, ver se o snippet do `<head>` ainda lá está.

### Pessoas e outros
- [ ] **Fim da época:** a partir de meados de 2027, decidir até quando vende o calendário 2027 e, no fim, desativar os links no Stripe (com mensagem a apontar para o calendário seguinte, se houver).

## 3. Lembretes para quando mudar alguma coisa
- Qualquer texto muda **em PT e em EN**.
- Preço, países ou envio mudam **no site e no Stripe ao mesmo tempo**, incluindo `SHOW` no `index.html`.
- Valores em reais (`currency_options`) e tarifas de envio **não se editam**: cria-se um preço ou frete novo e um Payment Link novo (detalhes no CLAUDE.md).
- A `main` é produção: cada push vai para o site em cerca de 1 minuto.
