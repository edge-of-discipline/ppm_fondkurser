# PPM historiska fondkurser

SQLite-databas med historiska fondkurser från Pensionsmyndighetens 
premiepensionssystem, 1999–2026.

## Innehåll

- **4 198 625 rader** fördelade på **1 929 fonder** (inkl. historiska)
- Tidsspann: 1999-01-01 till 2026-03-31
- Per rad: fondnummer, fondnamn, fondbolag, valuta, köp-/säljkurs 
  (både i fondvaluta och SEK), växelkurser
- Indexerad på datum och fondnummer
- ca 1 147 MB okomprimerad / 165 MB zippad

## Ladda ner

Senaste versionen finns under [Releases](../../releases).

## Källa och licens

Ursprungsdata: [Pensionsmyndigheten](https://www.pensionsmyndigheten.se/statistik-och-rapporter/statistik/statistik-for-premiepension), 
öppna data enligt öppna datalagen (2022:818).

Denna sammanställning delas under CC BY 4.0 — ange gärna källa vid användning.

## Schema och dokumentation

Se `README.txt` i zip-filen för schema, datakvalitetsnoteringar och 
exempelqueries.

---

Sammanställd av [Edge of Discipline](https://edge.ruffneck.net)
