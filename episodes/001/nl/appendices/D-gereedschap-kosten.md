# Bijlage D — Gereedschap en kosten
The Harry & Bob Experiment | Aflevering 001 | 29 november 2026

| Hulpmiddel | Functie | Besluit |
|---|---|---|
| ChatGPT | Strategie en review | Behouden |
| ChatGPT Work | Uitvoering | Behouden |
| GitHub | Code en gedeeld geheugen | Behouden |
| GitHub Actions | Automatische integratie- en regressietests | Behouden, overlap beperken |
| WordPress Studio | Lokale WordPress-site | Behouden na praktijkproef |
| Playwright | Herhaalbare browsercontroles | Behouden na praktijkproef |
| Bitwarden | Wachtwoordbeheer | Bestaande kluis behouden |
| STRATO | Hosting | Behouden |
| WordPress Playground | Alternatieve geïsoleerde omgeving | Onderzocht als kandidaat, niet praktisch getest |

## Drie afzonderlijke budgetten
- ChatGPT/Work-gebruik: geen betrouwbare taakgebonden verbruikscijfers beschikbaar.
- AI binnen de website: afzonderlijk API-budget; werkelijk maandverbruik niet vastgesteld in dit onderzoek.
- GitHub Actions: momentopname 29 november, $6,64 van $12 inbegrepen compute gebruikt (55,3%); $5,36 rekenkundig resterend; $0 billable. Dit is geen vast aantal minuten en geen garantie voor toekomstige kostenloosheid. Exacte toerekening per workflow ontbreekt.

## Optimalisatie
Twee bestaande workflows kregen een regeling om verouderde overlappende pushruns te vervangen. Handmatige runs van de geïsoleerde workflow blijven gescheiden. Geen tests verwijderd. De twee automatische runs na de wijziging slaagden, met 58 en 53 seconden tussen start en laatste update. Dat bewijst werking van de aangepaste workflows, niet de omvang van toekomstige besparing.

De lokale Studio/Playwright-proef vergde €0 nieuwe softwarekosten en geen betaalde API-aanroepen. Bestaande abonnementen, hosting en menselijke tijd zijn daarmee niet gratis geworden.
