# Testplan

Kjør gjennom denne listen før ferdigstillelse:

## Alarmer

- **Samme dag**: test flere alarmer på samme dag, både etter hverandre og på nøyaktig samme klokkeslett.
- **Passert tid**: legg inn et klokkeslett som allerede har passert, og bekreft at appen tilbyr samme klokkeslett i morgen.
- **Fremtidig dato**: sett en engangsalarm på en fremtidig dato og verifiser at den ikke utløses før riktig dato, og at den deaktiveres automatisk etter utløsning.
- **Regelmessig**: verifiser at alarmen forblir aktiv i listen etter utløsning og ikke ringer på nytt i samme minutt (`lastTriggered`).
- **Månedlig**: sett en månedlig alarm og sjekk at neste utløsning rullerer til riktig måned.

## Persistens

- Sideoppdatering (F5) og full lukking/gjenåpning av fanen: alle alarmer, språk, tema, tone og volum skal bevares.
- Eksporter alarmer, slett alt, importer igjen: alarmer skal komme tilbake (både erstatt- og legg-til-modus).

## Bakgrunnsdrift

- Bytt til en annen fane eller minimer vinduet: lyd og skrivebordsvarsel skal slå inn presist på tide.
- Kom tilbake til fanen: klokken skal vise riktig tid umiddelbart.

## Lyd og språk

- Test alle fire toner (inkl. egen lydfil) og volumglidebryteren.
- Bytt mellom alle fem språk og sjekk at alle tekster følger med (også ukedager, måneder og popup).
