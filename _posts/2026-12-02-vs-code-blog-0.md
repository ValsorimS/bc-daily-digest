---
layout: post
title: "VS Code Blog: Technical report on the unified GitHub Copilot inline suggestions model"
published: true
original_date: 2026-12-01
---

Verdikt: NE – Zpráva rozebírá obecný trénink a evaluaci nového LLM modelu pro GitHub Copilot ve VS Code bez jakýchkoliv specifik pro AL jazyk či Business Central AI agenty.

<!--více-->

- Unifikovaný inline model: Přechod z oddělených modelů na jednotný systém integrující prediktivní doplňování kódu a přímé in-place refaktoringy.
- Trénování a evaluace: Důraz na přesnost multi-line úprav na základě AST a širšího kontextu repozitáře, nikoliv pouze lokálního souboru.
- Architektura editoru: Nový design integrace do VS Code minimalizující latenci streamování diffů a optimalizující UX při schvalování změn přímo v editoru.

[Číst celý článek](https://code.visualstudio.com/blogs/2026/12/01/technical-report-building-unified-inline-code-editing-model)