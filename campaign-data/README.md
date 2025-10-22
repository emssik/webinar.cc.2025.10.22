# Campaign Data - Demo Files

Przykładowe dane kampanii marketingowych do analizy przez **agent.campaign-analyzer.md**

## 📁 Pliki

### 1. `january-2025-campaigns.csv`
**Format:** CSV
**Zawartość:** 5 głównych kampanii z stycznia 2025 (summary view)

**Kampanie:**
- **Winter Sale 2025** - ⬆️ TOP PERFORMER (ROAS: 6.15:1)
- **Brand Awareness Q1** - ⬇️ UNDERPERFORMER (ROAS: 0.32:1) 🔴
- **Product Launch - New Feature** - ⬆️ GOOD (ROAS: 4.67:1)
- **Retargeting Campaign** - ⬆️ EXCELLENT (ROAS: 5.93:1)
- **Email Nurture Promo** - ⬆️ GREAT (ROAS: 7.17:1)

### 2. `winter-sale-detailed.json`
**Format:** JSON
**Zawartość:** Szczegółowe dane best-performing campaign

**Highlights:**
- CTR: 2.1% (⬆️ above benchmark)
- Conversion Rate: 6.51% (⬆️⬆️ excellent!)
- ROAS: 6.15:1 (⬆️⬆️ outstanding!)
- Recommended: **Scale budget by 50%**

### 3. `brand-awareness-q1.json`
**Format:** JSON
**Zawartość:** Szczegółowe dane worst-performing campaign

**Issues:**
- CTR: 0.3% (⬇️⬇️ far below 1.0% benchmark)
- ROAS: 0.32:1 (🔴 LOSING MONEY!)
- CPA: $211 (⬇️⬇️ too expensive)
- Recommended: **PAUSE and redesign creative**

### 4. `retargeting-performance.csv`
**Format:** CSV (weekly breakdown)
**Zawartość:** 4 tygodnie danych retargeting campaign

**Insights:**
- Consistent week-over-week performance
- Average ROAS: ~5.9:1 (stable)
- Slight dip week 3, recovered week 4
- Good candidate for budget increase

### 5. `social-media-campaigns.csv`
**Format:** CSV (multi-platform)
**Zawartość:** 5 kampanii na różnych platformach social media

**Platform Comparison:**
- **TikTok** - Best CTR (1.5%), lowest CPC
- **Twitter** - Best CTR (3.0%), engaged audience
- **LinkedIn** - Highest CPC ($2.50) but B2B quality
- **Instagram** - Good balance, strong ROAS (3.47:1)
- **Facebook** - Solid performer (ROAS: 3.54:1)

## 📊 Expected Analysis Output

Agent powinien zidentyfikować:

### 🟢 Top Performers (Increase Budget)
1. **Email Nurture Promo** - ROAS 7.17:1
2. **Winter Sale 2025** - ROAS 6.15:1
3. **Retargeting Campaign** - ROAS 5.93:1

### 🔴 Underperformers (Pause/Fix)
1. **Brand Awareness Q1** - ROAS 0.32:1 (CRITICAL)
   - Problem: Poor creative, CTR too low
   - Action: Complete redesign needed

### 💰 Budget Reallocation
- **Shift:** $2,000 from Brand Awareness → Winter Sale
- **Increase:** +$500 to Retargeting (consistent performer)
- **Test:** A/B test new creative for Brand Awareness before restart

### 📈 Platform Insights
- **Twitter & TikTok** - Surprisingly good CTR, consider scaling
- **LinkedIn** - Expensive but targeting quality B2B audience
- **Instagram/Facebook** - Solid baseline, maintain current spend

## 🎬 Demo Usage

```bash
# Aktywacja agenta (automatic gdy użytkownik wspomni campaign data)
"I have new campaign data in campaign-data/ folder"

# Lub bezpośrednie wywołanie przez Task tool
"Analyze the campaign performance data in Webinar/campaign-data/"
```

## 📐 Metrics Explained

- **CTR** (Click-Through Rate) = Clicks / Impressions × 100%
- **CPC** (Cost Per Click) = Spend / Clicks
- **CPA** (Cost Per Acquisition) = Spend / Conversions
- **Conversion Rate** = Conversions / Clicks × 100%
- **ROAS** (Return on Ad Spend) = Revenue / Spend

**Good ROAS:** 4:1 or higher
**Break-even ROAS:** ~2:1 (accounting for margins)
**Excellent ROAS:** 6:1+

## 🎯 Industry Benchmarks (Built into Agent)

**Email Marketing:**
- CTR: 2-5%
- Conversion: 2-5%

**Social Media Ads:**
- Facebook CTR: 0.9-1.6%
- Instagram CTR: 0.5-1.2%
- LinkedIn CTR: 0.4-0.8%
- Twitter CTR: 1-3%

**Google Ads:**
- Search CTR: 3-5%
- Display CTR: 0.5-1%

**SaaS (our context):**
- Good conversion rate: 3-5%
- Excellent: 6%+
