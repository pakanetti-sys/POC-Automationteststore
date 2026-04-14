# POC Automation Test Store - BDD + Playwright

Automação de testes do fluxo completo de compra com **Playwright** + **BDD** (Gherkin em português).

---

## ⚙️ Instalação Rápida

### Requisitos
- Node.js 18+ ([Download](https://nodejs.org/))
- npm

### Configurar
```bash
cd "C:\POC Automationteststore"
npm install
npx playwright install chromium
npm test
```

**Resultado esperado**: 6 testes passando em ~5 min.

**Dependências principais**:
- `@playwright/test` - Framework de testes
- `playwright-bdd` - Bridge BDD/Gherkin  
- `@cucumber/cucumber` - Parser Gherkin

---

## 🎯 4 Cenários (Níveis de Automação)

**Nível** = Habilidade necessária para codificar o cenário manualmente (sem IA)  
**Tempo** = Tempo estimado em minutos para implementar cada cenário  
**⏱️ Média**: ~68 min por nível | **Total**: ~4-5 horas (manual completo)

---

### **Nível 1️⃣: Iniciante** (40-50 min)
Criar nova conta com dados pessoais e credenciais.
- Preencher formulário de cadastro
- Validar sucesso (título "Your Account Has Been Created")
- Salvar credenciais para reusar

**Habilidades**: HTML selectors básicos, fill/click, asserções simples

**Dados**: Maria Silva | maria.silva.<timestamp>@test.com | mariasilva<timestamp> | Test@1234

---

### **Nível 2️⃣: Intermediário** (60-75 min)
Login → Adicionar 3 produtos → Validar totais e dados de envio.
- Fazer login com credenciais salvas
- Adicionar: Viva Glam Lipstick ($5.00) + Tropiques Bronzer ($38.50) + Delicate Blush ($29.50)
- Validar: 3 itens, Sub-total $73.00, Total < $200.00
- Validar envio: País (United States), Estado (New York), CEP (10001), Frete (Flat Shipping Rate)

**Habilidades**: Page navigation, múltiplas interações, parsing de valores, asserções complexas

---

### **Nível 3️⃣: Intermediário-Avançado** (75-90 min)
Login → Carrinho → Checkout → Confirmar pedido → Extrair número.
- Fazer login e preencher carrinho (3 itens)
- Navegar ao checkout com múltiplos passos
- Confirmar endereço e pagamento
- Validar página de sucesso ("Your Order Has Been Processed")
- Extrair e salvar número do pedido com regex

**Habilidades**: Multi-step workflows, file I/O, regex parsing, modal dismissal, async waiting

---

### **Nível 4️⃣: Avançado** (70-85 min por cliente)
Fluxo completo: Registro → Carrinho → Checkout para **3 clientes diferentes**.

| Cliente | Nome | Cidade | Estado | CEP |
|---------|------|--------|--------|-----|
| 1 | Maria Silva | New York | New York | 10001 |
| 2 | Ana Santos | Chicago | Illinois | 60601 |
| 3 | Julia Oliveira | Houston | Texas | 77001 |

Cada cliente executa: Registro novo → Adiciona 3 itens → Checkout → Sucesso

**Habilidades**: Parametrização, data-driven testing, fixture setup, reutilização de credenciais, logs/relatórios

---

## ▶️ Como Executar

```bash
# Executar tudo
npm test

# Modo headed (navegador visível)
npm run test:headed

# Teste específico
npx playwright test --grep "Registro"
npx playwright test --grep "Carrinho"
npx playwright test --grep "Confirmar"
npx playwright test --grep "E2E"

# Relatório HTML
npx playwright show-report
```

**Resultado esperado**:
```
6 testes passando em ~5 minutos (execução automatizada)

✓ Nível 1 - Registro (1 teste): 20s
✓ Nível 2 - Carrinho (1 teste): 42s 
✓ Nível 3 - Checkout (1 teste): 58s
✓ Nível 4 - E2E (3 testes / clientes): ~55-60s cada
```

**Comparação**:
- ⏱️ **Manual (sem automação)**: ~4-5 horas de codificação
- ⚡ **Automatizado**: ~5 minutos de execução
- 🚀 **Ganho**: 48-60x mais rápido

**Tempo total de implementação (sem IA)**: ~4-5 horas
**Tempo total de execução automatizada**: ~5 min

💡 **Ganho de produtividade**: Uma pessoa leva ~4-5h para codificar manualmente. A suíte automatizada executa tudo em ~5 min (48-60x mais rápido)

---

## 🏗️ Estrutura

```
src/
├── features/
│   └── purchase-flow.feature             (Cenários em Gherkin)
├── steps/
│   └── purchase.steps.js                 (Step definitions)
├── pages/
│   └── purchase.page.js                  (Page Object - ações)
├── elements/
│   └── purchase.elements.js              (Seletores CSS)
└── fixtures/
    ├── credentials.json                  (Gerado ao fazer login)
    └── orderResult.json                  (Gerado ao confirmar pedido)
```

---

## 📝 Notas

- ✅ **BDD em português**: Feature files legíveis no padrão Gherkin
- ✅ **Page Objects**: Seletores centralizados, fácil manutenção
- ✅ **Dados dinâmicos**: `<timestamp>` substituído em tempo de execução
- ✅ **Sequencial**: Níveis dependem um do outro (credenciais, carrinho, etc)
- ✅ **Estrutura profissional**: features + steps + pages + elements + fixtures

---

**Última atualização**: 14/04/2026
