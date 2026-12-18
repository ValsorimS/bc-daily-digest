---
layout: post
title: "Stefano Demiliani: Dynamics 365 Business Central: sharing packaged resources between apps in AL."
published: true
original_date: 2026-12-18
---

Verdikt: ANO – Článek popisuje praktický architektonický vzor pro distribuci a cross-app sdílení statických souborů (resources) mezi AL rozšířeními.

<!--více-->

- Práce s embedded resources: AL umožňuje do `.app` balíčku zahrnout libovolné statické soubory (JSON schémata, šablony, konfigurační data) definované v manifestu a struktuře projektu bez nutnosti jejich ukládání do DB.
- Cross-app streaming: Standardní metoda `NavApp.GetResourceAsStream` čte pouze resources z kontextu aktuální aplikace; pro sdílení mezi závislými aplikacemi je nutné vytvořit v bázové aplikaci veřejné API (např. wrapper codeunit/interface), které vrací `InStream`.
- Optimalizace runtime architektury: Tento přístup eliminuje overhead tabulek typu Blob/MediaSet pro neměnná metadata, zajišťuje striktní verzování konfiguračních assetů přímo v Git repozitáři a zjednodušuje modularizaci řešení.

[Číst celý článek](https://demiliani.com/2026/12/18/dynamics-365-business-central-sharing-packaged-resources-between-apps-in-al/)