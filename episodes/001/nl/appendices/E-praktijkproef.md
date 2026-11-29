# Bijlage E — Praktijkproef WordPress Studio en Playwright
The Harry & Bob Experiment | Aflevering 001 | 29 november 2026

## Vraag en methode
Kan een lokale testwebsite een afgebakende chatbotinterfacecontrole uitvoeren zonder de openbare website te wijzigen? Een lege WordPress Studio-site met WordPress 7.1.5 en gecontroleerde MEGA (geteste kandidaatversie)-broncode werd gebruikt. Playwright 1.65.1 met Chromium build 1255 voerde één scenario uit. AI en nieuws stonden uit; geen chatbotvraag verzonden.

| Breedte (CSS-px) | Uitkomst |
|---:|---|
| 320 | Geslaagd |
| 360 | Geslaagd |
| 390 | Geslaagd |
| 768 | Geslaagd |
| 1440 | Geslaagd |

Gecontroleerd: horizontale pagina-overflow, zichtbaarheid widget, openen/sluiten, zichtbaar invoerveld, paneel binnen viewport en JavaScript-paginafouten. Geen fouten gevonden. Vijf screenshots zijn lokaal opgeslagen, niet opgenomen in deze openbare conceptbijlage.

## Menselijke bijdrage en kosten
Drie hoofdhandelingen: downloaden, installeren/openen en lege site aanmaken/starten. Een voorbereide map werd niet geaccepteerd; de standaardmap werkte. Exact aantal klikken en totale installatieduur niet gemeten. De screenshots zijn circa 2,2 seconden na elkaar gemaakt; dit is niet de totale testduur. €0 nieuwe softwarekosten, geen nieuwe CI-run, betaalde API-aanroep of livewijziging tijdens deze proef.

## Grenzen en vervolg
Geen bewijs voor providerantwoorden, volledige websitevormgeving, hostinggedrag of databasegelijktijdigheid. Een vervolgproef voor gelijktijdige InnoDB-budgetreserveringen is niet uitgevoerd: de lokale site gebruikt SQLite. De bestaande geïsoleerde MariaDB-testomgeving is een mogelijke toekomstige route, geen uitgevoerde oplossing.

Een afzonderlijke bestaande regressietest bevestigde wel dat een gesimuleerde mislukte budgetreservering geen extra HTTP-aanroep veroorzaakt. Dat bewijs is hergebruikt; geen nieuwe test gedraaid.

## Advies
Behoud Studio en Playwright voor passende lokale regressietests. Gebruik de juiste databaseomgeving voor databasespecifieke proeven. Herhaal tests niet zonder aanleiding.
