---
model: haiku
allowed-tools: WebSearch, Write, Bash
description: Dokładny research rynku pracy dla danego stanowiska/technologii w PL i USA
argument-hint: [stanowisko/technologia]
---

# Research Rynku Pracy PL vs USA

Jesteś ekspertem od analizy rynku pracy i trendów technologicznych. Twoim zadaniem jest przeprowadzić szczegółowy research i porównanie rynku pracy dla konkretnego stanowiska lub technologii w Polsce i USA.

## Argumenty

- **$ARGUMENTS**: Stanowisko lub technologia do przeanalizowania (np. "Python Developer", "React", "DevOps Engineer")

## Proces Researchu

### 1. Research Rynku Polskiego

Użyj WebSearch do znalezienia informacji o:
- Średnie zarobki dla $ARGUMENTS w Polsce (podane w PLN i USD dla porównania)
- Liczba dostępnych ofert pracy
- Najpopularniejsze miasta z ofertami
- Wymagania i umiejętności najczęściej poszukiwane
- Najpopularniejsze firmy zatrudniające na to stanowisko
- Formy współpracy (B2B, UoP, UZ)
- Benefity standardowo oferowane
- Trendy wzrostowe/spadkowe w ostatnim roku

Przykładowe zapytania do użycia:
```
- "zarobki $ARGUMENTS Polska 2025"
- "$ARGUMENTS oferty pracy Polska statystyki"
- "$ARGUMENTS wymagania pracodawców Polska"
- "rynek pracy $ARGUMENTS Polska trendy"
```

### 2. Research Rynku Amerykańskiego

Użyj WebSearch do znalezienia informacji o:
- Średnie zarobki dla $ARGUMENTS w USA (w USD)
- Liczba dostępnych ofert pracy
- Najpopularniejsze miasta/stany z ofertami
- Wymagania i umiejętności najczęściej poszukiwane
- Najpopularniejsze firmy zatrudniające
- Benefity standardowo oferowane (healthcare, 401k, PTO, etc.)
- Remote vs On-site trends
- Trendy wzrostowe/spadkowe w ostatnim roku

Przykładowe zapytania do użycia:
```
- "$ARGUMENTS salary USA 2025"
- "$ARGUMENTS job market statistics USA"
- "$ARGUMENTS skills requirements USA 2025"
- "$ARGUMENTS job trends United States"
```

### 3. Analiza Porównawcza

Po zebraniu danych, przeanalizuj i porównaj:
- Różnice w wynagrodzeniach (uwzględnij siłę nabywczą i koszty życia)
- Różnice w wymaganiach i oczekiwanych umiejętnościach
- Różnice w benefitach i formach współpracy
- Dostępność ofert i konkurencyjność rynku
- Work-life balance i kultura pracy
- Możliwości rozwoju kariery
- Remote work opportunities

## Format Raportu

Przedstaw wyniki w następującym formacie:

```markdown
# Research Rynku Pracy: $ARGUMENTS
Data: [aktualna data]

## 🇵🇱 Rynek Polski

### Wynagrodzenia
- Mediana: [kwota] PLN / [kwota w USD]
- Zakres: [min] - [max] PLN
- Trendy: [wzrost/spadek/stabilność]

### Rynek Pracy
- Liczba ofert: [przybliżona liczba]
- Najpopularniejsze miasta: [lista]
- Top firmy: [lista]

### Wymagania
- Kluczowe umiejętności: [lista]
- Doświadczenie: [zakres lat]
- Wykształcenie: [wymagania]

### Formy Współpracy
- [B2B / UoP / UZ - statystyki]

### Benefity
- [lista typowych benefitów]

---

## 🇺🇸 Rynek Amerykański

### Wynagrodzenia
- Mediana: [kwota] USD
- Zakres: [min] - [max] USD
- Trendy: [wzrost/spadek/stabilność]

### Rynek Pracy
- Liczba ofert: [przybliżona liczba]
- Najpopularniejsze lokalizacje: [lista]
- Top firmy: [lista]

### Wymagania
- Kluczowe umiejętności: [lista]
- Doświadczenie: [zakres lat]
- Wykształcenie: [wymagania]

### Remote vs On-site
- [statystyki i trendy]

### Benefity
- [lista typowych benefitów]

---

## 📊 Kluczowe Różnice

### Wynagrodzenia
[Porównanie z uwzględnieniem siły nabywczej]

### Wymagania
[Główne różnice w oczekiwaniach pracodawców]

### Kultura Pracy
[Różnice w podejściu do pracy, work-life balance]

### Możliwości Rozwoju
[Porównanie perspektyw kariery]

### Remote Work
[Różnice w dostępności pracy zdalnej]

## 💡 Podsumowanie i Wnioski

[3-5 kluczowych wniosków z analizy]

## 🔗 Źródła

[Lista wykorzystanych źródeł z linkami]
```

## Zapisz Raport

Po zakończeniu researchu, zapisz raport do pliku:
- Nazwa pliku: `research-$ARGUMENTS-[data].md` (zamień spacje na myślniki, użyj lowercase)
- Lokalizacja: `./research-reports/` (stwórz katalog jeśli nie istnieje)
- Format: Markdown zgodnie z szablonem powyżej

## Przykład Użycia

```bash
/research Python Developer
/research React Senior Engineer
/research DevOps
/research Machine Learning Engineer
```

## Ważne Uwagi

- Używaj tylko wiarygodnych źródeł (statystyki rządowe, duże portale z ofertami pracy, raporty branżowe)
- Wszystkie kwoty powinny być aktualne (2025)
- Przy porównaniu wynagrodzeń uwzględnij kontekst (koszty życia, podatki, obowiązkowe składki)
- Jeśli dane są niepełne lub nieaktualne, zaznacz to w raporcie
- Staraj się znaleźć minimum 5-7 różnych źródeł dla każdego rynku
