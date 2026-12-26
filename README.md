# Urtica-OpenAlarmClock

# Urtica OpenAlarmClock

Lettvekks, åpen alarmklokke som kjører direkte i nettleseren din. Ingen installasjon, ingen konto, ingen server – bare én HTML-fil.

**Versjon 1.0**

## Funksjoner

- ⏰ **Sanntidsklokke** som alltid følger datamaskinens klokke
- 🔔 **Tre alarmtyper**: samme dag, fremtidig dato og regelmessig (daglig, ukedager, helg, valgfrie dager, månedlig)
- 🏷️ **Merkelapper** og oversiktlig alarmliste, sortert etter neste utløsning
- 🔊 **Fire alarmtoner** (piping, klokkespill, summelyd eller egen lydfil), spilt med Web Audio API – fungerer uten internett
- 🖥️ **Skrivebordsvarsler** via nettleserens varslingssystem
- 😴 **Slumrefunksjon**: 5 minutter, eller 10 minutter med høyreklikk
- 📂 **Eksport og import** av alarmer som JSON-fil
- 💾 **Lagres lokalt** i nettleseren din – alt bevares etter omstart
- 🌍 **Fem språk**: norsk, dansk, svensk, engelsk og tysk
- 🌙 **Lys og mørk modus**, responsivt design for mobil og PC

## Kom i gang

1. Last ned `urtica-openalarmclock-v1.0.html`
2. Dobbeltklikk filen – den åpnes i nettleseren din
3. Klikk **«Aktiver lyd / Test alarm»** øverst for å låse opp lyden
4. Lag din første alarm!

> **Tips:** Hold fanen åpen mens alarmen skal ringe. Alarmer fungerer også om du bytter til en annen fane, takket være skrivebordsvarsler.

## Dokumentasjon

- [Brukerveiledning](Brukerveiledning.md) – alt om alarmer, lyd, innstillinger og språk
- [Teknisk arkitektur](Teknisk-arkitektur.md) – datamodell, lagring, lydsyntese og nøyaktighet
- [Testplan](Testplan.md) – sjekkliste før ferdigstillelse

## Om prosjektet

Hele programmet er én selvforsynt HTML-fil med innebygd CSS og JavaScript. Ingen eksterne avhengigheter, ingen byggetrinn, ingen data som forlater maskinen din. Lagres som åpen kildekode.

- **Laget av:** [Urtica Design](https://github.com/UrticaDesign)
- **Lisens:** [GPL-3.0](LICENSE)

---

*Urtica OpenAlarmClock – enkelt, åpent og pålitelig.*
