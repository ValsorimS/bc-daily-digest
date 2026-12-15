---
layout: post
title: "Stefano Demiliani: MCP Events and the Business Central MCP server."
published: true
original_date: 2026-12-15
---

Verdikt: ANO – Článek je zásadní pro architekty a vývojáře, kteří plánují integrovat autonomní AI agenty přímo s Business Central pomocí moderního standardu.

<!--více-->

- Model Context Protocol (MCP) standardizuje bezpečné obousměrné rozhraní mezi AI agenty (např. Claude, Copilot) a Business Central bez nutnosti proprietárních integračních můstků.
- Dedikovaný Business Central MCP Server překládá AL business logiku, API v2 endpoints a query objekty na standardizované nástroje (Tools) a datové kontexty (Resources) sémanticky srozumitelné pro LLM.
- Koncept MCP Events přináší asynchronní, událostmi řízenou architekturu (event-driven), kdy BC notifikuje AI agenta o systémových změnách v reálném čase, což eliminuje nutnost neefektivního dotazování (polling).

[Číst celý článek](https://demiliani.com/2026/12/15/mcp-events-and-the-business-central-mcp-server/)