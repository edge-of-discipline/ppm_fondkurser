# PPM historiska fondkurser

SQLite-databas med historiska fondkurser från Pensionsmyndighetens 
premiepensionssystem, 1999–2025.

## Innehåll

- **4 148 561 rader** fördelade på **1 923 fonder** (inkl. historiska)
- Tidsspann: 1999-01-01 till 2025-09-30
- Per rad: fondnummer, fondnamn, fondbolag, valuta, köp-/säljkurs 
  (både i fondvaluta och SEK), växelkurser
- Indexerad på datum och fondnummer
- ca 710 MB okomprimerad / 121 MB zippad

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
