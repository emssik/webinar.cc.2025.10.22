---
model: haiku
description: Kompleksowa analiza konkurencji - web research, social media, produkty, finansy
hints:
  arguments: "nazwa-konkurenta"
allowed-tools:
  - Task
  - SlashCommand
  - WebSearch
  - WebFetch
  - Write
  - Read
---

# INSTRUKCJE DLA CLAUDE CODE

Wykonaj kompleksową analizę konkurencji dla podanej firmy.

## 📥 PARAMETRY WEJŚCIOWE

**Konkurent do analizy:** $ARGUMENTS

**Przykład użycia:**
```
/competitive-intel "Notion"
/competitive-intel "Slack"
/competitive-intel "Tesla"
```

Jeśli użytkownik nie podał nazwy konkurenta, zapytaj o nią.

---

## 🎯 ORKIESTRACJA WORKFLOW

Ten command wykonuje **wielofazową orkiestrację** z użyciem równoległych agentów.

---

## 📊 PHASE 1: PARALLEL DATA COLLECTION

Uruchom **3 agenty równolegle** używając **Task tool**:

### Agent 1: Web Researcher
```
Use Task tool with subagent_type: "general-purpose"

Prompt for agent:
"Research company: $ARGUMENTS

Find and collect:
1. Company Overview
   - Founded when, by whom
   - Headquarters location
   - Company size (employees)
   - Business model (B2B/B2C/B2B2C)

2. Funding & Financials
   - Total funding raised
   - Latest funding round (series, amount, date)
   - Valuation (if public)
   - Investors (key backers)
   - Revenue (if public)

3. Recent News (last 3-6 months)
   - Product launches
   - Partnerships
   - Key hires
   - Acquisitions
   - Controversies

4. Leadership
   - CEO and key executives
   - Recent leadership changes

Use WebSearch and WebFetch tools.
Output: Structured markdown summary."
```

### Agent 2: Product Analyzer
```
Use Task tool with subagent_type: "general-purpose"

Prompt for agent:
"Analyze product: $ARGUMENTS

Find and collect:
1. Product Overview
   - Core product/service
   - Target audience
   - Key features (list top 10)
   - Unique selling points (USPs)

2. Pricing Strategy
   - Pricing model (subscription/one-time/freemium)
   - Pricing tiers
   - Price points
   - Free trial info

3. Product Positioning
   - How they market themselves
   - Brand messaging
   - Tagline/slogan
   - Target market segments

4. Technology Stack (if discoverable)
   - Frontend/backend technologies
   - Platforms (web/mobile/desktop)
   - Integrations offered

Use WebSearch and WebFetch tools.
Output: Structured markdown summary with feature comparison matrix."
```

### Agent 3: Social Media Analyzer
```
Use Task tool with subagent_type: "general-purpose"

Prompt for agent:
"Analyze social media presence and sentiment: $ARGUMENTS

Find and collect:
1. Social Media Presence
   - Twitter/X followers & engagement
   - LinkedIn company page
   - Facebook presence
   - Instagram (if relevant)
   - YouTube channel

2. Customer Sentiment Analysis
   - Reviews on G2/Capterra/TrustPilot
   - Average rating
   - Common praise themes
   - Common complaint themes

3. Community Engagement
   - Active community (Reddit/Discord/Forums)?
   - Community size
   - Engagement level (high/medium/low)

4. Customer Testimonials
   - Notable customer quotes
   - Case studies
   - Success stories

Use WebSearch and WebFetch tools.
Output: Structured markdown with sentiment summary."
```

**WAŻNE:** Uruchom wszystkie 3 agenty **równolegle** (w jednej wiadomości, 3 wywołania Task tool).

---

## 📈 PHASE 2: WAIT FOR AGENTS

Poczekaj aż wszystkie 3 agenty zakończą pracę.

**Zbierz outputs:**
- Output z Web Researcher → `company_overview`
- Output z Product Analyzer → `product_analysis`
- Output z Social Media Analyzer → `social_sentiment`

---

## 💰 PHASE 3: FINANCIAL ANALYSIS

Wykonaj głębszą analizę finansową używając dedykowanego commanda.

**Wywołaj slash command:**

```
Use SlashCommand tool:

Execute: /analyze-financials "$ARGUMENTS"
```

Ten command:
- Przeszuka dane o funding, valuation, revenue
- Zbierze informacje o inwestorach
- Oceni financial health
- Zwróci szczegółową analizę finansową

**Poczekaj** aż command się wykona i **przechwyć output** → `financial_analysis`

**Dlaczego osobny command?**
- Financial analysis jest złożona i wymaga specjalistycznej wiedzy
- Delegowanie do wyspecjalizowanego commanda = separation of concerns
- Command może być używany też niezależnie

---

## 🎯 PHASE 4: SYNTHESIS & REPORT GENERATION

Teraz SAMODZIELNIE (bez agentów) zsyntetyzuj zebrane informacje w comprehensive report:

**Masz dostępne dane z:**
- `company_overview` (z Web Researcher)
- `product_analysis` (z Product Analyzer)
- `social_sentiment` (z Social Media Analyzer)
- `financial_analysis` (z /analyze-financials command)

### Struktura raportu:

```markdown
# 🔍 Competitive Intelligence Report: [COMPETITOR NAME]

**Analysis Date:** [YYYY-MM-DD]
**Prepared By:** Claude Code
**Report Type:** Comprehensive Competitive Analysis

---

## 🎯 Executive Summary

[3-5 kluczowych insights które executive musi wiedzieć. Każdy insight w 1-2 zdaniach.]

**Key Takeaways:**
1. **[Główny insight #1]** - [Co to oznacza dla nas?]
2. **[Insight #2]** - [...]
3. **[Insight #3]** - [...]

**Strategic Implications:**
- 🔴 [Główne zagrożenie od tego konkurenta]
- 🟢 [Główna szansa którą możemy wykorzystać]

---

## 🏢 Company Overview

### Company Profile

| Attribute | Details |
|-----------|---------|
| **Founded** | [Rok] |
| **Founders** | [Imiona] |
| **Headquarters** | [Lokalizacja] |
| **Company Size** | [X employees] |
| **Business Model** | [B2B/B2C/etc] |

### Funding & Valuation

**💰 Data Source:** `/analyze-financials` command (detailed financial analysis)

**Total Funding:** $[X]M
**Latest Round:** [Series X] - $[Y]M ([Date])
**Valuation:** $[Z]M (as of [Date])

**Key Investors:**
- [Investor 1] - [Why notable]
- [Investor 2] - [Why notable]
- [Investor 3] - [Why notable]

**Revenue & Profitability:**
- Annual Revenue: $[X]M ([Year])
- YoY Growth: [X]%
- Status: [✅ Profitable / ❌ Not profitable]
- Burn Rate: $[X]M/month (if applicable)
- Runway: [X] months (if applicable)

**Financial Health Score:** [X]/10
- ✅ Strengths: [Top 2 strengths from financial analysis]
- ⚠️ Concerns: [Top 2 concerns from financial analysis]

**Trajectory:** [⬆️ Improving / ➡️ Stable / ⬇️ Deteriorating]

*💡 Note: This section synthesizes detailed financial data from the `/analyze-financials` command. See command output for full financial breakdown.*

### Leadership

**CEO:** [Name] - [Brief background]
**Key Executives:**
- [Title]: [Name]
- [Title]: [Name]

**Recent Leadership Changes:**
- [Change if any in last 6 months]

---

## 📰 Recent News & Developments

### Last 3-6 Months

**Product Launches:**
- **[Date]** - [Product/feature launched] - [Impact]

**Partnerships:**
- **[Date]** - [Partnership with whom] - [Strategic significance]

**Key Hires:**
- **[Date]** - [Who joined, from where, in what role]

**Other Significant Events:**
- [Acquisitions, expansions, controversies, etc.]

**Trend Analysis:**
[Czy competitive momentum rośnie, jest stabilny, czy słabnie?]

---

## 🎁 Product Analysis

### Core Product/Service

**What they offer:**
[Główny opis produktu w 2-3 zdaniach]

**Target Audience:**
- Primary: [Kto]
- Secondary: [Kto]

**Key Value Proposition:**
[Główna obietnica dla klienta - w ich własnych słowach jeśli możliwe]

### Feature Comparison Matrix

[Porównaj ich features z NASZYM produktem - jeśli znasz nasz produkt z kontekstu]

| Feature Category | Their Product | Our Product | Advantage |
|-----------------|---------------|-------------|-----------|
| [Feature 1] | ✅ Yes | ✅ Yes | ➡️ Parity |
| [Feature 2] | ✅ Advanced | ⚠️ Basic | 🔴 They win |
| [Feature 3] | ❌ No | ✅ Yes | 🟢 We win |
| [Feature 4] | ✅ Yes | ❌ No | 🔴 They win |

**Their Unique Features (we don't have):**
1. [Feature] - [Why it matters]
2. [Feature] - [Why it matters]

**Our Unique Features (they don't have):**
1. [Feature] - [Why it matters]
2. [Feature] - [Why it matters]

### Pricing Strategy

**Pricing Model:** [Subscription / One-time / Usage-based / Freemium]

**Pricing Tiers:**

| Tier | Price | Target User | Key Features |
|------|-------|-------------|--------------|
| [Free/Starter] | $[X]/mo | [Kto] | [Features] |
| [Professional] | $[Y]/mo | [Kto] | [Features] |
| [Enterprise] | Custom | [Kto] | [Features] |

**Pricing Comparison:**
- vs. Our pricing: [Wyższe / Niższe / Podobne]
- Value perception: [Better / Worse / Similar value for money]

**Free Trial:** [Yes/No] - [Duration]

### Product Positioning

**How they position themselves:**
> "[Their tagline or key marketing message]"

**Brand Messaging:**
[Główne tematy w ich komunikacji marketingowej]

**Target Market Segments:**
1. [Segment 1] - [Jak do nich mówią]
2. [Segment 2] - [...]

---

## 📱 Social Media & Market Presence

### Social Media Metrics

| Platform | Followers/Size | Engagement | Assessment |
|----------|---------------|------------|------------|
| Twitter/X | [X]K | [High/Med/Low] | [Comment] |
| LinkedIn | [Y]K | [High/Med/Low] | [Comment] |
| YouTube | [Z]K subscribers | [Views] | [Comment] |

**Overall Social Presence:** [Strong / Moderate / Weak]

### Customer Sentiment Analysis

**Review Platforms:**

| Platform | Rating | # Reviews | Trend |
|----------|--------|-----------|-------|
| G2 | [X.X]/5 | [Y] | [⬆️/➡️/⬇️] |
| Capterra | [X.X]/5 | [Y] | [⬆️/➡️/⬇️] |
| TrustPilot | [X.X]/5 | [Y] | [⬆️/➡️/⬇️] |

**Overall Sentiment Score:** [X]/10

**What Customers LOVE:**
1. [Common praise theme #1] - [Quote if available]
2. [Theme #2] - [...]
3. [Theme #3] - [...]

**What Customers COMPLAIN About:**
1. [Common complaint #1] - [Quote if available]
2. [Complaint #2] - [...]
3. [Complaint #3] - [...]

**Churn Signals:**
[Czy widzisz sygnały że klienci odchodzą? Dlaczego?]

### Community Engagement

**Active Communities:**
- [Platform]: [Size] - [Engagement level]

**Community Health:** [Strong / Moderate / Weak]
[Insight: Czy mają lojalną bazę użytkowników?]

---

## 🎯 Market Position & Strategy

### Competitive Positioning

**Market Segment:** [Where they play - np. "Enterprise project management"]
**Position:** [Leader / Challenger / Follower / Niche player]

**Strategic Focus:**
[Główna strategia - np. "Product-led growth", "Enterprise sales", "Developer-first"]

**Go-to-Market Strategy:**
[Jak zdobywają klientów - direct sales, self-serve, partners, etc.]

### SWOT Analysis

**Strengths:**
- [Strength 1]
- [Strength 2]
- [Strength 3]

**Weaknesses:**
- [Weakness 1]
- [Weakness 2]
- [Weakness 3]

**Opportunities (for them):**
- [Opportunity 1]
- [Opportunity 2]

**Threats (they face):**
- [Threat 1]
- [Threat 2]

---

## 🚨 Strategic Implications FOR US

### Threats to Our Position

**🔴 Critical Threats:**
1. **[Threat #1]**
   - What: [Opis zagrożenia]
   - Impact: [Jak to wpływa na nas]
   - Timeframe: [Immediate / 3-6mo / 6-12mo]

2. **[Threat #2]**
   [...]

**🟡 Medium Threats:**
[Mniej krytyczne, ale warte monitorowania]

### Opportunities to Exploit

**🟢 Our Advantages:**
1. **[Advantage #1]**
   - What we do better: [...]
   - How to leverage: [Konkretna akcja]

2. **[Advantage #2]**
   [...]

**💡 Gaps We Can Fill:**
[Czego oni nie robią dobrze / nie mają, a my możemy wykorzystać]

### Recommended Actions

**IMMEDIATE (This Month):**
1. **[Action #1]**
   - Why: [Uzasadnienie]
   - Owner: [Kto powinien to zrobić]
   - Success metric: [Jak zmierzymy sukces]

**SHORT-TERM (This Quarter):**
1. **[Action #1]**
   [...]

**LONG-TERM (6-12 Months):**
1. **[Action #1]**
   [...]

---

## 📎 Appendix: Data Sources

**Research conducted on:** [Date]

**Primary Sources:**
1. [Source 1 with URL]
2. [Source 2 with URL]
3. [...]

**Review Platforms:**
- G2: [URL]
- Capterra: [URL]
- TrustPilot: [URL]

**Social Media:**
- Twitter: [URL]
- LinkedIn: [URL]

**Company Resources:**
- Website: [URL]
- Blog: [URL]
- Documentation: [URL]

**Data Freshness:**
- Company data: [How recent]
- Financial data: [How recent]
- Reviews: [Date range analyzed]

**Limitations:**
[Co nie mogliśmy znaleźć / co jest oparte na szacunkach]

---

*🤖 Report generated automatically by Claude Code*
*📊 Analysis based on publicly available information*
*🔄 Recommended refresh frequency: Monthly or after significant competitor events*
```

---

## 💾 KROK 4: ZAPISZ RAPORT

**Lokalizacja:** `competitive-intel/[competitor-name]/YYYY-MM-report.md`

**Przykład:**
- `competitive-intel/notion/2025-10-report.md`
- `competitive-intel/slack/2025-10-report.md`

**Struktura folderów:**
```
competitive-intel/
  └── notion/
      ├── 2025-10-report.md
      ├── 2025-11-report.md  (future)
      └── _assets/
          └── screenshots/  (optional)
```

Użyj **Write** tool do zapisania raportu.

---

## 📢 KROK 5: PODSUMOWANIE DLA UŻYTKOWNIKA

```
✅ Competitive Intelligence Analysis Complete!

🔍 Competitor analyzed: [NAME]

🎯 ORKIESTRACJA WYKONANA:
   📊 Phase 1: 3 agenty równolegle (Web, Product, Social Media)
   💰 Phase 2: Command /analyze-financials (financial deep-dive)
   📝 Phase 3: Synteza wszystkich danych

📊 Data collected from:
   🌐 Web research: [X sources]
   📱 Social media: [Y platforms]
   ⭐ Reviews: [Z platforms, W total reviews]
   💵 Financial data: [Funding, valuation, revenue analysis]

📁 Report saved: competitive-intel/[name]/[date]-report.md

🎯 KEY FINDINGS:
   🔴 Critical threat: [Main threat]
   🟢 Our advantage: [Main opportunity]
   💡 Recommended action: [Top priority action]

📄 Report sections:
   ✓ Executive Summary
   ✓ Company Overview (funding, news, leadership)
   ✓ Product Analysis (features, pricing, positioning)
   ✓ Market Sentiment (reviews, social media)
   ✓ Strategic Implications & Recommendations

🔄 Refresh recommended: Monthly or after major competitor announcements
```

---

## 💡 WSKAZÓWKI DLA CLAUDE

### Orkiestracja:

- **PHASE 1:** Uruchom 3 agenty **równolegle** (nie sekwencyjnie!) - jedną wiadomością, 3× Task tool calls
- **PHASE 2:** Poczekaj na outputs z agentów
- **PHASE 3:** Wywołaj `/analyze-financials` command używając **SlashCommand tool**
- **PHASE 4:** Dopiero teraz syntetyzuj - masz dane z agentów + command
- **Kluczowe:** Nie łącz faz! Poczekaj aż poprzednia się zakończy
- **Demo value:** Ta orkiestracja pokazuje: Agents (parallel) → Command (sequential) → Synthesis

### Jakość researchu:

- **Weryfikuj źródła:** Preferuj oficjalne źródła (ich website, SEC filings)
- **Aktualne dane:** Szukaj informacji z ostatnich 6-12 miesięcy
- **Multiple sources:** Jeśli ważna liczba (np. valuation) - sprawdź w 2+ źródłach
- **Zaznacz uncertainty:** Jeśli coś jest szacunkiem - napisz "estimated" lub "approximately"

### Analiza strategiczna:

- **Myśl jak competitor:** Jaka jest ICH strategia?
- **Myśl jak MY:** Jak to wpływa na NAS?
- **Konkretne akcje:** "Monitor their pricing" to za mało. "Set up price alert, review monthly" to lepiej.
- **Priorytetyzacja:** Nie wszystko jest pilne - oznacz timeframes

### Formatowanie:

- **Emoji dla skanowania:** 🔴 Threats, 🟢 Opportunities, 💡 Insights
- **Tabele dla porównań:** Features, pricing, metrics
- **Cytaty dla wiarygodności:** Realne wypowiedzi klientów z reviews
- **Linki do źródeł:** Zawsze podaj skąd dane

### Edge cases:

- **Startup vs. Enterprise:** Różna dostępność danych
- **Private company:** Brak publicznych finansów - szacuj na podstawie funding
- **Multiple products:** Focus on główny konkurencyjny produkt
- **International competitor:** Uwzględnij różnice geograficzne

---

**📌 PAMIĘTAJ:** Competitive intelligence to nie tylko zbieranie faktów - to rozumienie strategii konkurenta i znajdowanie naszych przewag!
