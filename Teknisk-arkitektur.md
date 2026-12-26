# Teknisk arkitektur

## Filstruktur

Hele applikasjonen er én selvforsynt HTML-fil (`urtica-openalarmclock.html`) med innebygd CSS og JavaScript. Ingen eksterne avhengigheter, ingen server, ingen byggetrinn. Kan eventuelt splittes i `index.html`, `style.css` og `app.js` senere.

## Datamodell

Hver alarm lagres som et JSON-objekt:

| Felt | Type | Beskrivelse |
|---|---|---|
| `id` | string | unik ID (tidsstempel + tilfeldig suffiks) |
| `label` | string | valgfri merkelapp |
| `time` | string | klokkeslett på formen `HH:MM` |
| `mode` | string | `today`, `date` eller `recurring` |
| `date` | string | `ÅÅÅÅ-MM-DD` for fremtidige engangsalarmer |
| `days` | array | ukedager 0–6 (søndag = 0) for `custom` |
| `freq` | string | `daily`, `weekdays`, `weekend`, `custom` eller `monthly` |
| `monthDay` | number | dag i måneden (1–31) for `monthly` |
| `enabled` | boolean | av/på uten å slette alarmen |
| `lastTriggered` | number | tidsstempel som hindrer dobbel utløsning |

## Lagring (localStorage)

| Nøkkel | Innhold |
|---|---|
| `urtica-openalarmclock.alarms` | alle alarmer (JSON) |
| `urtica-openalarmclock.lang` | valgt språk |
| `urtica-openalarmclock.theme` | lys/mørk modus |
| `urtica-openalarmclock.tone` | valgt alarmtone |
| `urtica-openalarmclock.customTone` | egen lydfil som dataURL |

## Lyd (Web Audio API)

Alarmlyden er fullstendig syntetisert (ingen eksterne lydfiler, fungerer offline):

- **Piping**: sinustone 880 Hz som stiger til 1175 Hz
- **Klokkespill**: fire triangeltoner (659, 784, 988, 1319 Hz)
- **Summelyd**: fire korte firkantpuls-bursts på 420 Hz
- **Egen lydfil**: valgfri opplasting, lagres som dataURL i localStorage

Autoplay-policyen håndteres med «Aktiver lyd / Test alarm»-knappen som åpner (resumer) AudioContext første gang brukeren klikker.

## Nøyaktighet og bakgrunnsfaner

- Klokken og alarmsjekken leser faktisk systemtid (`new Date()`) hvert sekund, ikke interne tellere. Manuell klokkeendring, sommer-/vintertid og tidsoner følges derfor korrekt.
- En alarm utløses når tidspunktet er passert innen gjeldende minutt og `lastTriggered` ikke er satt – dette sikrer presisjon selv om nettleseren bremset intervaller i bakgrunnen.
- Ved `visibilitychange` og `focus` synkroniseres klokke og alarmer umiddelbart.
- Slumring håndteres med et tidstempel for når alarmen skal vekkes igjen.

## Varsling

Browser Notifications API brukes for skrivebordsvarsler (etter brukerens samtykke). Popup-modalen viser alltid alarmens merkelapp, klokkeslett og type.

## Flerspråklighet

Alle tekster ligger i en `I18N`-ordbok med fem språk (no, da, sv, en, de). Språkvelgeren oppdaterer alle skjermelementer, inkludert navn på dager og måneder.
