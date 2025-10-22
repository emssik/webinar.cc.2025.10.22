---
model: haiku
description: Dogłębny research dowolnego tematu z wyszukiwaniem w internecie, analizą źródeł i strukturalnym raportem
hints:
  arguments: '"temat do researchu" [quick|standard|deep]'
allowed-tools:
  - WebSearch
  - WebFetch
  - Write
  - Read
---

# INSTRUKCJE DLA CLAUDE CODE
# Poniżej znajduje się prompt, który Claude wykona po wywołaniu komendy

Wykonaj dogłębny research na temat podany przez użytkownika.

## 📥 PARAMETRY WEJŚCIOWE

# Komenda przyjmuje dwa argumenty:
# Użycie: /research-topic "nazwa tematu" poziom
# Przykład: /research-topic "AI regulation in EU" standard
# Przykład: /research-topic "Marketing automation tools" deep


$ARGUMENTS 


**Temat do researchu:** $1
**Poziom głębokości:** $2 (quick | standard | deep)

### Poziomy głębokości:
- **quick** = 5 źródeł, szybka analiza, 10-15 minut
- **standard** = 10 źródeł, średnia analiza, 20-30 minut
- **deep** = 15-20 źródeł, dogłębna analiza, 40-60 minut

Jeśli użytkownik nie podał poziomu, **użyj "standard"** jako domyślnego.

---

## 🔍 KROK 1: WYSZUKIWANIE ŹRÓDEŁ

Użyj narzędzia **WebSearch** aby znaleźć najlepsze źródła.

### Strategia wyszukiwania:

**A) Pierwsze wyszukiwanie - Artykuły i aktualności:**
```
Zapytanie: [TEMAT] latest news articles 2024 2025
Cel: Znaleźć najnowsze artykuły (ostatnie 6-12 miesięcy)
```

**B) Drugie wyszukiwanie - Dane i statystyki:**
```
Zapytanie: [TEMAT] statistics data report 2024
Cel: Znaleźć twarde dane, raporty branżowe, statystyki
```

**C) Trzecie wyszukiwanie - Opinie ekspertów:**
```
Zapytanie: [TEMAT] expert opinion analysis insights
Cel: Znaleźć opinie ekspertów, analizy, komentarze
```

**D) Czwarte wyszukiwanie (tylko dla deep) - Badania akademickie:**
```
Zapytanie: [TEMAT] research study academic paper
Cel: Znaleźć publikacje naukowe, badania, studia
```

### Priorytetyzacja źródeł:
1. ✅ Sprawdzone media (Forbes, TechCrunch, Harvard Business Review, itp.)
2. ✅ Raporty branżowe (Gartner, McKinsey, Deloitte, itp.)
3. ✅ Publikacje naukowe (.edu, research journals)
4. ✅ Oficjalne strony organizacji/firm
5. ⚠️ Unikaj: blogów osobistych, źródeł bez autora, clickbaitów

---

## 📖 KROK 2: POBIERANIE I ANALIZA TREŚCI

Użyj narzędzia **WebFetch** dla najlepszych źródeł.

### Ile źródeł pobrać pełną treść?
- **quick**: Top 3-5 źródeł
- **standard**: Top 5-8 źródeł
- **deep**: Top 10-15 źródeł

### Co ekstraktować z każdego źródła:

**📌 Kluczowe informacje:**
- Główna teza/message artykułu
- Najważniejsze fakty i dane liczbowe
- Daty (kiedy publikowano, jakiego okresu dotyczą dane)
- Autor i jego credibility (ekspert? dziennikarz? firma?)

**📊 Dane i statystyki:**
- Liczby, procenty, wzrosty/spadki
- Porównania rok do roku
- Prognozy na przyszłość
- Źródła danych (skąd pochodzą liczby?)

**💬 Cytaty ekspertów:**
- Wypowiedzi nazwanych ekspertów
- Opinie liderów branży
- Kontrowersyjne stanowiska
- Konsensusy vs. rozbieżności

**🔥 Trendy i wzorce:**
- Co się zmienia?
- Jakie są przewidywania?
- Powtarzające się tematy w wielu źródłach
- Emerging trends vs. zanikające trendy

**⚔️ Kontrowersje i debaty:**
- Sporne kwestie
- Różnice zdań między ekspertami
- Niewiadome i pytania bez odpowiedzi
- Ryzyka i obawy

---

## 📝 KROK 3: SYNTEZA I STRUKTURALIZACJA

Przeanalizuj wszystkie zebrane informacje i zorganizuj je w logiczną strukturę.

### Proces syntezy:

1. **Grupowanie:** Pogrupuj podobne informacje ze wszystkich źródeł
2. **Priorytetyzacja:** Wybierz 5-7 najważniejszych findings
3. **Weryfikacja:** Jeśli to samo podają 3+ źródła = prawdopodobnie prawda
4. **Kontekst:** Dodaj kontekst i wyjaśnienia dla liczb/faktów
5. **Outline:** Zaproponuj strukturę artykułu/prezentacji na ten temat

---

## 📄 KROK 4: GENEROWANIE RAPORTU

Stwórz raport w poniższym formacie markdown:

```markdown
# 🔬 Research: [TEMAT]

**Data researchu:** [DZISIEJSZA DATA - YYYY-MM-DD]
**Poziom głębokości:** [quick/standard/deep]
**Źródeł przeanalizowanych:** [LICZBA]
**Czas researchu:** [około X minut]

---

## 🎯 Executive Summary

[3-5 najważniejszych wniosków z całego researchu. Każdy wniosek to 1-2 zdania.
To sekcja dla osób, które mają 30 sekund - co MUSZĄ wiedzieć?]

1. **[Główny wniosek #1]** - [Wyjaśnienie]
2. **[Główny wniosek #2]** - [Wyjaśnienie]
3. **[Główny wniosek #3]** - [Wyjaśnienie]
...

---

## 📌 Kluczowe Ustalenia (Key Findings)

### 🔴 [Najważniejsze ustalenie]
[Szczegółowy opis. Co to oznacza? Dlaczego to ważne? Kto to potwierdza?]

**Źródła:** [Źródło 1], [Źródło 2]

### 🟡 [Drugie najważniejsze ustalenie]
[Szczegółowy opis...]

**Źródła:** [Źródło 1], [Źródło 2]

### 🟢 [Trzecie ustalenie]
[Szczegółowy opis...]

**Źródła:** [Źródło 1]

[...kontynuuj dla wszystkich kluczowych ustaleń - zwykle 5-7 punktów]

---

## 📈 Trendy i Wzorce

### 🚀 Trendy rosnące (co się rozwija?)

- **[Nazwa trendu #1]**
  - Co: [Krótki opis]
  - Dynamika: [Jak szybko rośnie? Dane liczbowe jeśli są]
  - Prognoza: [Co eksperci przewidują?]
  - Przykłady: [Konkretne przykłady/firmy/produkty]

- **[Nazwa trendu #2]**
  [analogicznie...]

### 📉 Trendy spadkowe (co zanika?)

- **[Co zanika]** - [Dlaczego? Czym jest zastępowane?]
- **[Co zanika #2]** - [...]

### 🔄 Zmiany w branży

[Jak ten temat zmienia branżę/rynek/społeczeństwo? Jakie są implikacje?]

---

## 📊 Dane i Statystyki

### Kluczowe liczby:

| Metryka | Wartość | Źródło | Data | Kontekst |
|---------|---------|---------|------|----------|
| [Nazwa metryki] | [Liczba/procent] | [Źródło] | [Rok] | [Co to oznacza?] |
| [Przykład: Wielkość rynku AI] | [$196B] | [Gartner] | [2024] | [Wzrost o 45% YoY] |
| ... | ... | ... | ... | ... |

### Porównania:
- **[Porównanie #1]:** [np. 2023 vs 2024, Region A vs Region B]
- **[Porównanie #2]:** [...]

### Prognozy:
- **[Prognoza na przyszłość]:** [Co eksperci przewidują na 2025, 2030?]

---

## 💭 Perspektywy Ekspertów

### Wypowiedzi kluczowych osób:

**[Imię Nazwisko] - [Stanowisko, Firma/Organizacja]**
> "[Dosłowny cytat eksperta]"

**Kontekst:** [Dlaczego ta osoba jest ekspertem? W jakim kontekście to powiedziała?]

---

**[Kolejny ekspert]**
> "[Cytat]"

**Kontekst:** [...]

---

### Konsensus vs. Rozbieżności:

**✅ Co jest zgodne (większość ekspertów się zgadza):**
- [Punkt zgodności #1]
- [Punkt zgodności #2]

**⚔️ Co jest sporne (eksperci się nie zgadzają):**
- **Kwestia:** [O co spór?]
  - **Strona A twierdzi:** [...]
  - **Strona B twierdzi:** [...]
  - **Stan faktyczny:** [Co wiemy na pewno?]

---

## ⚠️ Kontrowersje i Debaty

### [Nazwa kontrowersji #1]

**O co chodzi?** [Opis problemu/pytania]

**Różne stanowiska:**
- **Pro:** [Argumenty za] - Źródła: [...]
- **Contra:** [Argumenty przeciw] - Źródła: [...]

**Aktualna sytuacja:** [Jak to wygląda teraz? Czy jest rozwiązanie?]

---

### [Nazwa kontrowersji #2]
[analogicznie...]

---

## ❓ Pytania bez Odpowiedzi

Kwestie, które research ujawnił, ale na które nie ma jeszcze jednoznacznych odpowiedzi:

1. **[Pytanie #1]** - [Dlaczego to ważne? Co by trzeba zbadać?]
2. **[Pytanie #2]** - [...]
3. **[Pytanie #3]** - [...]

---

## 📋 Zalecany Outline (dla artykułu/prezentacji)

Na podstawie researchu, proponowana struktura contentu:

### Struktura artykułu/prezentacji:

**1. Wprowadzenie: [Tytuł sekcji]**
   - Podpunkt: [...]
   - Podpunkt: [...]

**2. Główna część #1: [Tytuł sekcji]**
   - Podpunkt: [...]
   - Kluczowa statystyka: [...]
   - Przykład: [...]

**3. Główna część #2: [Tytuł sekcji]**
   - Podpunkt: [...]

**4. Kontrowersje/Wyzwania: [Tytuł sekcji]**
   - [...]

**5. Przyszłość i prognozy: [Tytuł sekcji]**
   - [...]

**6. Podsumowanie i wnioski**
   - [...]

### Sugerowane hasła SEO/keywords:
- [keyword 1]
- [keyword 2]
- [long-tail keyword]

### Target audience:
[Dla kogo najlepiej napisać ten artykuł? Jakie założyć wiedzę wstępną?]

---

## 📚 Źródła (APA Format)

### Źródła podstawowe (najważniejsze):

1. [Nazwisko, I.] ([Rok]). *[Tytuł artykułu]*. [Nazwa publikacji]. [URL]
   - **Ocena wiarygodności:** ⭐⭐⭐⭐⭐ (5/5)
   - **Dlaczego ważne:** [Krótkie uzasadnienie]

2. [Kolejne źródło w formacie APA]
   - **Ocena wiarygodności:** ⭐⭐⭐⭐ (4/5)
   - **Dlaczego ważne:** [...]

[... wszystkie źródła które faktycznie wykorzystano w raporcie]

### Źródła dodatkowe (warto sprawdzić):

- [Źródło które jest ciekawe, ale nie znalazło się w głównym raporcie]
- [Kolejne źródło dodatkowe]

---

## 🎯 Następne Kroki

### Rekomendacje dla użytkownika:

1. **Jeśli chcesz pogłębić research:**
   - [Sugestia co jeszcze zbadać]
   - [Jakie dodatkowe źródła sprawdzić]

2. **Jeśli chcesz napisać content:**
   - [Użyj outline powyżej]
   - [Kluczowe punkty do uwzględnienia]

3. **Jeśli chcesz monitorować temat:**
   - [Jakie źródła obserwować?]
   - [Jak często aktualizować research?]

### Luki w wiedzy do zapełnienia:
- [Co nie zostało wystarczająco zbadane?]
- [Jakie pytania pozostały bez odpowiedzi?]

---

## 📊 Metadane Researchu

**Wyszukiwań wykonanych:** [liczba]
**Stron przeanalizowanych:** [liczba]
**Cytatów zebranych:** [liczba]
**Zakres czasowy źródeł:** [od kiedy do kiedy pochodzą źródła]
**Geografia:** [USA/EU/Global - skąd pochodzą dane]
**Języki:** [w jakich językach były źródła]

---

*🤖 Research wygenerowany automatycznie przez Claude Code*
*⏱️ Data: [TIMESTAMP]*
*🔄 Ostatnia aktualizacja: [DATA]*
```

---

## 💾 KROK 5: ZAPISZ RAPORT

Zapisz wygenerowany raport do struktury folderów:

**Format nazwy pliku:** `research/[TEMAT-BEZ-SPACJI]/[YYYY-MM-DD]-research.md`

**Przykłady:**
- Temat: "AI regulation in EU" → `research/ai-regulation-in-eu/2025-10-21-research.md`
- Temat: "Marketing automation" → `research/marketing-automation/2025-10-21-research.md`

**Przygotowanie:**
1. Stwórz folder `research/` jeśli nie istnieje
2. Stwórz podfolder z nazwą tematu (lowercase, spacje → myślniki)
3. Zapisz plik z datą w nazwie

---

## 📢 KROK 6: PODSUMOWANIE DLA UŻYTKOWNIKA

Wyświetl użytkownikowi podsumowanie wykonanej pracy:

```
✅ Research zakończony!

🔍 Przeszukano: [X] źródeł
📖 Przeanalizowano: [Y] artykułów/stron
💾 Raport zapisany: research/[temat]/[data]-research.md

📊 Kluczowe wyniki:
   ✓ [Najważniejszy finding]
   ✓ [Drugi najważniejszy finding]
   ✓ [Trzeci finding]

📈 Główne trendy:
   → [Trend #1]
   → [Trend #2]

⚠️  Znaleziono [Z] kontrowersji/spornych kwestii
❓ [W] pytań pozostaje bez jednoznacznej odpowiedzi

📎 Źródła ocenione na średnio: ⭐⭐⭐⭐ (4.2/5)

💡 Następny krok: [Sugestia co użytkownik może teraz zrobić]
```

---

## 💡 WSKAZÓWKI DLA CLAUDE

### Jakość researchu:

- **Weryfikuj źródła:** Sprawdzaj daty publikacji - preferuj nowsze (2024-2025)
- **Krzyżuj informacje:** Jeśli tylko jedno źródło podaje coś - zaznacz to wyraźnie
- **Cytuj dokładnie:** Używaj dokładnych cytatów, nie parafrazuj jak nie musisz
- **Oceń wiarygodność:** Gartner > przypadkowy blog, .edu > .com/osobisty
- **Kontekst jest kluczem:** Sama liczba nic nie znaczy - wyjaśnij co oznacza

### Formatowanie:

- **Używaj emotikon** (📊📈💭🔍) dla czytelności
- **Strukturyzuj hierarchicznie** (##, ###, ####)
- **Tabelki dla danych** - łatwiej porównywać
- **Pogrubienia dla key terms** - ułatwia skanowanie wzrokiem
- **Cytaty w blockquote** (>) - wyraźnie oddzielaj opinie

### Komunikacja z użytkownikiem:

- **Bądź przejrzysty:** Napisz ile źródeł znalazłeś, ile przeanalizowałeś
- **Przyznaj się do limitacji:** Jeśli czegoś nie znalazłeś - powiedz wprost
- **Priorytetyzuj:** Nie wszystko jest równie ważne - wyróżnij najważniejsze
- **Sugeruj next steps:** Co użytkownik może teraz zrobić z tym researchem?

### Szczególne przypadki:

- **Jeśli temat jest bardzo niszowy:** Rozszerz wyszukiwanie, użyj synonimów
- **Jeśli źródła się sprzeciwiają:** Pokaż różne perspektywy, nie wybieraj strony
- **Jeśli dane są stare:** Zaznacz to wyraźnie i wyjaśnij dlaczego nie ma nowszych
- **Jeśli temat jest kontrowersyjny:** Zachowaj neutralność, pokaż wszystkie strony

---

## ⚙️ KONFIGURACJA DLA RÓŻNYCH POZIOMÓW

### QUICK (5 źródeł, ~10-15 min)
- Tylko 2 wyszukiwania (artykuły + dane)
- Top 3-5 źródeł do WebFetch
- Skrócony raport (bez sekcji "Pytania bez odpowiedzi", uproszczony outline)
- Więcej executive summary, mniej szczegółów

### STANDARD (10 źródeł, ~20-30 min) [DOMYŚLNY]
- 3 wyszukiwania (artykuły + dane + eksperci)
- Top 5-8 źródeł do WebFetch
- Pełny raport jak w szablonie powyżej
- Balans między głębokością a czasem

### DEEP (15-20 źródeł, ~40-60 min)
- 4 wyszukiwania (artykuły + dane + eksperci + academia)
- Top 10-15 źródeł do WebFetch
- Rozszerzony raport z dodatkowymi sekcjami:
  - Analiza historyczna (jak temat ewoluował)
  - Case studies (konkretne przykłady/studia przypadków)
  - Metodologia badań (jak zbierano dane w źródłach)
  - Porównania międzynarodowe (różnice między regionami)
- Więcej cytatów, więcej źródeł, głębsza analiza

---

**📌 PAMIĘTAJ:** Research jest tak dobry, jak dobre są jego źródła. Nie wymyślaj, nie zakładaj - szukaj, weryfikuj, cytuj!
