<div align="center">

# Ksawery Bloch

### KI-gestützter Entwickler · Prompt Engineer · Red-Team-Enthusiast

Full-Stack-, Mobile- und Backend-Systeme von Anfang bis Ende entworfen — Architektur, Datenbanken, CI/CD — mit LLMs, die zum Schreiben des Codes gesteuert werden.

[![CV English](https://img.shields.io/badge/CV-English-1f6feb?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](cv/Ksawery_Bloch_CV_EN.pdf)
[![CV Polski](https://img.shields.io/badge/CV-Polski-d93f0b?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](cv/Ksawery_Bloch_CV_PL.pdf)
[![CV Deutsch](https://img.shields.io/badge/CV-Deutsch-2ea44f?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](cv/Ksawery_Bloch_CV_DE.pdf)
[![Email](https://img.shields.io/badge/Email-blochksawery%40gmail.com-ea4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:blochksawery@gmail.com)

🇩🇪 Deutsch · 🇬🇧 [English](README.md) · 🇵🇱 [Polski](README.pl.md)

</div>

---

## Über mich

Ich baue komplette Softwaresysteme als Solo-Entwickler. Ich entwerfe die logische Architektur, modelliere die Daten, richte CI/CD und Docker ein und steuere LLMs zur Generierung der Implementierung — wobei jede Architekturentscheidung, jeder Test und jedes Review in meiner eigenen Hand bleibt. So liefere ich Mobile-, Full-Stack- und Systemanwendungen schnell und planbar.

Schüler im Beruf Programmiertechniker an der **TechniSchools Lublin**. Sprachen: Polnisch (Muttersprache), Deutsch (B2), Englisch (B1/B2).

**Arbeitsmodell:** 100 % remote, asynchron, eigenständig. Am besten arbeite ich an klar umrissenen, in sich geschlossenen Systemen, mit schriftlicher Kommunikation (Spezifikationen, Issues, Pull Requests) statt ständiger Meetings — die gelieferte Arbeit soll für sich sprechen. Standort Lublin, Polen; offen für Arbeitgeber und Kunden weltweit.

> 📄 **Suchen Sie ein CV?** [Deutsch (PDF)](cv/Ksawery_Bloch_CV_DE.pdf) · [English (PDF)](cv/Ksawery_Bloch_CV_EN.pdf) · [Polski (PDF)](cv/Ksawery_Bloch_CV_PL.pdf)

## Ausgewählte Projekte

| Projekt | Was es ist | Stack |
|---|---|---|
| ⭐ **[Multimodal Fare Planner](https://github.com/TechniKsawery/multimodal-journey-fare-planner)** · [**Live-Demo**](https://techniksawery.github.io/multimodal-journey-fare-planner/) | Reiseplaner für Polen und Deutschland, der eine Route **und eine erklärte Kostenschätzung** zurückgibt (Bahn, Nahverkehr, FlixBus, Flüge; Passagierprofile, Ermäßigungen, City Cards). Routing, Preisberechnung und UI sind getrennte Schichten; jeder Tarif trägt seine Quelle und einen Prüf-Status. **Über 1.000 Tests**, **7 GitHub-Actions-Workflows** (Tests, GTFS-Aktualität, Tarifquellen-Monitoring, Pages-Deploy). | Python · TypeScript · FastAPI · Streamlit · MOTIS · GTFS/OSM · Docker |
| 📱 **[GradePredictor](https://github.com/TechniKsawery/grade-predictor)** · [**Live-Demo**](https://techniksawery.github.io/grade-predictor/) | Plattformübergreifende Schüler-App, die Noten und Prüfungen aus dem Schulsystem Librus importiert, mit Gemini AI ungewöhnliche Noteneinträge deutet, gewichtete Durchschnitte und die bis zum Zielwert nötige Note berechnet und Prüfungen zum Google Calendar hinzufügt. PL/EN/DE. | Flutter · Dart · Riverpod · Supabase · Gemini API |
| 🗂️ **[Mini Jira SaaS](https://github.com/TechniKsawery/mini-jira-team-management)** · [**Live-Demo**](https://techniksawery.github.io/mini-jira-team-management/) | Kanban-Plattform für die Teamverwaltung: Echtzeit-Chat und Präsenz (Socket.IO), Teams und Rollen, Auswertungen, Anhänge, Audit-Trail. Strikt geschichtetes Backend (routes → controllers → services → repositories), JWT + RBAC, Zod-Validierung, PostgreSQL Row Level Security, Docker Compose und CI. | TypeScript · React · Node.js · Supabase · Docker · GitHub Actions |
| ✍️ **[Editorial Workflow Automation](https://github.com/TechniKsawery/editorial-workflow-automation)** · [**Live-Demo**](https://techniksawery.github.io/editorial-workflow-automation/) | CMS für Redaktionsteams über den gesamten Artikel-Lebenszyklus (Idea → Draft → Review → Scheduled → Published) mit Zustandsautomat, Rollensystem, Kalender, Worker für geplante Veröffentlichungen und WebSocket-Benachrichtigungen in Echtzeit. Monorepo mit npm workspaces. | TypeScript · React · Vite · Prisma · Socket.IO |
| ⚽ **[Scout Pro](https://github.com/TechniKsawery/scout-pro-football-platform)** · [**Live-Demo**](https://techniksawery.github.io/scout-pro-football-platform/) | Scouting-Plattform für Fußballvereine: Spieler-CRUD, Spielerbewertungen in der Skala 1–20, Berichte mit Transferempfehlung, Gemini-gestützte Analyse mit lokalem Ersatzgenerator, Watchlist, Benachrichtigungen, Video, PDF-Export, RBAC (Admin / Head Scout / Scout). | TypeScript · React · Node.js · Prisma · Gemini AI |
| 🧪 **[E-Commerce QA Suite](https://github.com/TechniKsawery/sklepczekolada-test-automation)** | End-to-End-Testautomatisierung für einen laufenden Onlineshop: 12 dokumentierte Szenarien — Suche, Filter, Warenkorb, Grenze für kostenlosen Versand, Anmeldung, Registrierung, Paketautomat-Lieferung, Gast- und B2B-Bestellung, Weiterleitung zur Zahlung. | Python · pytest · Playwright |

### Cybersicherheit (ausschließlich autorisierte Laborarbeit)

| Projekt | Was es ist |
|---|---|
| 🔴 **[Local Network Penetration Test Report](https://github.com/TechniKsawery/local-network-pentest-report)** | Autorisierte Bewertung in einem kontrollierten Labor: LLMNR/NBT-NS-Poisoning, DHCPv6/IPv6-MITM (mitm6), NTLM-Relay und ARP-Poisoning gegen Windows 10/11. Vollständiger Bericht mit Management-Zusammenfassung, Tabelle der Angriffsvektoren, Befunden und Härtungsempfehlungen — einschließlich der Abwehrmaßnahmen, die hielten. *Kali · Responder · impacket · bettercap · nmap* |
| 🔴 **[Windows Red Team Labs](https://github.com/TechniKsawery/windows-red-team-lab)** | Praktische Labore auf eigener Hardware: NTFS-File-Carving und Datenwiederherstellung, Offline-Extraktion von NTLM-Hashes und eine Analyse der Schutzmechanismen von Windows Hello, TPM 2.0 und BitLocker, jeweils mit den gezogenen Lehren. |

### Außerdem

- **[Website einer Zahnarztpraxis](https://gabinet-powierza-bloch.pages.dev/)** — Live-Website einer Zahnarztpraxis in Lublin: interaktives Zahnanatomie-Diagramm, aus den Sprechzeiten berechneter Status „geöffnet/geschlossen", Umschalter für dunkles Design und größere Schrift. Mit Astro gebaut und auf Cloudflare Pages gehostet.
- **[KSeF 2.0 QR-Code-Generator](https://github.com/TechniKsawery/ksef-qr-portfolio)** · [**Live-Demo**](https://techniksawery.github.io/ksef-qr-portfolio/) — Fallstudie eines kommerziellen B2B-PHP-Moduls, das offizielle Prüf-QR-Codes (KOD I) für polnische E-Rechnungen erzeugt: SHA-256- / Base64URL-Verarbeitung, SVG- und PNG-Ausgabe.
- **[Hotel-Datenbank](https://github.com/TechniKsawery/hotel-database-management-system)** · [**Live-Demo**](https://techniksawery.github.io/hotel-database-management-system/) — MS-SQL-Server-Schema mit Stored Procedures, Triggern und Views sowie ein PHP-Admin-Dashboard.
- **[PAI2 REST API](https://github.com/TechniKsawery/pai2-rest-api)** · [**Live-Demo**](https://techniksawery.github.io/pai2-rest-api/) — API in TypeScript + Express + MongoDB mit Swagger-Doku, Jest-Tests und einer Postman-Collection.
- **[Deep Space Social App](https://github.com/TechniKsawery/deep-space-social-app)** · [**Live-Demo**](https://techniksawery.github.io/deep-space-social-app/) — Social-App mit Flutter + Supabase (Auth, Echtzeit-Feed, Storage, i18n) im Glassmorphism-Stil.
- **[Android Book Manager](https://github.com/TechniKsawery/android-book-manager)** — Kotlin-Android-App mit data-/viewmodel-/UI-Schichtung.
- **[C++-Konsolenprojekt](https://github.com/TechniKsawery/cpp-console-project-2025)** · [**Live-Demo**](https://techniksawery.github.io/cpp-console-project-2025/) — modulare C/C++-Konsolenanwendung, gebaut mit CMake und Make.
- **[Useme Plugin](https://github.com/TechniKsawery/useme-plugin)** — Claude-Code-Plugin (frühe Version) zum Finden von Freelance-Aufträgen, deren Kalkulation und zum Entwerfen von Angeboten, stets mit meiner Freigabe vor dem Versand. Prompt Engineering, ein aus CV/GitHub gespeister Projektkatalog und Schutzmechanismen gegen geratene Daten.

## Tech-Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![MS SQL](https://img.shields.io/badge/MS_SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)

**Praktiken:** KI-gestützte Architektur · fortgeschrittenes Prompt Engineering · geschichtete Architektur (Repository-Pattern) · JWT + RBAC · PostgreSQL Row Level Security · TDD · CI/CD · Containerisierung · UML · autorisierte Penetrationstests.

## Kontakt

- 📧 [blochksawery@gmail.com](mailto:blochksawery@gmail.com)
- 🏫 [u30_ksablo_lbn@technischools.com](mailto:u30_ksablo_lbn@technischools.com)
- 💼 Offen für Remote-Stellen und Freelance-Projekte — besonders Backend, Full-Stack, Mobile (Flutter) und QA-Automatisierung.
