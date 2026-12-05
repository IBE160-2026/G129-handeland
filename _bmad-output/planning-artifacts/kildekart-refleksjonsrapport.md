---
title: Kildekart for refleksjonsrapporten
status: arbeidsdokument
created: 2026-11-28
---

# Kildekart for refleksjonsrapporten

Hvor du finner råstoff til hver del av [refleksjonsrapport.md](refleksjonsrapport.md). Dette er pekere, ikke ferdig tekst: vurderingen skal være din. Det eldre [underlag-refleksjonsrapport.md](underlag-refleksjonsrapport.md) dekker planleggingsfasen (september–oktober) i mer detalj.

## Kildene, kort

| Kilde | Hva den er | Best til |
|---|---|---|
| [ki-logg.md](ki-logg.md) | Din vurdering av KI-bruken, 26 oppføringer med type (forkastet, endret, fanget) | Del 3.3, 4 og 5. Det sterkeste beviset for kritisk bruk |
| [promptlogg.md](promptlogg.md) | Alle promptene dine, ordrett med tid, laget automatisk av en hook | Sitere hva du faktisk ba om. Vise at KI-bruken er dokumentert (5.2) |
| [kodefunn.md](kodefunn.md) | 28 feil og svakheter i KI-skrevet kode, med hvordan de ble funnet | Del 3.1, 4.2 og 6 |
| [gjennomgang-innlogging.md](gjennomgang-innlogging.md) | Kodegjennomgang av innlogging, sletting og lagring, med mutasjonstest | Del 5.1, 5.5 og 6.1 |
| [prompts/REGISTER.md](../../prompts/REGISTER.md) | Appens prompter, versjon for versjon, med måletall | Del 4.1 (kvalitet), 6.2 og 7.1 |
| `maaling/resultater/` | Rådata fra alle målinger (FR-8, quiz, minnevers, samtale, annoteringsstøy, demotest, tilgjengelighet) | Tall som underbygger påstander |
| `.logs/arve/` 999–990 | Sesjonslogger, én per arbeidsøkt eller feature, fra 29.10 | Del 2.4 (tidslinje) og 2.2 (arbeidsmåte) |
| `.logs/arve/issues.md` | Åpne og lukkede punkter med dato | Hva som ble utsatt og hvorfor (7.2) |
| `.memlog-lesevenn.md`, `.memlog-arkitektur.md` | Kronologiske beslutningslogger fra planleggingen | Del 2.4 fase 1 |
| [beslutningslogg-prd.md](beslutningslogg-prd.md) | Historikken som ble flyttet ut av PRD-en i runde 2 | Hvordan planen endret seg (4.3, 7.2) |
| [tilbakemelding-product-brief.md](tilbakemelding-product-brief.md), [tilbakemelding-prd.md](tilbakemelding-prd.md) | Forelesers tilbakemeldinger | Del 3.2 (samarbeid utenfra) |
| `arbeidsnotater/` og `reviews/` | KI-gjennomganger av PRD-en (rubrikk, adversarisk, omfang) | Del 4.1: KI som kritiker, ikke bare som skriver |
| `_bmad-output/implementation-artifacts/` | Spesifikasjonene for hver bolk og `deferred-work.md` | Del 2.4 fase 2 og 6.1 |
| [fremdriftsplan.md](fremdriftsplan.md) | Plan og timeanslag fra 29.9 | Del 4.3: plan mot faktisk |
| Git-historikken og taggen `kodefrys` | 9 commits i september, 143 i oktober, 171 i november | Del 2.2 og 7.1 |

## Forslag per del av rapporten

### 2.2 Arbeidsmetodikk
- **Arbeidsavtalen med agenten** er et funn i seg selv: commit og push uten å spørre, men ja kreves for utrulling, migrering og kostnad. Regelen om å liste endringene før hver utrulling kom etter KI-logg nr. 22.
- **Sesjonslogger etter forelesers oppsett** (fra 26.10): én fil per økt med oppgave, plan, resultat og åpne punkter.
- **bmad-build fra 12.11**: hver bolk fikk spesifikasjon, implementering og uavhengig gjennomgang av en til tre agenter. Se KI-logg 2026-11-12, som fortsatt mangler din vurdering.

### 2.4 Utviklingsfaser
Tidslinjen ligger i sesjonsloggene:

| Logg | Dato | Hva |
|---|---|---|
| 999 | 29.10 | M0 ferdigstilt |
| 998 | 6.11 | Samtalegullsettet, 36 elevsvar du skrev selv |
| 997 | 13.11 | Designfasen (bmad-ux, LeseBuddy) |
| 996 | 16.11 | KI-feil og bruksgrenser |
| 995 | 18.11 | Forkunnskap og tenkeindikator |
| 994 | 19.11 | Design runde 2 |
| 993 | 19.11 | Mapper lett |
| 992 | 20.11 | Vilkår og aldersgrense |
| 991 | 23.–25.11 | Design runde 3, prodtest og telefontest |
| 990 | 28.11 | Kodefrys og lesebredde |

### 3.1 Tekniske utfordringer
Tre er fylt ut. Andre sterke kandidater fra [kodefunn.md](kodefunn.md):
- **Funn 18:** seks krav var aldri bygget, og alle testene var grønne.
- **Funn 11:** innloggingsskjemaet ville gått forbi sperren mot passordgjetting.
- **Funn 8:** en heuristikk på modellnavnet gjettet riktig på to modeller og galt som regel.
- **Funn 14:** et tokentak kuttet modellsvaret midt i.

### 3.3 og 4.2 KI-spesifikke utfordringer, kvalitet og pålitelighet
- **Mønsteret «grønn test som ikke beskytter»:** kodefunn 3, 18 og 28. Kommentaren og testen så riktige ut, men sjekket feil sted.
- **Utdata som besto alle sjekker og likevel var feil:** KI-logg 14 og kodefunn 19 (minnevers), KI-logg 12 (gal fasit i quizen).
- **Lesebredden 28.11:** agentens første anslag var feil (`ch` er bredden av «0»). Det ble fanget fordi vi målte før vi endret. Et ferskt eksempel på å validere et KI-forslag, og et kandidatpunkt for KI-loggen.
- **Feil i prosessen:** KI-logg 21 (overskrevne ark) og 22 (utrulling uten å si hva som fulgte med).

### 4.1 Fordeler
- **Effektivitet:** omfanget i fremdriftsplanen sammenlignet med det som faktisk ble levert. Mapper, designfasen og vilkår kom i tillegg, i slakken.
- **KI som kritiker:** gjennomgangene i `reviews/` og `arbeidsnotater/` fant motsigelser i din egen PRD (se underlaget, «Kvalitetssikring som faktisk fant feil»).
- **Kodekvalitet:** testtallene ved frysen (806 enhetstester, tilgjengelighet 656, demotest 3/3) og mutasjonstesten i gjennomgang-innlogging.md.

### 4.2 Avhengighet og forståelse
- **KI-logg 23:** din vurdering ble endret etter et argument fra KI. Var det riktig å la seg overbevise?
- **KI-logg 13:** endringer og utrulling ble bevisst overlatt til KI.
- **Nattbolkene med fullmakt** (24.11, logg 991): hva vet du om koden som ble skrevet mens du sov?

### 4.3 og 4.4 Med og uten KI, samlet vurdering
- **Fremdriftsplanen** har et avsnitt om hva som kan delegeres til KI og hva som ikke kan. Det er en god ramme for sammenligningen.
- **«Et mønster verdt å skrive om»** nederst i statusdelen av KI-loggen: modellen holder dokumentet konsistent, men de dyreste feilene ligger i det ingen har nevnt (bildeinnlesing, KI-logg 5).

### 5.1 Ansvar og eierskap
- **forskning.no forkastet på vilkårene** (underlaget, 8.10).
- **Vilkårsteksten:** agenten skrev utkastet, og du godkjente versjonen 2026-11-20 (KI-logg 26).
- **Kodefunn 22** er bevisst ikke rettet, fordi en rettelse ville krevd en ny runde hos morsmålsbrukeren. Ansvar for kvalitet har en pris.

### 5.2 Transparens
- Promptlogg, KI-logg og kodefunn er åpenheten din om egen KI-bruk.
- **Appen er åpen overfor eleven:** «Oversettelsene er laget av en språkmodell», merknaden om at bildeuttrekk ikke er kvalitetssikret, «Uferdig» på minnevers, og at svarvurderingen aldri er en karakter (FR-23).

### 5.3 Læring og kompetanse
- **En parallell du kan vurdere:** appen er laget for at eleven ikke skal få en snarvei, men en lesevane. Gjelder det samme for deg og KI-agenten?
- **Stikkord og læringsøyeblikk** i hvert svar fra agenten (fra 16.10), og KI-logg 21 («viktigheten av å bruke git aktivt»).

### 5.5 Datasikkerhet og personvern
- **Din egen tekst fra 2.10** i underlaget («jeg er mye mer blottstilt enn mine brukere»), som nesten er ferdig.
- **Kodefunn 28** (IP i klartekst) og [gjennomgang-innlogging.md](gjennomgang-innlogging.md).
- **Covered Models** er sjekket 8.10, men må sjekkes på nytt før levering (`prompts/gjeldende.json`, `_covered_models`).

### 6.1 og 6.2 Kodekvalitet, standarder og beste praksis
- **Kodefunn 25:** arkitekturen lovet en byggtest som ikke fantes.
- **Kodefunn 27:** en endring i flyten brøt to sjekkskript som ingen kjørte.
- **Rutinene som kom ut av feilene:** `npm test` i stedet for full vitest, sjekk:readme og sjekk:tilgjengelighet etter flytendringer, og mål før du endrer.

### 7.1 og 7.2 Lærdommer, og hva du ville gjort annerledes
- **Det som ikke ble nådd:** SM-2, SM-3 og SM-8, ført ærlig i PRD §9.6 (grenen `prd-runde-2`).
- **Minnevers stoppet på v3** etter tre forkastede versjoner (KI-logg 15).
- **Mapper ut og inn igjen** (KI-logg 3, 5 og 25).
- **Kodefrysen satt en dag for sent på grunn av sykdom**, og den første feilrettingen etter frysen var dokumentert.

### 8 Vedlegg
- Telefonsjekklistene fra prodtestene: <https://claude.ai/artifact/RNJ4FJC3Gnj4itJT1HcWph> og <https://claude.ai/artifact/2nMKkqxjqbmJDr4gjZX4X9>.
- Skjermbilder av lesevisningen før og etter 28.11 ligger i en midlertidig mappe og forsvinner. Si fra hvis du vil ha dem kopiert inn i repoet.

## Hull å tette før du skriver

Alle tettet 5.12.2026: KI-loggen 12.11 (bmad-build), nr. 25 (Mapper) og nr. 26 (vilkår) har din vurdering; nye oppføringer 27 (nattfullmakten 24.11) og 28 (lesebredden 28.11); «Hva jeg tenker om resultatet» i gjennomgang-innlogging.md er fylt ut for 19.11 og 23.11.

Stoff som kom fram underveis:
- **4.2:** avtale framfor samtykke. Du forsto ikke forskjellen fullt ut, men nok til å stole på valget (KI-logg 26). Nattfullmakten: KI både bygget og lagde sjekklisten, og du gjennomførte den (KI-logg 27).
- **4.2 og 6.1:** agentgjennomganger gir mer tillit fordi gjennomgangsagenten har et rent kontekstvindu (KI-logg 12.11), men tre feil kom likevel gjennom til prodtesten (KI-logg 27).
- **5.1:** avkrysningen for vilkårene kontrolleres ikke. Den er en ansvarsfordeling, ikke en garanti for at eleven har lest.
