---
model: haiku
description: Wykonuje deployment readiness check - testy, security, build, migracje
hints:
  arguments: "[branch-name]"
allowed-tools:
  - Bash
  - Read
  - Write
  - Grep
  - Glob
---

# INSTRUKCJE DLA CLAUDE CODE

Wykonaj kompleksowy deployment readiness check przed wdrożeniem na produkcję.

## 📥 PARAMETRY WEJŚCIOWE

**Branch do sprawdzenia:** $ARGUMENTS (domyślnie: current branch)

Jeśli użytkownik nie podał brancha, użyj aktualnie checkoutowanego brancha.

---

## ✅ KROK 1: PRE-CHECK - PODSTAWOWE INFORMACJE

### Zbierz informacje o środowisku:

Użyj **Bash** aby sprawdzić:

```bash
# Aktualny branch
git branch --show-current

# Ostatni commit
git log -1 --oneline

# Status git (czy są uncommitted changes)
git status --short

# Różnice względem main/master
git diff origin/main --stat
```

**⚠️ FAIL FAST jeśli:**
- Są uncommitted changes → Błąd: "Uncommitted changes detected. Commit or stash first."
- Branch nie jest up-to-date z origin → Ostrzeżenie: "Branch not pushed to origin."

---

## 🧪 KROK 2: TESTY - FAIL FAST IF ANY FAIL

### A) Sprawdź czy testy istnieją

Użyj **Glob** aby znaleźć pliki testowe:
- `**/*.test.js`, `**/*.test.ts`
- `**/*.spec.js`, `**/*.spec.ts`
- `**/*_test.py`, `**/test_*.py`

Jeśli nie ma testów → **OSTRZEŻENIE** (ale kontynuuj)

### B) Uruchom wszystkie testy

Wykryj test runner na podstawie plików w projekcie:

**Dla JavaScript/TypeScript:**
```bash
# package.json → sprawdź "scripts.test"
if [ -f "package.json" ]; then
  npm test
fi
```

**Dla Python:**
```bash
# pytest
if [ -f "pytest.ini" ] || [ -f "setup.py" ]; then
  pytest
fi
```

**Dla inne języki/frameworki:**
- Java: `mvn test`
- Go: `go test ./...`
- Ruby: `rake test`

**⚠️ FAIL FAST jeśli:**
- Jakikolwiek test fails → **BŁĄD KRYTYCZNY** - STOP, nie deploy!
- Return: `deployment-checklist-FAILED.md` z błędami

---

## 🔍 KROK 3: CODE QUALITY CHECKS

### A) Usuń debug code

Użyj **Grep** aby znaleźć:

**JavaScript/TypeScript:**
```
Pattern: console\.(log|debug|warn|error|info)
Pattern: debugger
```

**Python:**
```
Pattern: print\(
Pattern: import pdb; pdb\.set_trace\(\)
Pattern: breakpoint\(\)
```

**Java:**
```
Pattern: System\.out\.println
```

**⚠️ OSTRZEŻENIE jeśli:**
- Znaleziono `console.log` lub podobne → Lista plików + lokalizacje
- To nie blokuje deployment, ale zalecamy usunięcie

### B) Sprawdź TODO/FIXME comments

```
Pattern: (TODO|FIXME|XXX|HACK):
```

**📊 RAPORTUJ:**
- Liczba TODO: [X]
- Liczba FIXME: [Y]
- Krytyczne FIXME (w prod code): [Z]

---

## 🔐 KROK 4: SECURITY CHECKS

### A) Skanuj zależności

**Dla Node.js:**
```bash
npm audit --json
```

**Dla Python:**
```bash
pip-audit || safety check
```

**⚠️ FAIL jeśli:**
- Critical vulnerabilities > 0 → **BŁĄD** - musisz naprawić przed deploy
- High vulnerabilities > 5 → **OSTRZEŻENIE** - rozważ fix

### B) Sprawdź hardcoded secrets

Użyj **Grep** aby znaleźć potencjalne secrets:

```
Pattern: (password|secret|api_key|access_token|private_key)\s*=\s*["'][^"']+["']
Pattern: (AWS_ACCESS_KEY|DATABASE_URL|STRIPE_KEY)
```

**⚠️ FAIL jeśli:**
- Znaleziono hardcoded secrets → **BŁĄD KRYTYCZNY** - nigdy nie commituj secrets!

### C) Sprawdź .env jest w .gitignore

```bash
grep -q "^\.env$" .gitignore
```

**⚠️ OSTRZEŻENIE jeśli:**
- `.env` nie jest w `.gitignore`
- `.env` jest committowany w repo

---

## 🗄️ KROK 5: DATABASE MIGRATIONS

### Sprawdź czy migracje są aktualne

**Dla Node.js (Prisma/Sequelize/TypeORM):**
```bash
# Prisma
npx prisma migrate status

# Sequelize
npx sequelize-cli db:migrate:status
```

**Dla Python (Django/Alembic):**
```bash
# Django
python manage.py showmigrations --plan | grep "\[ \]"

# Alembic
alembic current
```

**Dla Ruby on Rails:**
```bash
rails db:migrate:status
```

**⚠️ OSTRZEŻENIE jeśli:**
- Są unapplied migrations → Wymień które
- Sugestia: Zastanów się czy należy uruchomić przed deployment

---

## 🏗️ KROK 6: BUILD CHECK

### A) Zweryfikuj czy build succeeds

**Dla JavaScript/TypeScript:**
```bash
npm run build
```

**Dla Python:**
```bash
python -m build || python setup.py bdist_wheel
```

**Dla Go:**
```bash
go build ./...
```

**⚠️ FAIL jeśli:**
- Build fails → **BŁĄD KRYTYCZNY** - nie można deploy

### B) Sprawdź bundle size (dla web apps)

**Tylko dla JS/TS webapps:**
```bash
# Sprawdź rozmiar głównego bundle
du -sh dist/ || du -sh build/
```

**⚠️ OSTRZEŻENIE jeśli:**
- Bundle size > 500KB increase vs. last deploy
- Sugeruj: Rozważ code splitting lub lazy loading

---

## 🌍 KROK 7: ENVIRONMENT VARIABLES CHECK

### Sprawdź czy wszystkie required env vars są zdefiniowane

**A) Znajdź używane env vars w kodzie:**

Użyj **Grep**:
```
Pattern: process\.env\.([A-Z_]+)
Pattern: os\.getenv\(['"']([A-Z_]+)['"]
Pattern: ENV\[['"]([A-Z_]+)['"]\]
```

**B) Sprawdź .env.example:**

```bash
if [ -f ".env.example" ]; then
  # Lista required vars z .env.example
  cat .env.example
fi
```

**⚠️ OSTRZEŻENIE:**
- Lista wszystkich znalezionych env vars
- Przypomnienie: Upewnij się że są ustawione w production environment

---

## 📊 KROK 8: WYGENERUJ RAPORT

Na podstawie wszystkich checks, wygeneruj raport:

### Jeśli wszystkie checks PASSED:

```markdown
# ✅ Deployment Checklist - PASSED

**Date:** [YYYY-MM-DD HH:MM]
**Branch:** [branch-name]
**Commit:** [commit hash] - [commit message]

---

## 🎉 ALL CHECKS PASSED

Deployment is ready to proceed!

---

## ✅ Test Results

- **Total tests run:** [X]
- **Passed:** [X]
- **Failed:** 0
- **Duration:** [Xs]

---

## ✅ Code Quality

- **Debug statements:** None found ✓
- **TODO comments:** [X] (informational)
- **FIXME comments:** [Y] (non-critical)

---

## ✅ Security

- **Dependency vulnerabilities:**
  - Critical: 0 ✓
  - High: [X] (acceptable)
  - Medium: [Y]
  - Low: [Z]
- **Hardcoded secrets:** None found ✓
- **.env protection:** Properly gitignored ✓

---

## ✅ Database

- **Migration status:** All migrations applied ✓
- **Pending migrations:** None

---

## ✅ Build

- **Build status:** Success ✓
- **Build time:** [Xs]
- **Bundle size:** [XMB] ([+/-Y% vs last build])

---

## 📋 Environment Variables

Required environment variables found in code:
- `DATABASE_URL`
- `API_KEY`
- `SECRET_KEY`
[...]

⚠️ **Reminder:** Ensure these are set in production environment!

---

## 🚀 Ready to Deploy!

### Recommended deployment command:
```bash
git push origin [branch-name]
# or
./deploy.sh production
# or
[your deployment command]
```

---

*🤖 Checklist generated by Claude Code*
```

**Zapisz jako:** `deployment-checklist-PASSED.md`

---

### Jeśli którykolwiek check FAILED:

```markdown
# ❌ Deployment Checklist - FAILED

**Date:** [YYYY-MM-DD HH:MM]
**Branch:** [branch-name]
**Commit:** [commit hash] - [commit message]

---

## 🚨 CRITICAL ISSUES - MUST FIX BEFORE DEPLOY

### ❌ [Issue Category - np. Tests]

**Problem:** [Opis problemu]

**Details:**
[Szczegóły - np. które testy failed]

**Action Required:**
[Co trzeba zrobić]

---

[Powtórz dla każdego critical issue]

---

## ⚠️ WARNINGS (Recommended to fix, but not blocking)

### ⚠️ [Warning Category]

**Issue:** [Opis]
**Recommendation:** [Co zalecasz]

---

## ✅ Checks that Passed

[Lista checks które przeszły pomyślnie]

---

## 🛠️ Next Steps

1. **Fix critical issues listed above**
2. **Re-run:** `/pre-deploy` to verify fixes
3. **Only deploy when checklist shows PASSED**

---

*🤖 Checklist generated by Claude Code*
*❌ Deployment NOT recommended until issues are resolved*
```

**Zapisz jako:** `deployment-checklist-FAILED.md`

---

## 💾 KROK 9: ZAPISZ RAPORT

**Lokalizacja:** `./_deployment-checklists/YYYY-MM-DD-HH-MM-[PASSED|FAILED].md`

**Przykład:**
- `./_deployment-checklists/2025-10-21-14-30-PASSED.md`
- `./_deployment-checklists/2025-10-21-14-30-FAILED.md`

Stwórz folder jeśli nie istnieje:
```bash
mkdir -p _deployment-checklists
```

---

## 📢 KROK 10: PODSUMOWANIE DLA UŻYTKOWNIKA

### Jeśli PASSED:

```
✅ DEPLOYMENT CHECKLIST PASSED!

🧪 Tests: ✓ All [X] tests passed
🔍 Code Quality: ✓ No debug code found
🔐 Security: ✓ No critical vulnerabilities
🗄️ Migrations: ✓ Up to date
🏗️ Build: ✓ Success ([Xs])

📁 Report saved: _deployment-checklists/[timestamp]-PASSED.md

🚀 Ready to deploy! Use:
   git push origin [branch]
```

### Jeśli FAILED:

```
❌ DEPLOYMENT CHECKLIST FAILED

🚨 CRITICAL ISSUES FOUND:
   ❌ [Issue #1]
   ❌ [Issue #2]

⚠️  WARNINGS:
   ⚠️ [Warning #1]

📁 Full report: _deployment-checklists/[timestamp]-FAILED.md

🛠️ FIX THESE ISSUES BEFORE DEPLOYING!

Re-run /pre-deploy after fixes.
```

---

## 💡 WSKAZÓWKI DLA CLAUDE

### Fail Fast Philosophy:

- **Tests fail?** → STOP immediately, nie sprawdzaj dalej
- **Critical security issue?** → FAIL całego checklist
- **Build fails?** → FAIL, to fundamentalny problem

### Severity Levels:

- **❌ FAIL (Critical):** Deployment nie może się odbyć
  - Failed tests
  - Build errors
  - Critical security vulnerabilities
  - Hardcoded secrets
  - Uncommitted changes

- **⚠️ WARNING (Recommended):** Deployment może się odbyć, ale zalecamy fix
  - Debug code (console.log)
  - TODO/FIXME comments
  - High severity vulnerabilities (few)
  - Bundle size increase
  - Deprecated dependencies

- **ℹ️ INFO (Informational):** Dobre do wiedzenia
  - Number of tests
  - Build time
  - Environment variables list
  - Migration status (all applied)

### Język komunikacji:

- **Dla developera:** Konkretne błędy, stack traces, file:line
- **Dla team lead:** High-level summary, liczba issues
- **W raporcie:** Markdown formatted, czytelny, z emoji dla szybkiego skanowania

### Edge cases:

- **Brak package.json?** → Sprawdź czy to Python/Go/Java project
- **Brak testów?** → Ostrzeżenie, ale nie blokuj
- **Custom build commands?** → Szukaj w package.json scripts
- **Monorepo?** → Zapytaj użytkownika which package to check

---

## ⚙️ CUSTOMIZACJA

Użytkownicy mogą dostosować checklist tworząc `.claude/pre-deploy-config.json`:

```json
{
  "required_checks": ["tests", "security", "build"],
  "optional_checks": ["migrations", "bundle-size"],
  "thresholds": {
    "max_bundle_size_increase": "500kb",
    "max_critical_vulnerabilities": 0,
    "max_high_vulnerabilities": 5
  },
  "custom_commands": {
    "test": "npm run test:ci",
    "build": "npm run build:prod"
  }
}
```

Jeśli plik istnieje, użyj tych ustawień. Jeśli nie - użyj defaults.

---

**📌 PAMIĘTAJ:** Lepiej prevented deployment z błędami niż fixing production incident! Fail fast, fail early.
