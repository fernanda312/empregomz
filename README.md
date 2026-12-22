# EmpregoMZ

Plataforma de emprego de Moçambique, clonada fora do Lovable a partir do projeto «Vagas Moçambique».

- `index.html` — site: vagas, empresas, categorias, comunidade, candidaturas, publicação de vaga, chat e WhatsApp.
- `admin.html` — administração completa: logo, hero, vagas, empresas, categorias, textos, foto do hero por ficheiro, WhatsApp, taxa, candidaturas, clientes e chat.
- `api/checkout-stk.js` — pagamento M-Pesa via Zumbo (variáveis no servidor: ZUMBO_API_KEY, ZUMBO_MERCHANT_ID, ZUMBO_WALLET_MPESA, ZUMBO_WEBHOOK_SECRET). Sem teste feito.
- `supabase/migrations/0001_empregomz.sql` — base de dados preparada (conteúdo, candidaturas, clientes, chat, pagamentos).

Domínio previsto: empregomz.abrdns.com
