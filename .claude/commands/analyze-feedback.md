---
model: haiku
description: Analizuje user feedback z wielu plików, kategoryzuje i tworzy executive summary
hints:
  arguments: "[ścieżka/do/folderu]"
allowed-tools:
  - Read
  - Glob
  - Write
  - Bash
---

# INSTRUKCJE DLA CLAUDE CODE

Przeanalizuj wszystkie pliki z user feedback i przygotuj szczegółowy raport.

## 📥 PARAMETRY WEJŚCIOWE

**Folder z feedback:** $ARGUMENTS (domyślnie: feedback/inbox/)

Jeśli użytkownik nie podał folderu, użyj `feedback/inbox/` jako domyślnego.

---

## 🔍 KROK 1: WCZYTAJ WSZYSTKIE PLIKI FEEDBACK

Użyj **Glob** aby znaleźć wszystkie pliki w folderze feedback:
- Szukaj: *.txt, *.md, *.json w podanym folderze
- Przeczytaj każdy plik używając **Read**

---

## 📊 KROK 2: ANALIZA KAŻDEGO FEEDBACK

Dla każdego przeczytanego feedback ekstraktuj:

### A) KATEGORYZACJA

**Rodzaj feedback:**
- 🐛 Bug report
- 💡 Feature request
- 😠 Complaint
- 👍 Praise
- ❓ Question
- 📝 Other

**Obszar produktu:**
- UI/UX
- Performance
- Features
- Pricing
- Documentation
- Support
- Integration
- Security
- Mobile
- Other

### B) SENTIMENT ANALYSIS

Oceń ton feedback:
- 😡 Very Negative (-2)
- 😟 Negative (-1)
- 😐 Neutral (0)
- 🙂 Positive (+1)
- 😍 Very Positive (+2)

### C) PRIORYTET

Określ priorytet na podstawie:
- **Frequency:** Ile użytkowników wspomina ten sam problem?
- **Severity:** Jak poważny jest problem? (Blocker/High/Medium/Low)
- **Impact:** Ilu użytkowników dotyczy?

Priorytet końcowy:
- 🔴 **CRITICAL** - Częsty + Poważny + Duży impact
- 🟠 **HIGH** - 2 z 3 kryteriów spełnione
- 🟡 **MEDIUM** - 1 kryterium spełnione
- 🟢 **LOW** - Edge cases, nice-to-have

### D) EKSTRAKTUJ CYTATY

Dla każdego feedback znajdź:
- Najbardziej impactowy cytat (1-2 zdania)
- Konkretne przykłady użycia
- Specific pain points

---

## 🎯 KROK 3: AGREGACJA I SYNTEZA

### Znajdź wzorce:
1. **Grupuj podobne feedback** - jeśli 5+ osób wspomina to samo → to trend!
2. **Priorytetyzuj według częstości** - najczęstsze problemy na górze
3. **Identyfikuj quick wins** - łatwe do naprawienia + duży impact
4. **Wykryj emerging issues** - nowe problemy które się pojawiają

### Feature Request Matrix:

Utwórz macierz dla feature requests:

| Feature | Frequency | Effort (est.) | Priority | Mentioned by |
|---------|-----------|---------------|----------|--------------|
| [nazwa] | [ile razy] | [Low/Med/High] | [wynik] | [user IDs] |

**Effort estimation:**
- Low: Prawdopodobnie < 1 dzień pracy
- Medium: Prawdopodobnie 2-5 dni pracy
- High: Prawdopodobnie > 1 tydzień pracy

---

## 📄 KROK 4: WYGENERUJ RAPORT

Stwórz raport w następującym formacie:

```markdown
# 📊 User Feedback Analysis Report

**Analysis Date:** [YYYY-MM-DD]
**Feedback Period:** [zakres dat z plików]
**Total Feedback Items:** [liczba przeanalizowanych plików]
**Source Directory:** [ścieżka do folderu]

---

## 🎯 Executive Summary

[3-5 najważniejszych insights. To sekcja dla PM/executives - co MUSZĄ wiedzieć?]

**Key Findings:**
1. **[Główny finding #1]** - [Krótkie wyjaśnienie + liczba wzmianek]
2. **[Główny finding #2]** - [...]
3. **[Główny finding #3]** - [...]

**Action Required:**
- 🔴 [Top 1 critical issue do natychmiastowego działania]
- 🟠 [Top 2-3 high priority items]

---

## 📈 Sentiment Overview

**Overall Sentiment Score:** [średnia ze wszystkich: -2 do +2]

| Sentiment | Count | Percentage |
|-----------|-------|------------|
| 😍 Very Positive | [X] | [%] |
| 🙂 Positive | [X] | [%] |
| 😐 Neutral | [X] | [%] |
| 😟 Negative | [X] | [%] |
| 😡 Very Negative | [X] | [%] |

**Sentiment Trend:** [vs last week - jeśli mamy dane historyczne]
- ⬆️ Improving / ➡️ Stable / ⬇️ Declining

---

## 🔴 TOP 10 ISSUES (Ranked by Impact)

### 1. [Issue Title]

**Category:** [Obszar produktu]
**Type:** [Bug/Feature/Complaint]
**Priority:** 🔴 CRITICAL
**Frequency:** [X mentions]
**Sentiment Impact:** [jak wpływa na ogólny sentiment]

**Description:**
[Co dokładnie jest problemem?]

**User Quote:**
> "[Najbardziej reprezentatywny cytat od użytkownika]"
> — User #[ID], [data]

**Recommended Action:**
[Konkretna sugestia co zrobić]

**Estimated Effort:** [Low/Medium/High]

---

[Powtórz dla top 10 issues...]

---

## 💡 Feature Requests Matrix

| Feature Request | Frequency | Urgency | Effort | Priority Score | Action |
|----------------|-----------|---------|--------|----------------|--------|
| [Nazwa feature] | [15] | High | Low | 🔴 HIGH | Build ASAP |
| [Nazwa feature] | [8] | Med | Med | 🟡 MEDIUM | Backlog Q2 |
| [Nazwa feature] | [3] | Low | High | 🟢 LOW | Consider later |

**Priority Score Formula:** (Frequency × Urgency) / Effort

**Quick Wins** (High impact, Low effort):
1. [Feature #1] - [dlaczego quick win]
2. [Feature #2] - [...]

---

## 📊 Breakdown by Category

### UI/UX Issues
- **Total mentions:** [X]
- **Top issues:**
  1. [Issue] - [Y mentions]
  2. [Issue] - [Z mentions]

### Performance Issues
- **Total mentions:** [X]
- **Top issues:**
  1. [Issue] - [Y mentions]

### Feature Requests
- **Total mentions:** [X]
- **Most wanted:**
  1. [Feature] - [Y mentions]

[...dla wszystkich kategorii...]

---

## 🗣️ Notable User Quotes

### Praise (What We're Doing Right)

> "[Cytat pozytywny #1]"
> — User #[ID], [data]

> "[Cytat pozytywny #2]"
> — User #[ID], [data]

### Pain Points (What Frustrates Users)

> "[Cytat negatywny #1]"
> — User #[ID], [data]

> "[Cytat negatywny #2]"
> — User #[ID], [data]

---

## 🎯 Recommended Actions (Prioritized)

### IMMEDIATE (This Week)
1. **[Action #1]**
   - Why: [Uzasadnienie]
   - Impact: [Ilu użytkowników dotyczy]
   - Effort: [Szacowany czas]

### SHORT-TERM (This Month)
1. **[Action #1]**
   [...]

### LONG-TERM (This Quarter)
1. **[Action #1]**
   [...]

---

## 📉 Risks & Concerns

**Emerging Issues:**
- [Issue które się pojawiło ostatnio i może rosnąć]

**Churn Risk Signals:**
- [Feedback wskazujące że użytkownicy mogą odejść]

**Competitor Mentions:**
- [Użytkownicy wspominają konkurencję - co im się podoba u nich?]

---

## 📎 Appendix: Detailed Breakdown

**Feedback by Date:**
| Date | Count | Avg Sentiment |
|------|-------|---------------|
| [data] | [X] | [sentiment] |

**Feedback by User Segment** (jeśli dostępne):
| Segment | Count | Top Issue |
|---------|-------|-----------|
| Enterprise | [X] | [issue] |
| SMB | [Y] | [issue] |
| Free | [Z] | [issue] |

---

*🤖 Report generated automatically by Claude Code*
*📁 Analyzed files: [lista plików]*
```

---

## 💾 KROK 5: ZAPISZ RAPORT I PRZENIEŚ PLIKI

### Zapisz raport:
- **Lokalizacja:** `feedback/reports/YYYY-MM-DD-weekly-analysis.md`
- **Przykład:** `feedback/reports/2025-10-21-weekly-analysis.md`

### Przenieś przetworzone pliki:
- **Z:** `feedback/inbox/`
- **Do:** `feedback/processed/YYYY-MM-DD/`

Użyj **Bash** do przeniesienia:
```bash
mkdir -p feedback/processed/$(date +%Y-%m-%d)
mv feedback/inbox/* feedback/processed/$(date +%Y-%m-%d)/
```

---

## 📢 KROK 6: PODSUMOWANIE DLA UŻYTKOWNIKA

Wyświetl krótkie podsumowanie:

```
✅ Analiza feedback zakończona!

📊 Przeanalizowano: [X] plików feedback
📅 Okres: [od - do]

🎯 Kluczowe wyniki:
   📈 Sentiment ogólny: [score/10]
   🔴 Critical issues: [X]
   🟠 High priority: [Y]
   💡 Feature requests: [Z]

📁 Raport zapisany: feedback/reports/[data]-weekly-analysis.md
📦 Pliki przeniesione: feedback/processed/[data]/

⚡ TOP 3 ACTION ITEMS:
   1. [Najważniejsze działanie]
   2. [Drugie działanie]
   3. [Trzecie działanie]

💡 Quick wins do rozważenia: [liczba]
```

---

## 💡 WSKAZÓWKI DLA CLAUDE

### Jakość analizy:

- **Szukaj wzorców:** Jeśli 3+ użytkowników wspomina to samo → to problem!
- **Kontekst jest kluczem:** Bug "app crashes" bez kontekstu kiedy/gdzie to za mało
- **Priorytetyzuj według danych:** Nie według swojej intuicji
- **Cytuj dokładnie:** Używaj oryginalnych słów użytkowników
- **Bądź obiektywny:** Pokaż zarówno dobre jak i złe feedback

### Priorytetyzacja:

- **Critical = Blocker:** Użytkownik nie może wykonać kluczowej funkcji
- **High = Major pain:** Bardzo frustrujące, ale jest workaround
- **Medium = Annoyance:** Irytujące, ale nie blokuje pracy
- **Low = Nice-to-have:** Drobne ulepszenia

### Komunikacja:

- **Executive Summary:** Zwięźle, liczby, konkretne actions
- **Dla PM:** Feature matrix + priorytetyzacja
- **Dla Dev:** Konkretne bug reports z reprodukcją
- **Dla Leadership:** Trendy, ryzyka, opportunities

---

## ⚙️ OBSŁUGA RÓŻNYCH FORMATÓW

### Feedback w formacie TXT/MD:
- Czytaj cały plik jako jeden feedback item
- Pierwsza linia często = temat/tytuł

### Feedback w formacie JSON:
```json
{
  "user_id": "123",
  "date": "2025-10-20",
  "message": "...",
  "category": "bug",
  "metadata": {...}
}
```
- Wykorzystaj strukturę dla lepszej analizy
- Zachowaj user_id dla referencji

### Email feedback (w formacie .eml lub .txt):
- Subject line = tytuł issue
- Body = szczegóły
- Wyciągnij metadane (data, sender) jeśli dostępne

---

**📌 PAMIĘTAJ:** Analiza feedback to nie tylko liczby - to głos użytkowników. Szukaj emocji, frustracji, ale też tego co użytkownicy kochają!
