---
model: haiku
description: Analizuje notatki ze spotkania i wyciąga kluczowe insights, tematy, decyzje i action items
hints:
  arguments: "ścieżka/do/notatek.md [--verbose]"
allowed-tools:
  - Read
  - Write
  - Grep
---

# INSTRUKCJE DLA CLAUDE CODE
# Wszystko poniżej tej linii to prompt, który Claude otrzyma po wywołaniu komendy

Przeanalizuj notatki ze spotkania i przygotuj raport.

## 1️⃣ PARSUJ ARGUMENTY
# $ARGUMENTS to wszystko co użytkownik wpisze po nazwie komendy
# Przykład: /analyze-meeting notatki.md --verbose
# Przykład: /analyze-meeting notatki.md

Sprawdź czy w $ARGUMENTS jest flaga `--verbose`:
- Jeśli TAK → tryb PEŁNY RAPORT
- Jeśli NIE → tryb SKRÓCONY (tylko kluczowe info + top 3 akcje)

Wyciągnij ścieżkę do pliku z notatkami (usuń `--verbose` jeśli jest).

Jeśli użytkownik nie podał pliku, zapytaj o ścieżkę do notatek.

## 2️⃣ WCZYTAJ NOTATKI

Wczytaj plik z notatkami.

## 3️⃣ PRZEPROWADŹ ANALIZĘ

Przeanalizuj notatki pod kątem:

### A) KLUCZOWE TEMATY
- Zidentyfikuj główne tematy dyskusji (3-7 tematów)
- Dla każdego tematu napisz 1-2 zdania podsumowania
- Oceń ważność każdego tematu: 🔴 Krytyczny | 🟡 Ważny | 🟢 Informacyjny

### B) DECYZJE I USTALENIA
- Wylistuj wszystkie podjęte decyzje
- Dla każdej decyzji zanotuj:
  - Co postanowiono?
  - Kto odpowiedzialny?
  - Czy są warunki/zastrzeżenia?

### C) ACTION ITEMS (Zadania do wykonania)
- Wyciągnij WSZYSTKIE zadania i akcje do wykonania
- Dla każdego zadania określ:
  - 📋 Co trzeba zrobić? (jasny, konkretny opis)
  - 👤 Kto odpowiedzialny? (jeśli było wspomniane)
  - 📅 Termin? (jeśli był określony)
  - ⚡ Priorytet: Pilne | Ważne | Normalne

### D) SENTIMENT I ATMOSFERA
- Jaka była ogólna atmosfera spotkania?
- Czy były kontrowersje lub silne różnice zdań?
- Jakie były główne obawy/ryzyka wspomniane?
- Co poszło dobrze?

### E) PYTANIA BEZ ODPOWIEDZI
- Wylistuj pytania które zostały podniesione, ale nie rozwiązane
- Zaznacz co wymaga dalszej dyskusji/researchu

## 4️⃣ WYGENERUJ RAPORT

### TRYB SKRÓCONY (bez --verbose)

Jeśli użytkownik NIE użył `--verbose`, wyświetl tylko:

```markdown
# 📊 Podsumowanie Spotkania

**Źródło:** [NAZWA PLIKU]
**Data:** [DZISIEJSZA DATA]

## 🎯 Kluczowe Wnioski

[2-4 najważniejsze punkty ze spotkania - konkretnie i zwięźle]

## ⚡ TOP 3 Priorytetowe Akcje

1. **[Najważniejsza akcja]**
   👤 [Osoba] | 📅 [Termin lub "ASAP"]

2. **[Druga akcja]**
   👤 [Osoba] | 📅 [Termin]

3. **[Trzecia akcja]**
   👤 [Osoba] | 📅 [Termin]

---
*💡 Użyj `/analyze-meeting [plik] --verbose` dla pełnego raportu*
```

**NIE zapisuj tego do pliku - tylko wyświetl użytkownikowi.**

---

### TRYB PEŁNY (z --verbose)

Jeśli użytkownik użył `--verbose`, stwórz raport w następującym formacie markdown:

```markdown
# 📊 Analiza Spotkania

**Data utworzenia raportu:** [DZISIEJSZA DATA]
**Źródło:** [NAZWA PLIKU Z NOTATKAMI]

---

## 🎯 Executive Summary (3-5 najważniejszych punktów)

1. [Najważniejszy insight/decyzja]
2. [Drugi najważniejszy punkt]
3. [Trzeci punkt]
...

---

## 📌 Kluczowe Tematy

### 🔴 [Nazwa tematu krytycznego]
[Podsumowanie 1-2 zdania]

### 🟡 [Nazwa tematu ważnego]
[Podsumowanie 1-2 zdania]

### 🟢 [Nazwa tematu informacyjnego]
[Podsumowanie 1-2 zdania]

---

## ✅ Podjęte Decyzje

1. **[Tytuł decyzji]**
   - **Co:** [Opis decyzji]
   - **Kto:** [Odpowiedzialna osoba/zespół]
   - **Warunki:** [Jeśli są]

2. **[Następna decyzja]**
   ...

---

## 🎬 Action Items (Zadania)

### ⚡ PILNE

- [ ] **[Zadanie pilne]**
  👤 Odpowiedzialny: [Osoba]
  📅 Termin: [Data]
  📝 Szczegóły: [Dodatkowe info]

### 📍 WAŻNE

- [ ] **[Zadanie ważne]**
  👤 Odpowiedzialny: [Osoba]
  📅 Termin: [Data]

### 📋 NORMALNE

- [ ] **[Zadanie normalne]**
  👤 Odpowiedzialny: [Osoba]
  📅 Termin: [Data]

---

## 🌡️ Atmosfera i Sentiment

**Ogólny nastrój:** [Pozytywny/Neutralny/Napięty/itp.]

**Co poszło dobrze:**
- [Punkt 1]
- [Punkt 2]

**Obawy i ryzyka:**
- [Obawa 1]
- [Ryzyko 2]

**Kontrowersje/różnice zdań:**
- [Jeśli były]

---

## ❓ Otwarte Pytania (wymagają dalszej dyskusji)

1. [Pytanie bez odpowiedzi #1]
2. [Pytanie bez odpowiedzi #2]
3. ...

---

## 📎 Następne Kroki

1. [Główny następny krok]
2. [Kolejny krok]
3. [Sugerowane follow-up spotkanie/research]

---

*🤖 Raport wygenerowany automatycznie przez Claude Code*
```

## 5️⃣ ZAPISZ RAPORT (tylko w trybie --verbose)

**TYLKO dla trybu PEŁNEGO (--verbose):**

Zapisz raport do pliku:
- Lokalizacja: `meetings/analiza-[NAZWA-PLIKU-WEJSCIOWEGO]-[DATA].md`
- Przykład: `meetings/analiza-daily-standup-2025-10-21.md`

Jeśli folder `meetings/` nie istnieje, stwórz go najpierw.

Wyświetl użytkownikowi podsumowanie:

```
✅ Pełna analiza zakończona!

📊 Znaleziono:
   - [X] kluczowych tematów
   - [Y] decyzji
   - [Z] zadań do wykonania
   - [W] otwartych pytań

📁 Raport zapisany: meetings/analiza-[nazwa]-[data].md

⚡ PILNE zadania wymagające uwagi: [liczba]
```

**Dla trybu SKRÓCONEGO (bez --verbose):**

Nie zapisuj nic do pliku - raport został już wyświetlony użytkownikowi w kroku 4️⃣.

---

# 💡 WSKAZÓWKI DLA CLAUDE

**Dla OBUDWU trybów:**
- Bądź dokładny - nie pomijaj żadnych action items ani decyzji
- Priorytetyzuj według kontekstu (nie wszystko jest pilne)
- Używaj emotikon dla lepszej czytelności (📌🎯✅❓📊)
- Jeśli czegoś nie ma w notatkach, napisz "Nie określono" zamiast wymyślać
- Zachowaj profesjonalny, ale przyjazny ton

**Specjalnie dla trybu SKRÓCONEGO (bez --verbose):**
- Wybierz NAPRAWDĘ najważniejsze punkty - maksymalny fokus
- TOP 3 akcje = te które mają największy wpływ lub są najpilniejsze
- Bądź ultra-zwięzły - każde słowo musi się liczyć
- Użytkownik chce szybko zrozumieć "co z tego wynika" bez czytania 5 stron

**Specjalnie dla trybu PEŁNEGO (--verbose):**
- Uwzględnij WSZYSTKIE szczegóły z notatek
- Nie skracaj - lepiej za dużo niż za mało informacji
- W razie wątpliwości co do priorytetu - pytaj użytkownika
