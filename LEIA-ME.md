# Finance Flow — Gestão financeira pessoal (PWA)

App de controle de renda, despesas, lazer e investimentos. Funciona offline, instala no Android como aplicativo e guarda tudo no próprio aparelho (IndexedDB). Nenhum dado é enviado para servidor.

## 1. Publicar (grátis) para instalar no celular

Para o Android oferecer "Instalar app", o PWA precisa estar em um endereço **HTTPS**. A pasta `dist/` já vem pronta. Escolha uma opção:

**Opção A — Netlify Drop (mais fácil, 2 minutos)**
1. No computador, acesse https://app.netlify.com/drop
2. Arraste a pasta `dist` para a página.
3. Crie a conta gratuita quando pedir (para o site não expirar) e copie o link `https://...netlify.app`.

**Opção B — GitHub Pages**
1. Crie um repositório no GitHub e envie o conteúdo da pasta `dist`.
2. Em *Settings → Pages*, escolha a branch `main` e a pasta `/ (root)`.

**Opção C — Vercel / Cloudflare Pages**: envie a pasta `dist` como site estático.

> O app usa caminhos relativos, então funciona em qualquer subpasta.

## 2. Instalar no Android

1. Abra o link no **Google Chrome** do celular.
2. Toque em **Instalar app** (no aviso que aparece, no menu ⋮ → *Instalar app* / *Adicionar à tela inicial*, ou em Configurações → *Instalar* dentro do próprio app).
3. O Finance Flow aparece na gaveta de apps, abre em tela cheia e funciona sem internet.

No iPhone: abra no Safari → Compartilhar → *Adicionar à Tela de Início*.

## 3. Usar no dia a dia

1. **Novo mês** → *Começar do zero* (ou usar um mês anterior como modelo, revisando cada valor).
2. **Registrar receita** com o valor que caiu neste mês.
3. Em cada categoria, toque em **Informar valor** (pode adicionar várias contas na mesma categoria).
4. Toque no círculo ✓ para **marcar como paga** — data e hora são registradas. Tocar de novo desfaz, mantendo o histórico.
5. **Planejar** → distribua a renda entre Despesas, Lazer, Investimentos e Dinheiro livre. Registre gastos com lazer e **aportes realizados** (a reserva só vira investimento quando você registra o aporte).
6. No fim do mês, use **Transferir entre reservas** para mover sobras (ex.: lazer → investimentos).
7. **Histórico**, **Calendário** e **Relatórios** ficam em *Mais* no celular.

### Indicadores

| Indicador | Cálculo |
|---|---|
| Saldo após despesas | Receita − todas as despesas registradas (inclui pendentes) |
| Saldo disponível real | Receita − despesas pagas − gastos com lazer − aportes realizados |
| Saldo final projetado | Receita − todas as despesas − gastos com lazer − aportes |
| Ainda não destinado | Receita − (despesas planejadas + lazer + investimentos + dinheiro livre) |

Reservas de lazer e investimento são planejamento, não saídas de dinheiro.

## 4. Backup (importante)

Os dados ficam no navegador do aparelho. Em **Configurações → Fazer backup** baixe um arquivo `.json` regularmente (e guarde no Google Drive, por exemplo). Para trocar de celular: instale o app no novo aparelho e use **Restaurar backup**.

Se ativar o **PIN** e esquecê-lo, será preciso limpar os dados do site — por isso mantenha backups.

## 5. Desenvolvimento

```bash
npm install
npm run dev       # servidor de desenvolvimento
npm test          # testes de cálculo, persistência e backup (Vitest)
npm run build     # gera dist/
npm run preview   # serve dist/ em http://localhost:4173
node scripts/e2e.cjs   # teste ponta a ponta no navegador (com o preview rodando)
```

Estrutura: `src/db.js` (IndexedDB), `src/store.js` (entidades, histórico de alterações), `src/calc.js` (regras de cálculo puras), `src/views/` (telas), `src/export.js` (PDF/CSV/Excel), `src/forms.js` (formulários).

Tecnologias: Vite, JavaScript puro, Chart.js, jsPDF, SheetJS, vite-plugin-pwa (Workbox), fonte Inter.
