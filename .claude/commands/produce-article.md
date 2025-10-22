---
model: haiku
description: Kompleksowy pipeline tworzenia artykułu - od researchu do publication-ready content
hints:
  arguments: '"temat artykułu"'
allowed-tools:
  - Task
  - SlashCommand
  - Write
  - Read
---

# INSTRUKCJE DLA CLAUDE CODE

Wyprodukuj kompletny, publication-ready artykuł na podany temat.

## 📥 PARAMETRY WEJŚCIOWE

**Temat artykułu:** $ARGUMENTS

**Przykład użycia:**
```
/produce-article "How to choose the right CRM for startups"
/produce-article "AI regulation in European Union"
/produce-article "Best practices for remote team management"
```

Jeśli użytkownik nie podał tematu, zapytaj o niego.

---

## 🎯 MULTI-STEP PIPELINE OVERVIEW

Ten command wykonuje **6-stopniowy pipeline**:
1. Research (command)
2. Outline generation (agent)
3. Draft writing (agent)
4. **PARALLEL:** SEO optimization (agent) + Readability check (agent)
5. Final assembly
6. Output & summary

---

## 🔬 STEP 1: RESEARCH PHASE

Wykonaj dogłębny research tematu używając **SlashCommand tool**:

```
Execute: /research-topic "$ARGUMENTS" deep
```

To wywołanie utworzy plik research:
- **Output path:** `research/[topic-slug]/[date]-research.md`
- **Contains:** Key findings, trends, statistics, expert quotes, sources

**Poczekaj** aż research się zakończy i **przeczytaj** wygenerowany plik researchu.

---

## 📋 STEP 2: OUTLINE GENERATION

Użyj **Task tool** aby wywołać wyspecjalizowanego agenta:

```
Use Task tool with subagent_type: "general-purpose"

Prompt for agent:
"You are a content strategist specializing in article structure and SEO-optimized outlines.

Based on the research findings from: research/[topic-slug]/[date]-research.md

Create a detailed article outline for topic: $ARGUMENTS

Requirements:
1. Article Structure
   - Compelling title (SEO-optimized, 50-60 chars)
   - Hook opening (first paragraph that grabs attention)
   - 5-7 main sections (H2 headers)
   - Each section with 2-4 subsections (H3 headers)
   - Logical flow (introduction → body → conclusion)

2. Content Strategy
   - Target audience: [Define based on topic]
   - Tone: [Professional/Conversational/Technical]
   - Article length: 1500-2000 words
   - Reading level: [Appropriate for audience]

3. SEO Elements
   - Primary keyword: [Extract from research]
   - Secondary keywords: [3-5 keywords]
   - Keyword placement strategy
   - Meta description (150-160 chars)
   - Suggested internal linking opportunities

4. Key Points to Cover
   - For each section, list:
     - Main argument/point
     - Statistics/data to include (from research)
     - Examples or case studies
     - Expert quotes to use (from research)

5. Call-to-Action
   - What should reader do after reading?
   - CTA placement recommendations

Output format: Structured markdown outline saved to:
research/[topic-slug]/outline.md"
```

**Poczekaj** aż agent zakończy i **przeczytaj** wygenerowany outline.

---

## ✍️ STEP 3: DRAFT WRITING

Użyj **Task tool** dla content writer agenta:

```
Use Task tool with subagent_type: "general-purpose"

Prompt for agent:
"You are an expert content writer specializing in engaging, well-researched articles.

Write a complete article based on:
- Research: research/[topic-slug]/[date]-research.md
- Outline: research/[topic-slug]/outline.md
- Topic: $ARGUMENTS

Requirements:
1. Length & Structure
   - Target: 1500-2000 words
   - Follow the outline structure exactly
   - Use provided headings (H1, H2, H3)

2. Writing Style
   - Conversational yet professional tone
   - Active voice preferred
   - Short paragraphs (3-4 sentences max)
   - Varied sentence length for rhythm

3. Content Quality
   - Include ALL statistics from research (with sources)
   - Use expert quotes naturally (attribute properly)
   - Provide concrete examples
   - Explain technical terms simply
   - Back claims with data

4. Engagement Elements
   - Compelling introduction (hook reader in first 2 sentences)
   - Smooth transitions between sections
   - Bullet points for lists (easier to scan)
   - Bold key terms and important phrases
   - Strong conclusion with clear takeaways

5. SEO Integration
   - Use primary keyword in:
     - Title
     - First paragraph
     - At least 2 H2 headers
     - Throughout body (naturally, 1-2% density)
   - Use secondary keywords naturally
   - Include keyword variations

6. Sources & Attribution
   - Cite statistics: [Stat] (Source, Year)
   - Quote attribution: "Quote" — Name, Title, Company
   - Include [numbered references] for claims

Output format: Complete article in markdown saved to:
drafts/[topic-slug]/draft-v1.md"
```

**Poczekaj** aż draft jest gotowy i **przeczytaj** go.

---

## 🔀 STEP 4: PARALLEL OPTIMIZATION

**WAŻNE:** Uruchom te dwa wyspecjalizowane agenty **RÓWNOLEGLE** (w jednej wiadomości, 2 wywołania Task tool):

### Agent A: SEO Specialist (agent.seo-specialist)

Użyj wyspecjalizowanego agenta SEO:

```
Use Task tool with subagent_type: "seo-specialist"

Prompt for agent:
"Review and optimize the article draft for SEO.

File to analyze: drafts/[topic-slug]/draft-v1.md

Provide comprehensive SEO optimization report covering:
- Meta elements (title, description)
- Header hierarchy and keyword placement
- Keyword density and distribution
- Internal/external linking opportunities
- Image alt text recommendations
- URL slug suggestion
- Schema markup recommendations

Save report to: drafts/[topic-slug]/seo-optimization.md"
```

**Note:** Agent `seo-specialist` już ma wbudowaną całą wiedzę SEO i metodologię analizy (patrz: agent.seo-specialist.md).

### Agent B: Editor (agent.editor)

Użyj wyspecjalizowanego agenta edytorskiego:

```
Use Task tool with subagent_type: "editor"

Prompt for agent:
"Review and edit the article draft for readability, grammar, and clarity.

File to analyze: drafts/[topic-slug]/draft-v1.md

Provide comprehensive editorial review covering:
- Readability metrics (Flesch score, grade level)
- Sentence and paragraph analysis
- Grammar and style issues
- Clarity and flow improvements
- Voice and tone consistency

Save report to: drafts/[topic-slug]/editorial-review.md"
```

**Note:** Agent `editor` już ma wbudowaną całą wiedzę editorial i metodologię review (patrz: agent.editor.md).

---

**WAŻNE:** Wyślij OBA Task tool calls w **jednej wiadomości** dla równoległego wykonania!

**Poczekaj** aż OBA agenty zakończą pracę.

---

## 🎨 STEP 5: FINAL ASSEMBLY

**Przeczytaj** wszystkie 4 pliki:
1. `drafts/[topic-slug]/draft-v1.md` (original draft)
2. `drafts/[topic-slug]/seo-optimization.md` (SEO recommendations)
3. `drafts/[topic-slug]/editorial-review.md` (editing suggestions)

**Teraz SAMODZIELNIE** (bez agentów):

### A) Create Final Optimized Article

Połącz draft z rekomendacjami z SEO i edytora:

```markdown
# [OPTIMIZED TITLE - from SEO recommendations]

[META: Excerpt/lead paragraph - compelling, includes keyword]

---

## Introduction

[Edited version incorporating editorial suggestions - hook + context + preview]

---

## [Section 1 - H2]

[Content with SEO keywords naturally integrated + editorial improvements]

### [Subsection 1.1 - H3]

[Content...]

[Continue for all sections...]

---

## Conclusion

[Key takeaways + CTA]

---

## Key Takeaways

- [Takeaway 1]
- [Takeaway 2]
- [Takeaway 3]

---

## References

1. [Source 1] - [URL]
2. [Source 2] - [URL]
[...]

---

*Article researched and produced by Claude Code*
*Research date: [DATE]*
*Sources: [X] | Word count: [Y]*
```

**Zapisz jako:** `ready-to-publish/[topic-slug]/article.md`

### B) Create SEO Metadata File

```json
{
  "title": "[SEO-optimized title]",
  "metaDescription": "[150-160 char meta description]",
  "slug": "[url-friendly-slug]",
  "primaryKeyword": "[keyword]",
  "secondaryKeywords": ["keyword1", "keyword2", "keyword3"],
  "targetAudience": "[audience description]",
  "readingTime": "[X] minutes",
  "wordCount": [number],
  "fleschScore": [score],
  "gradeLevel": "[level]",
  "publishDate": "[YYYY-MM-DD]",
  "author": "Claude Code",
  "imageAltTexts": [
    "[Alt text for suggested image 1]",
    "[Alt text for suggested image 2]",
    "[Alt text for suggested image 3]"
  ],
  "internalLinks": [
    "[Suggested internal link 1]",
    "[Suggested internal link 2]"
  ],
  "schemaMarkup": {
    "@context": "https://schema.org",
    "@type": "Article",
    "headline": "[title]",
    "description": "[meta description]",
    "datePublished": "[date]",
    "wordCount": [count]
  }
}
```

**Zapisz jako:** `ready-to-publish/[topic-slug]/seo-metadata.json`

### C) Create Production Notes

```markdown
# 📝 Production Notes: [TOPIC]

**Production Date:** [YYYY-MM-DD]
**Status:** ✅ Ready to Publish

---

## 📊 Article Metrics

- **Word Count:** [X] words
- **Reading Time:** ~[Y] minutes
- **Readability Score:** [Flesch score] ([Easy/Medium/Hard])
- **Grade Level:** [Level]
- **SEO Score:** [A/B/C grade]

---

## ✅ Quality Checks Completed

- ✓ Research: [X sources analyzed]
- ✓ Outline: Strategically structured
- ✓ Draft: Written and reviewed
- ✓ SEO: Optimized for "[primary keyword]"
- ✓ Editing: Grammar and readability checked
- ✓ References: All sources cited

---

## 🎯 SEO Summary

**Primary Keyword:** [keyword]
**Keyword Density:** [X]%
**Meta Title:** [title] ([X] chars)
**Meta Description:** [description] ([X] chars)

**Recommended Images:** [X]
**Internal Links:** [Y] opportunities identified
**External Links:** [Z] authoritative sources cited

---

## 📋 Pre-Publication Checklist

Before publishing, ensure:

- [ ] Add featured image (suggested alt text in seo-metadata.json)
- [ ] Add 2-3 supporting images throughout article
- [ ] Set up internal links as suggested
- [ ] Configure meta title and description in CMS
- [ ] Set URL slug: `[slug]`
- [ ] Add schema markup (JSON in seo-metadata.json)
- [ ] Schedule or publish
- [ ] Share on social media

---

## 🎨 Image Suggestions

Images needed for:
1. **Featured image:** [Description of ideal hero image]
2. **Section 1:** [Image suggestion + alt text]
3. **Section 2:** [Image suggestion + alt text]
[...]

---

## 💡 Editor's Notes

[Any important notes from the editorial review that need human attention]

---

## 📈 Performance Tracking

After publication, track:
- Organic traffic (Google Analytics)
- Keyword rankings (for primary + secondary keywords)
- Engagement metrics (time on page, bounce rate)
- Social shares
- Backlinks acquired

**Recommended refresh:** Review and update in 6-12 months

---

*Notes generated by Claude Code*
```

**Zapisz jako:** `ready-to-publish/[topic-slug]/production-notes.md`

---

## 💾 STEP 6: OUTPUT & SUMMARY

Wyświetl użytkownikowi podsumowanie:

```
✅ ARTICLE PRODUCTION COMPLETE!

📝 Topic: "[TOPIC]"

🎯 PIPELINE EXECUTED:
   ✓ Step 1: Research ([X] sources analyzed)
   ✓ Step 2: Outline (strategically structured)
   ✓ Step 3: Draft ([Y] words written)
   ✓ Step 4: SEO Optimization + Editorial Review (parallel)
   ✓ Step 5: Final assembly & metadata
   ✓ Step 6: Production notes

📊 ARTICLE METRICS:
   📄 Word count: [X] words
   ⏱️  Reading time: ~[Y] minutes
   📈 Readability: [Flesch score] ([Easy/Medium])
   🎯 SEO grade: [A/B/C]

📁 FILES CREATED:
   ✓ ready-to-publish/[topic-slug]/article.md
   ✓ ready-to-publish/[topic-slug]/seo-metadata.json
   ✓ ready-to-publish/[topic-slug]/production-notes.md

   (Supporting files:)
   • research/[topic-slug]/[date]-research.md
   • research/[topic-slug]/outline.md
   • drafts/[topic-slug]/draft-v1.md
   • drafts/[topic-slug]/seo-optimization.md
   • drafts/[topic-slug]/editorial-review.md

🎯 PRIMARY KEYWORD: "[keyword]"
💡 SECONDARY KEYWORDS: [keyword1], [keyword2], [keyword3]

📋 NEXT STEPS:
   1. Review article in: ready-to-publish/[topic-slug]/article.md
   2. Add images (suggestions in production-notes.md)
   3. Complete pre-publication checklist
   4. Upload to CMS with metadata from seo-metadata.json
   5. Publish and promote!

⏱️ TIME SAVED: ~8 hours of manual work → 7 minutes automated!
```

---

## 💡 WSKAZÓWKI DLA CLAUDE

### Pipeline orchestration:

- **Sequential steps 1-3:** Każdy step zależy od poprzedniego
- **Parallel step 4:** SEO i Editing JEDNOCZEŚNIE - nie czekaj!
- **Wait for completion:** Zawsze czekaj aż agenty zakończą przed next step
- **Read outputs:** Zawsze czytaj outputy agentów przed syntezą

### Quality control:

- **Research quality:** Jeśli research słaby (< 5 sources) → warn user
- **Draft length:** Jeśli draft < 1200 words → może być za krótki
- **SEO score:** Jeśli keyword density < 0.5% lub > 3% → flag
- **Readability:** Jeśli Flesch < 50 → może być za trudny

### Content strategy:

- **Target audience:** Adapt tone based on topic complexity
  - Technical topic → More formal, explain jargon
  - Consumer topic → Conversational, relatable examples
- **Keyword integration:** Natural, not forced - nigdy nie sacrifice readability dla SEO
- **Sources:** Prefer recent (last 12 months) and authoritative

### File organization:

```
project/
  research/
    [topic-slug]/
      [date]-research.md
      outline.md
  drafts/
    [topic-slug]/
      draft-v1.md
      seo-optimization.md
      editorial-review.md
  ready-to-publish/
    [topic-slug]/
      article.md           ← MAIN OUTPUT
      seo-metadata.json    ← For CMS
      production-notes.md  ← For team
```

### Error handling:

- **Research fails:** Retry with broader keywords or notify user
- **Agent timeout:** If agent takes > 5min, may need intervention
- **Missing data:** If outline lacks details, may need manual input

### Customization:

Users can create `.claude/article-production-config.json`:
```json
{
  "defaultTone": "conversational",
  "targetWordCount": 2000,
  "targetReadability": "8th-grade",
  "seoFocus": "high",
  "researchDepth": "deep"
}
```

---

**📌 PAMIĘTAJ:** Quality > Speed. Lepiej 10 minut i świetny artykuł niż 2 minuty i byle jaki content!
