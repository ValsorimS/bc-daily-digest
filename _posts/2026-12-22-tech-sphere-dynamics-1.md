---
layout: post
title: "Tech Sphere Dynamics: Copilots & Agents for BC #7: Where’s My Next Session?"
published: true
original_date: 2026-12-21
---

Verdikt: ANO – Článek představuje integraci Business Central s AI agenty přes standard Model Context Protocol (MCP), což je aktuální průmyslový směr nahrazující ad-hoc tool-calling implementace.

<!--více-->

- Využití protokolu MCP (Model Context Protocol) jako standardizované mezivrstvy, která automaticky mapuje Business Central API endpointy na nástroje (tools) a zdroje (resources) přímo konzumovatelné LLM agenty.
- Architektura staví na standardních AL API objektech (`PageType = API`, `QueryType = API`) a OData v4 metadatech, z nichž MCP server dynamicky generuje JSON schémata pro validaci vstupních parametrů modelu.
- Řešení eliminuje nutnost vývoje proprietárního orchestračního kódu; AI agent přes MCP nativně řeší OAuth 2.0 (Entra ID) autentizaci, sestavování `$filter`/`$expand` OData dotazů a provádění transakčních zápisů do BC v reálném čase.

[Číst celý článek](https://techspheredynamics.com/2026/12/21/copilots-agents-bc-7-wheres-my-next-session/)