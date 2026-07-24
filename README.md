# HScale CRM — Lumix Recovery Dashboard

Dashboard de recuperação de vendas da HScale (infoproduto "Manuscrito dos Milagres").

Stack: React 19 · TanStack Router · Tailwind 4 · Supabase · Recharts · Vite

---

## Desenvolvimento local

```bash
npm install
cp .env.example .env   # preencher com as credenciais do Supabase
npm run dev
```

Variáveis de ambiente necessárias (ver `.env.example`):

```
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

> `VITE_*` são embutidas no bundle em tempo de build — precisam estar disponíveis no momento do `npm run build`.

---

## Deploy no EasyPanel (VPS)

O projeto inclui `Dockerfile` multi-stage (build Node + runtime nginx servindo o SPA) e `nginx.conf` com fallback para `index.html`.

### Passo a passo

1. No EasyPanel, criar um novo **App** → tipo **Dockerfile**.
2. Conectar o repositório `LuisGuilhermeLumix/hscale-CRM`.
3. Em **Build Settings**, configurar os **Build Args** (Vite embute em tempo de build):
   - `VITE_SUPABASE_URL` = URL do projeto Supabase
   - `VITE_SUPABASE_ANON_KEY` = anon key do projeto Supabase
4. Porta interna exposta pelo container: **80**.
5. Salvar → Deploy. O EasyPanel vai buildar a imagem e publicar.
6. Associar o domínio + ativar SSL (Let's Encrypt) pelo painel.

### Testar o build localmente via Docker

```bash
docker build \
  --build-arg VITE_SUPABASE_URL="https://xxx.supabase.co" \
  --build-arg VITE_SUPABASE_ANON_KEY="eyJhbGc..." \
  -t hscale-crm .

docker run -p 8080:80 hscale-crm
# abrir http://localhost:8080
```

### Atualizações

Basta um `git push` na branch conectada — o EasyPanel rebuilda automaticamente (se auto-deploy estiver ativado).

---

## Estrutura principal

```
src/
├── components/      # Sidebar, AppLayout, MetricCard, tabelas, gráficos
├── hooks/           # useAuth, useFilters, useMetrics, useLeads, useProducts, useChartData
├── lib/             # supabase client, events, metrics, format helpers
├── routes/          # login, dashboard, pipeline (TanStack Router file-based)
└── styles.css       # Tailwind + tokens de design
```

Dados vêm do Supabase, tabela única `hscale_info_br_CRM`:

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `created_at` | timestamptz | Data/hora do evento |
| `name` / `number` / `email` | text | Dados do lead |
| `product` | text | Produto ("Manuscrito dos Milagres") |
| `Event` | text | `abandoned_cart`, `generated_pix`, `refused_card`, `order_paid` |
| `utm_source` | text | `WPP_AC_xx` / `WPP_GP_xx` / `WPP_RC_xx` (recuperação) ou sem `WPP` (front) |
| `($)` | text | Valor no formato `"R$ 99,00"` |
| `status` | text | Status do lead no pipeline |

> ⚠️ `Event` tem **E maiúsculo** — usar `event` minúsculo retorna zero silenciosamente.
> ⚠️ `($)` é **text**, não numeric. Sempre passar por `parseNum()` (`src/lib/metrics.ts`) antes de qualquer cálculo; em SQL, `REPLACE(REGEXP_REPLACE("($)", '[^0-9,]','','g'), ',', '.')::numeric`.
