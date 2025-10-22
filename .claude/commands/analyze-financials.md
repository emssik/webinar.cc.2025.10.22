---
model: haiku
description: Analizuje dane finansowe firmy - funding, valuation, revenue, burn rate
hints:
  arguments: "nazwa-firmy"
allowed-tools:
  - WebSearch
  - WebFetch
  - Write
---

# INSTRUKCJE DLA CLAUDE CODE

Wykonaj analizę finansową dla podanej firmy.

## 📥 PARAMETRY WEJŚCIOWE

**Firma do analizy:** $ARGUMENTS

**Przykład użycia:**
```
/analyze-financials "Notion"
/analyze-financials "Slack"
/analyze-financials "Tesla"
```

Jeśli użytkownik nie podał nazwy firmy, zapytaj o nią.

---

## 🔍 KROK 1: WYSZUKAJ DANE FINANSOWE

Użyj **WebSearch** aby znaleźć aktualne informacje finansowe.

### Strategia wyszukiwania:

**A) Funding & Valuation:**
```
WebSearch: "[FIRMA] funding rounds valuation 2024 2025"
WebSearch: "[FIRMA] series A B C D funding crunchbase"
```

**Szukaj:**
- Total funding raised
- Latest funding round (Series A/B/C/D, amount, date)
- Current valuation
- Key investors
- Funding history timeline

**B) Revenue & Profitability:**
```
WebSearch: "[FIRMA] revenue 2024 annual report"
WebSearch: "[FIRMA] profitable earnings financial results"
```

**Szukaj:**
- Annual revenue (last 2-3 years if available)
- Revenue growth rate (YoY)
- Profitability status (profitable or not)
- Burn rate (if startup)
- Path to profitability

**C) Financial Health Indicators:**
```
WebSearch: "[FIRMA] IPO plans financial health investors"
WebSearch: "[FIRMA] layoffs hiring financial challenges"
```

**Szukaj:**
- IPO plans or status
- Recent layoffs (red flag) or hiring spree (growth)
- Runway (how long until they run out of money)
- Cost-cutting measures
- Expansion plans

---

## 📊 KROK 2: ZBIERZ I STRUKTURALIZUJ DANE

Dla każdego znalezionego źródła:

**Ekstraktuj:**
- **Funding data:** Round name, amount, date, lead investor
- **Valuation:** Current valuation, how it changed over time
- **Revenue:** Specific numbers with years
- **Profitability:** Profitable? If not, burn rate and runway
- **Trends:** Growing, stable, or declining?

**Weryfikuj:**
- Prefer official sources: Company announcements, SEC filings, Crunchbase, TechCrunch
- Cross-check numbers across 2+ sources
- Note if data is "estimated" vs "official"
- Check freshness (prefer last 6-12 months)

---

## 📄 KROK 3: WYGENERUJ RAPORT

Stwórz raport w następującym formacie:

```markdown
# 💰 Financial Analysis: [COMPANY NAME]

**Analysis Date:** [YYYY-MM-DD]
**Data Currency:** [How recent is this data]

---

## 💵 Funding Overview

**Total Funding Raised:** $[X]M

**Funding History:**

| Round | Amount | Date | Lead Investor | Valuation (Post-Money) |
|-------|--------|------|---------------|------------------------|
| Seed | $[X]M | [Date] | [Investor] | $[Y]M |
| Series A | $[X]M | [Date] | [Investor] | $[Y]M |
| Series B | $[X]M | [Date] | [Investor] | $[Y]M |
| [Latest] | $[X]M | [Date] | [Investor] | $[Y]M |

**Latest Round Details:**
- **Round:** [Series X]
- **Amount:** $[X]M
- **Date:** [YYYY-MM-DD]
- **Lead Investor:** [Name]
- **Participating Investors:** [List]
- **Use of Funds:** [What they said they'll use money for]

---

## 🏦 Valuation

**Current Valuation:** $[X]M (as of [Date])

**Valuation Trajectory:**
- [Year 1]: $[X]M
- [Year 2]: $[X]M ([+/-Y%] vs previous)
- [Year 3]: $[X]M ([+/-Y%] vs previous)

**Trend:** [⬆️ Growing / ➡️ Stable / ⬇️ Declining]

**Context:**
[Commentary - is this high/low for their stage? Compared to competitors?]

---

## 📈 Revenue & Profitability

### Revenue

**Annual Revenue:**
- **[Most recent year]:** $[X]M
- **[Previous year]:** $[Y]M (⬆️ +Z% YoY)
- **[Year before]:** $[W]M

**Revenue Run Rate:** $[X]M annually (if disclosed)

**Revenue Sources:**
- [Product/Service 1]: [X]% of revenue
- [Product/Service 2]: [Y]% of revenue
- [Other]: [Z]%

**Growth Rate:** [X]% YoY

**Assessment:** [Strong growth / Moderate growth / Slowing / Flat]

### Profitability

**Status:** [✅ Profitable / ❌ Not profitable]

**Details:**
- **EBITDA:** $[X]M (if disclosed)
- **Net Income:** $[X]M (if disclosed)
- **Path to Profitability:** [Timeline if not profitable]

### Burn Rate & Runway (if applicable)

**Monthly Burn Rate:** $[X]M/month (estimated)

**Current Runway:** [X] months (with current funding)

**Assessment:** [🟢 Healthy / 🟡 Moderate / 🔴 Concerning]

**Implications:**
[Will they need to raise more money soon? How long until next round?]

---

## 💼 Key Investors

**Major Institutional Investors:**
1. **[Investor Name]** - [Lead in Series X]
   - Why notable: [Firm reputation, portfolio, expertise]

2. **[Investor Name]** - [Participating investor]
   - Why notable: [...]

[List 3-5 key investors]

**Strategic Investors:**
[Any corporate/strategic investors that signal partnerships or validation]

**Investor Quality Assessment:**
- **Tier 1 VCs (Sequoia, a16z, etc.):** [Yes/No]
- **Industry-specific VCs:** [Yes/No]
- **Follow-on investments:** [How many existing investors participated in latest round]

---

## 🎯 Financial Health Assessment

**Overall Health Score:** [X]/10

**Indicators:**

✅ **Strengths:**
- [Strength 1 - e.g., "Strong revenue growth (50% YoY)"]
- [Strength 2 - e.g., "Tier 1 investor backing"]
- [Strength 3 - e.g., "Path to profitability clear"]

⚠️ **Concerns:**
- [Concern 1 - e.g., "High burn rate"]
- [Concern 2 - e.g., "Down round in last funding"]
- [Concern 3 - e.g., "Revenue growth slowing"]

**Trajectory:** [⬆️ Improving / ➡️ Stable / ⬇️ Deteriorating]

---

## 📰 Recent Financial Events

**Last 6-12 Months:**

- **[Date]:** [Event - e.g., "Raised Series C"]
  - Impact: [How this affects financial health]

- **[Date]:** [Event - e.g., "Announced profitability"]
  - Impact: [...]

- **[Date]:** [Event - e.g., "Layoffs - 15% of staff"]
  - Impact: [Red flag? Cost-cutting measure?]

---

## 🔮 Financial Outlook

### Near-Term (6-12 months)

**Expected Developments:**
- [Prediction 1 - e.g., "Likely to raise Series D in Q3 2025"]
- [Prediction 2 - e.g., "May announce profitability"]
- [Prediction 3 - e.g., "Potential IPO filing"]

**Risks:**
- [Risk 1 - e.g., "Runway concerns if growth slows"]
- [Risk 2 - e.g., "Market conditions for fundraising"]

### Long-Term Trajectory

**Best Case:** [What happens if things go well]

**Base Case:** [Most likely scenario]

**Worst Case:** [What are the risks]

---

## 💡 Strategic Implications (for competitive analysis)

**What this means for us:**

**Their Strengths from Financial Position:**
- [How their funding gives them advantage]
- [What they can afford to do that we can't]

**Their Vulnerabilities from Financial Position:**
- [Where financial constraints limit them]
- [Opportunities for us to exploit]

**Competitive Dynamics:**
- [How their financial health affects competitive landscape]

---

## 📊 Comparison to Industry

**Funding vs. Competitors:**
- [Company A]: $[X]M raised
- **[This Company]:** $[Y]M raised
- [Company C]: $[Z]M raised

**Valuation vs. Competitors:**
- [Comparison context]

**Revenue vs. Competitors (if available):**
- [How they stack up]

---

## 🔗 Sources

**Data Sources:**
1. [Source 1 with URL]
2. [Source 2 with URL]
3. [...]

**Data Quality:**
- Official sources: [X]
- Estimated/reported: [Y]
- Confidence level: [High / Medium / Low]

**Data Limitations:**
[What data is missing or uncertain?]

---

*🤖 Financial analysis by Claude Code*
*⚠️ This analysis is based on publicly available information and may not reflect the complete financial picture*
*💼 For investment decisions, consult with financial professionals*
```

---

## 💾 KROK 4: ZAPISZ RAPORT

**WAŻNE:** Ten command jest często wywoływany przez `/competitive-intel`, więc:

**NIE zapisuj** do osobnego pliku - tylko **zwróć dane** jako output.

`/competitive-intel` sam zadecyduje gdzie zapisać w ramach comprehensive raportu.

**Format outputu:** Zwróć markdown jako text (nie plik).

---

## 📢 KROK 5: PODSUMOWANIE DLA UŻYTKOWNIKA

Jeśli command wywołany BEZPOŚREDNIO (nie przez inny command):

```
✅ Financial analysis complete!

💰 Company: [NAME]

📊 KEY METRICS:
   💵 Total Funding: $[X]M
   🏦 Valuation: $[Y]M
   📈 Revenue: $[Z]M (latest)
   ✅/❌ Profitable: [Yes/No]

🎯 Financial Health: [X]/10

⚠️  Key Concern: [Top concern if any]
🟢 Key Strength: [Top strength]

📄 Full analysis returned as output
```

Jeśli wywołany przez `/competitive-intel`: Tylko zwróć dane bez printu.

---

## 💡 WSKAZÓWKI DLA CLAUDE

### Weryfikacja danych:

- **Preferuj oficjalne źródła:** Company press releases, SEC filings, Crunchbase
- **Crunchbase = gold standard** dla funding data
- **Cross-check big numbers:** Jeśli valuation/funding różni się między źródłami → podaj range
- **Mark estimates clearly:** "Estimated $100M revenue" nie "Revenue: $100M"

### Analiza jakościowa:

- **Context matters:** $50M Series B może być dobry dla SaaS, słaby dla hardware
- **Burn rate:** High burn rate OK if growth is strong
- **Down rounds = red flag:** Valuation going down signals trouble
- **Insider participation:** VCs participating in follow-on rounds = good sign

### Finansowy żargon:

- **Runway:** Months of cash left at current burn rate
- **Burn rate:** Cash spent per month
- **Pre/Post-money valuation:** Before/after investment
- **Down round:** Valuation lower than previous round (bad)
- **Flat round:** Same valuation (neutral)
- **Up round:** Higher valuation (good)

### Edge cases:

- **Private company, no data:** Note it clearly, provide estimates if possible
- **Public company:** Use SEC filings (10-K, 10-Q) - official numbers
- **Conflicting data:** Present both and note discrepancy
- **Outdated data:** Flag it and note when last update was

---

**📌 PAMIĘTAJ:** Financial data = often incomplete for private companies. Do your best with available data and be transparent about limitations!
