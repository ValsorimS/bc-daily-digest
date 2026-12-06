---
layout: post
title: "Stefano Demiliani: Building always-on agents on Azure: from the Claude blueprint to a Microsoft architecture."
published: true
original_date: 2026-12-06
---

Verdikt: ANO – Článek nabízí zásadní architektonický blueprint pro stavbu autonomních, proaktivních agentů na Azure, což je bezprostřední evoluce custom Copilot rozšíření v BC.

<!--více-->

- Přechod od reaktivních LLM asistentů k plně autonomním (always-on) agentům, kteří nečekají na uživatelský prompt, ale kontinuálně monitorují stav systému a autonomně spouštějí procesy.
- Adaptace Claude blueprintu na Microsoft Azure stack s využitím Azure Container Apps/Jobs, Functions a Service Bus pro orchestraci, asynchronní event-driven běh a napojení na Azure AI Foundry.
- Implementační dopad na Business Central: integrace přes telemetry (Application Insights), Business Events a webhooky jako spouštěče, s následnou exekucí operací v BC přes API/tool-calling (Semantic Kernel / AutoGen).

[Číst celý článek](https://demiliani.com/2026/12/06/building-always-on-agents-on-azure-from-the-claude-blueprint-to-a-microsoft-architecture/)