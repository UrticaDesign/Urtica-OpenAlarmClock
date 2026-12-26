# Urtica OpenAlarmClock

Lettvekts, åpen HTML-alarmklokke som kjører direkte i nettleseren uten server eller installasjon.

Dokumentasjon:

- [Brukerveiledning](Brukerveiledning.md) – kom i gang, språk, alarmer, lyd og innstillinger
- [Teknisk arkitektur](Teknisk-arkitektur.md) – filstruktur, datamodell, lyd og varsling
- [Testplan](Testplan.md) – hva som skal testes før ferdigstillelse

## Funksjoner

- ✨ Én selvforsynt HTML-fil (HTML + CSS + JavaScript)
- ⏰ Sanntidsklokke som følger datamaskinens klokke
- 🔔 Tre alarmtyper: samme dag, fremtidig dato og regelmessig (daglig, ukedager, helg, valgfrie dager, månedlig)
- 🔊 Alarmlyd med Web Audio API (fungerer offline), fire toner å velge mellom, inkl. egen lydfil
- 🖥️ Skrivebordsvarsler via Browser Notifications API
- 📂 Eksport og import av alarmer som JSON
- 💾 Lagring i localStorage – alt bevares etter sideoppdatering og omstart
- 🌍 Fem språk: norsk, dansk, svensk, engelsk og tysk
- 🌙 Lys og mørk modus, responsivt design

## Lenker

- Applikasjonen: `urtica-openalarmclock.html`
- GitHub-repo: https://github.com/UrticaDesign/Urtica-OpenAlarmClock
