# Gjennomgang av innloggingskoden — FR-41

**Gjennomgått av:** Arve Esteban Handeland
**Kode:** commits `5262c6e`, `2c30e3d`, `aae43f9` (innlogging, sider, migrasjon over HTTPS)
**Startet:** 2026-10-15

FR-41 krever at KI-generert kode for innlogging, lagring og sletting gjennomgås,
verifiseres og dokumenteres. Dette dokumentet er den dokumentasjonen.

## Metode, og hvorfor den ble endret underveis

Planen var en gjennomgang linje for linje, med 14 punkter jeg skulle sjekke ved
å lese koden, teste i appen og ødelegge koden med vilje. Etter to punkter
endret jeg metoden. Å vurdere om koden gjør det kommentaren sier, krever at man
kan lese den flytende, og det kan jeg ikke ennå. Øvelsene tok lang tid uten at
jeg lærte så mye av å gjenta dem. FR-41 ble endret tilsvarende 15.10.2026.

Gjennomgangen består nå av tre deler:

1. **To punkter gjort for hånd** (under), for å forstå metoden: jeg brøt en
   regel i koden, kjørte testene, og så at de oppdaget det.
2. **Resten av den samme metoden gjort av et skript**, `npm run sjekk:innlogging`
   (`data/sjekk-innlogging.mjs`). Det bryter tretten regler (sju fra 15.10, seks
   lagt til 19.–20.11 for vilkårene og telleren) én om gangen og sjekker
   at testene oppdager hver av dem. Rapporten ligger i `maaling/resultater/`.
   Skriptet kan kjøres om av hvem som helst, også sensor.
3. **Tre tester i appen** som jeg gjør selv, uten å røre koden: jeg prøver
   påstanden på <https://lesevenn.vercel.app> og ser hva som skjer.

**Hva metoden ikke kan avdekke:** den sjekker reglene noen har tenkt på å teste.
En feil ingen har forestilt seg, finnes det ingen test for, og da finner
mutasjonstesten den heller ikke.

## Del 1 — gjort for hånd

### 1. Registreringen er stengt uten kode
- Gjorde: Endret return false til return true på linje 62. 
- Fant: fire tester feilet. Linjen bestemmer hva som skjer når koden mangler, og feil kode stoppes uansett av sammenligningen under. 

× riktig kode godtas, feil eller manglende avvises 10ms
× uten kode i miljøet er registreringen stengt, ikke åpen 1ms
× en POST rett mot ruten uten kode avvises 120ms
× serverkallet går også gjennom sjekken 122ms

Altså: riktig kode ble fortsatt godtatt, og feil kode ble fortsatt stoppet. Det eneste som endret seg, var at manglende kode slapp gjennom, både når eleven lot feltet stå tomt og når koden mangler i Vercel. Da er registreringen åpen for alle. Testen «riktig kode godtas, feil eller manglende avvises» feilet fordi den sjekker alle tre tilfellene samtidig, og ett av dem brøt.
- Status: Satt tilbake

### 2. Koden sjekkes for hver registrering
- Hva jeg gjorde: Jeg har gjort to ting. Først sjekket jeg i appen hva som skjedde når jeg skrev inn feil kode, og da fikk jeg opp feilmelding som forventet.
Jeg endret også "/sign-up/email" til "/feil-sti", som sender alle registreringer videre, uten at man noen gang sjekker koden. 
- Hva jeg fant: Tre feil, som forventet.     
  × en POST rett mot ruten uten kode avvises 312ms
  × en POST rett mot ruten med feil kode avvises 206ms
  × serverkallet går også gjennom sjekken 282ms
- Status:Satt tilbake

## Del 2 — mutasjonstesten

Kjørt 15.10.2026: **7 av 7 brudd ble oppdaget av testene.** Full tabell i
`maaling/resultater/2026-10-15-innlogging-mutasjoner.md`.

| Nr | Regelen som ble brutt | Oppdaget av |
|---|---|---|
| 1 | Uten invitasjonskode i miljøet er registreringen stengt | 4 tester |
| 2 | Koden sjekkes ved hver registrering, også rett mot ruten | 3 tester |
| 3 | Navn og bilde lagres ikke | 1 test |
| 4 | IP-adresse og nettleserinfo lagres ikke | 1 test |
| 5 | Én elev finner ikke en annens tekst | 1 test |
| 6 | Når kontoen slettes, forsvinner tekstene med | 1 test |
| 7 | Eleven kan slette kontoen sin | 1 test |

Nr. 1 og 2 er de samme som jeg gjorde for hånd i del 1, og skriptet fikk samme
resultat som meg.

- Hva jeg tenker om resultatet: som forventet at det gikk gjennom, og bra at det ble testet.

### Utvidet 19.11.2026 — vilkår, aldersgrense og hashet teller

Registreringen krever nå at eleven bekrefter at hun er 15 år eller eldre og har
lest «Vilkår og personvern» (FR-53, `spec-vilkaar-og-aldersgrense.md`). Sjekken
står i samme krok som invitasjonskoden, og bekreftelsen lagres i samme
transaksjon som kontoen. Telleren for innloggingsforsøk lagrer dessuten
IP-adressen bare som hash (kodefunn 28). Fem nye regler er lagt til
mutasjonstesten, og de sju gamle er kjørt på nytt.

Kjørt 19.11.2026: **12 av 12 brudd ble oppdaget av testene.** Full tabell i
`maaling/resultater/2026-11-19-innlogging-mutasjoner.md`.

| Nr | Regelen som ble brutt | Oppdaget av |
|---|---|---|
| 8 | Alder og vilkår sjekkes ved hver registrering, også rett mot ruten | 6 tester |
| 9 | Bekreftelsen av vilkårene lagres når kontoen lages | 3 tester |
| 10 | Ingen konto uten bekreftelse: begge lagres i samme transaksjon | 13 tester |
| 11 | IP-adressen lagres ikke i klartekst i telleren for innloggingsforsøk | 1 test |
| 12 | Begrensningen av innloggingsforsøk virker med hashet nøkkel | 2 tester |
| 13 | Etter tidsvinduet slipper telleren gjennom igjen *(lagt til 20.11 etter gjennomgang; sjekket enkeltvis, ikke med i kjøringen 19.11)* | 1 test |

Nr. 1–7 ble oppdaget som før; nr. 2 fanges nå av ni tester, fordi stien også
styrer vilkårssjekken. Nr. 10 er bredt fanget fordi registreringen nekter å
lage en konto når bekreftelsen ikke kan lagres i samme transaksjon. At kontoen
faktisk forsvinner når lagringen feiler, sjekkes av en egen test der tabellen
er fjernet («ingen konto uten bekreftelse»).

Del 3-test **C** (feil passord på rad) bør gjøres på nytt etter utrullingen,
siden telleren er byttet ut.

- Hva jeg tenker om resultatet: Jeg syns det ble bra. Det kommuniserer tydelig til bruker at hen må forholde seg til noen vilkår, og "tvinger" den til å lese både om behandling og rettigheter. Det føles ut som en sikkerhet for meg, at brukeren også forplikter seg til noe. 

### Utvidet 23.11.2026 — innloggingssperre med nedtelling

Innloggingen slipper nå gjennom fem forsøk på rad, med under et minutt mellom
hvert, og sperrer det sjette til det har gått et minutt siden det siste som
slapp gjennom. Før gjaldt Better Auths standard, 3 per 10 sekunder, som var for
strengt for en elev som skriver feil
(`_bmad-output/implementation-artifacts/spec-runde-3-1-innloggingssperre.md`,
FR-35). Telleren er glidende: hvert forsøk som slipper gjennom flytter
tidspunktet, så den nullstilles 60 s etter det siste, ikke det første. Regelen
står i `rateLimit.customRules` i `data/auth.ts` og bruker den samme hashede
telleren; registreringen beholder standarden. Skjemaet viser antall sekunder
fra `X-Retry-After` og teller ned på knappen.

Testene som er endret og lagt til:

- **Endret i `data/auth.test.ts`**, fordi de antok 3 per 10 s: «gjentatte feil
  passord stoppes» (6 → 7 forsøk, de fem første uten 429), «etter tidsvinduet
  slipper telleren gjennom igjen» (5 → 6 forsøk, og forrige forsøk flyttes
  61 000 ms tilbake i stedet for 60 000) og «en annen IP-adresse sperres ikke
  av den første» (5 → 6 forsøk).
- **Nye i `data/auth.test.ts`:** én låser grensen (fem slipper gjennom, det
  sjette gir 429 med over 10 og høyst 60 sekunder), og én låser avgrensningen
  (registreringen gir 403, 403, 403 for manglende kode, så 429 med 1–10
  sekunder).
- **Ny fil `app/komponenter/sperretid.test.ts`:** sekundene fra
  `X-Retry-After` (mangler eller ugyldig gir 60, over 600 kappes), meldingen
  («1 sekund», «47 sekunder», og «et minutt» når serveren ikke har gitt et
  tall), knappeteksten, nedtellingen og at skjemaet ikke sender under sperren.

Én ny regel i mutasjonstesten, og alle 13 gamle er kjørt på nytt.

Kjørt 23.11.2026: **14 av 14 brudd ble oppdaget av testene.** Full tabell i
`maaling/resultater/2026-11-23-innlogging-mutasjoner.md`.

| Nr | Regelen som ble brutt | Oppdaget av |
|---|---|---|
| 14 | Innlogging tillater fem forsøk per minutt | 2 tester |

Regel 14 brytes ved å gi regelen en sti som ikke finnes, så standarden gjelder
igjen; da sperres det fjerde forsøket, og testene som krever fem fanger det.
Nr. 12 fanges nå av fem tester i stedet for to, fordi de nye sperretestene også
krever at telleren virker. Nr. 1–11 og 13 ble oppdaget som før.

Del 3-test **C** er beskrevet på nytt under, og bør gjøres etter utrullingen.

- Hva jeg tenker om resultatet: Jeg syns det ble en bedre sperre nå, hvor man ble stengt ute litt lenger ved feilforsøk. Det føles mer autentisk.

## Del 3 — tester i appen

Lag testkontoer med invitasjonskoden, og slett dem på kontosiden etterpå.
Tabellene i databasen ser du i Neon-konsollen → prosjektet → *Tables*.

| Nr | Påstanden | Hvordan jeg tester den |
|---|---|---|
| A | Den som ikke er innlogget, slipper ikke inn | Åpne <https://lesevenn.vercel.app> og <https://lesevenn.vercel.app/konto> i et **privat** nettleservindu. Begge skal sende meg til innloggingssiden |
| B | Når kontoen slettes, forsvinner alt | Lag en testkonto, lim inn en kort tekst, og slett kontoen på kontosiden. Se i Neon at tabellen `tekst` ikke har teksten lenger, og at `user` ikke har testkontoen |
| C | Mange feil passord på rad blir stoppet | Logg inn med feil passord 6 ganger raskt etter hverandre (under et minutt mellom hvert). De fem første skal si at passordet er feil; det sjette skal gi «For mange forsøk på kort tid.» med antall sekunder, og knappen skal vise «Vent N s» til den blir «Logg inn» igjen *(endret 23.11: før var grensen 3 per 10 s)* |

### A. Uinnloggede slipper ikke inn
- Hva jeg gjorde: Jeg åpnet lenkene i et privat nettleservindu, i motsettning til det vanlige nettleservinduet
- Hva jeg fant: Vanligvis kommer jeg rett inn på min egen konto når jeg limer inn i vanlig nettleser, mens i privat så ble jeg bare omdirigert til innlogging
- Status: Testet

### B. Sletting tar med alt
- Hva jeg gjorde: Jeg lagde en testkonto, kjørte en tekst gjennom den, og fikk den til å lage oversikt. Deretter så jeg at disse avsnittene hadde blitt lagret i Neon. Deretter slettet jeg prøvebrukeren min fra appen. 
- Hva jeg fant: Når jeg slettet brukeren min i appen, så ble også dataene slettet fra neon. 
- Status: Testet.

### C. Feil passord på rad stoppes
- Hva jeg gjorde: Jeg prøvde å skrive inn feil passord flere ganger på rad, innenfor en kort tidsramme 
- Hva jeg fant: Jeg fikk da opp en feilmelding om det var for mange forsøk.
- Status: Testet

## Innsyn — når en elev ber om en kopi

«Vilkår og personvern» lover at eleven kan få vite hva som er lagret og få en
kopi. Slik svares det:

```bash
npx vercel env pull .env.local          # hvis .env.local ikke peker mot Neon
node data/innsyn.mjs elev@eksempel.no   # skriver innsyn-<dato>.json
node data/innsyn.mjs elev@eksempel.no --ut innsyn-kopi.json
```

Skriptet leser bare (spørringene går i `READ ONLY`-transaksjoner), og henter
alle rader i tabellene som peker til kontoen eller tekstene dens, pluss
`forbruk`. Passordhash og økttokener tas ut. Ukjent e-post gir en melding og
exit-kode 1. Fila inneholder elevens tekster: send den til eleven, og slett
den etterpå (`innsyn-*.json` er i `.gitignore`). Testene står i
`data/innsyn.test.ts`.

## Oppsummering

Gjennomgangen viste at det har blitt tenkt på mange scenarioer som gjelder for innlogging, og at testene viser at det er som forventet. 