---
layout: post
title: "Stefano Demiliani: Copilot in Dynamics 365 Business Central: no more an halfway experience."
published: true
original_date: 2026-12-25
---

Verdikt: ANO – Článek se vyplatí číst, protože reflektuje zásadní architektonický posun Copilota v BC z izolovaného chatu na úroveň plnohodnotných agentních pracovních postupů integrovaných do celého Microsoft ekosystému.

<!--více-->

- Přechod od rigidních vestavěných promptů k Agentic AI: Business Central se stává otevřenou platformou a sadou nástrojů (Tools/Plugins) přímo volatelných autonomními agenty z Copilot Studia a Microsoft 365 Copilot.
- Implementace v AL přes `System.AI` stack: nativní registrace capabilities přes modul `Copilot Capability`, podpora pro streaming odpovědí, token management a přímá integrace na Azure OpenAI Service bez externího middleware.
- Deterministické volání AL logiky pomocí Function/Tool Callingu: agenti dynamicky interpretují záměr uživatele, sestavují strukturované JSON payloady a přímo spouštějí standardní nebo custom AL procedury a API stránky.

[Číst celý článek](https://demiliani.com/2026/12/25/copilot-in-dynamics-365-business-central-no-more-an-halfway-experience/)