# Refleksjonsrapport - Programmering med KI

<!--
ARBEIDSUTKAST 28.11.2026.
Fakta og beskrivelser er fylt ut av Claude Code ut fra repoet. Alt merket ✍️ er din egen refleksjon og står tomt med vilje.
Linjene som starter med «> 📎 Underlag:» peker på råstoff i repoet. Slett dem før levering.
Samlet oversikt over kildene per del: kildekart-refleksjonsrapport.md.
Les gjennom faktadelene også: de er skrevet i din stemme, men det er du som står for dem.
-->

## 1. Gruppeinformasjon

**Gruppenavn:** G129

**Gruppemedlemmer:**
- Arve Esteban Handeland - [261484]

**Dato:** [01.12.2026]

---

## 2. Utviklingsprosessen

### 2.1 Oversikt over prosjektet

Jeg har laget **Lesevenn**, som utad heter **LeseBuddy**. Det er en nettapp for leseforståelse for elever på videregående skole. Eleven limer inn en fagtekst, laster den opp som PDF eller fotograferer den fra boka. Deretter følger appen en fast lesestrategi i tre steg:

1. **Før lesing:** eleven ser bare overskriftene, merker hva hun kan fra før («Mye», «Litt», «Ingenting ennå», «Skjønner ikke») og skriver ett «lurer på»-spørsmål.
2. **Under lesing:** fagord i teksten er markert, og hvert av dem har en forklaring som eleven kan åpne.
3. **Etter lesing:** eleven sjekker forståelsen med quiz, øvekort og en skriftlig fagsamtale, der en språkmodell vurderer svaret hennes og stiller oppfølgingsspørsmål. Alt generert innhold viser til avsnittet i teksten det bygger på.

Appen har også morsmålsstøtte (ukrainsk er kvalitetssikret, arabisk med høyre-til-venstre-visning er modellstøttet), mapper som samler flere tekster til samme prøve, og et arbeidsbord og en landingsside.

**Hovedmålet** var å gi elever som strever med lange fagtekster, en lesevane og ikke en snarvei. PRD-en begrunner behovet med PISA 2025, der 34 prosent av norske 15-åringer lå under minimumsnivået i lesing. Et like viktig mål for meg var å *vise* at innholdet modellen lager holder mål. Prinsippet som bærer prosjektet er at ingen kvalitetspåstand teller uten måling mot et fast testsett (et *gullsett*) som jeg har laget selv.

Appen er i drift på Vercel. Koden ble frosset med git-taggen `kodefrys`.

> 📎 Underlag: [prd-lesevenn.md](prd-lesevenn.md) §1–§2, [proposal-lesevenn.md](proposal-lesevenn.md), [README](../../README.md).

### 2.2 Arbeidsmetodikk

**Oppgavefordeling.** Jeg har jobbet alene, så det var ingen fordeling mellom gruppemedlemmer. I praksis gikk fordelingen mellom meg og KI-agenten. Jeg bestemte hva som skulle lages, skrev fasitene i gullsettene, testet appen på telefon og PC og godkjente hver utrulling. Agenten skrev det meste av koden, testene og planleggingsdokumentene, og den kjørte målingene. Fremdriftsplanen regnet med 25 timer i uka og to milepæler: M0 30. oktober (kjernen bygget og målt) og M1 20. november (alt i v1 bevist).

**Verktøy for samarbeid og versjonskontroll.**
- **Git og GitHub** (`IBE160-2026/G129-handeland`). Ca. 325 commits fra 9. september til kodefrysen, de fleste i oktober og november. Større endringer ble bygget på egne grener (for eksempel `designfase`, `mapper`, `vilkaar`, `design-runde-3`) og merget til `main` etter gjennomgang og min godkjenning.
- **Sesjonslogger** i `.logs/arve/` og en liste over åpne punkter i `.logs/arve/issues.md`, etter oppsettet foreleser la inn i repoet 26. oktober.
- **Tilbakemelding fra foreleser** på product brief og PRD ([tilbakemelding-product-brief.md](tilbakemelding-product-brief.md), [tilbakemelding-prd.md](tilbakemelding-prd.md)).
- ✍️ [Hvordan fungerte dette for deg?]

**Bruk av KI i prosessen.** KI ble brukt i alle faser, fra product brief til produksjonsutrulling. Hvert steg er sporbart på tre måter:
- [promptlogg.md](promptlogg.md): alle promptene mine, ordrett og med tidspunkt. Den genereres automatisk fra øktene av en hook.
- [ki-logg.md](ki-logg.md): min vurdering av hva jeg ba om, hva som kom tilbake og hva jeg gjorde med det. Den har 26 oppføringer der et KI-forslag ble forkastet, vesentlig endret eller kontrollert uavhengig.
- [kodefunn.md](kodefunn.md): 28 feil og svakheter i KI-generert kode, med hvordan hver ble funnet og rettet.

### 2.3 Teknologi og verktøy

- **Frontend:** Next.js 16 (App Router), React 19, TypeScript og Tailwind CSS 4.
- **Backend:** serverhandlinger i Next.js. Anthropic SDK for modellkallene, Zod for å validere at modellsvarene har riktig form, pdfjs-dist for PDF-uttrekk og Better Auth for innlogging (invitasjonskode, aldersgrense 15 år, innloggingssperre).
- **Database:** PostgreSQL med Drizzle ORM. Neon i drift (Frankfurt), Docker lokalt, og PGlite som alternativ uten Docker.
- **Språkmodeller i appen:** Claude Haiku 5.5 til fagord, quiz, oversettelse, minnevers og bildeuttrekk. Claude Sonnet 5.5 til fagsamtalen og svarvurderingen, som er den vanskeligste oppgaven. Promptene er versjonert, og bare versjonene i `prompts/gjeldende.json` tas i bruk.
- **KI-verktøy i utviklingen:** Claude Code i VS Code, med Claude Opus 5 og senere Claude Opus 5.5. Underagenter ble brukt til implementering og uavhengig kodegjennomgang.
- **Andre verktøy:** VS Code; BMAD Method (planleggingsskillene for brief, PRD, arkitektur og UX, og fra 12. november BMAD v6.12.4 med `bmad-build` i repoet); Vercel for drift; Vitest for enhetstester; Playwright og axe-core for demotest, README-test og tilgjengelighetssjekk; Docker.

### 2.4 Utviklingsfaser

**Fase 1: Planlegging (september)**
- Det hele startet med en idémyldring med Claude for å kartlegge litt mulighetsrom i forkant av product brief innlevering. Jeg hadde noen forslag, men så landet vi dette konseptet som en kombinasjon av et av prosjektforslagene og en refleksjon i etterkant av PISA-resultatene. Siden det har det egentlig vært en prosess som Claude har ledet meg gjennom. Planleggingsprosessen handlet i stor grad om å kartlegge hvor omfattende dette prosjektet skulle bli: hvilke funksjonaliteter kan implementeres, og hvilke blir for kostbare å satse på for en gruppe på én person innenfor et begrenset tidsrom; hva skal være mål for målbarhet og kvalitetssikring, og hva er en fornuftig progresjon. Denne fasen var preget av det var flere for meg ukjente verktøy, både Claude i seg selv, men også rammeverket Bmad, det å bruke KI på ulike plattformer, som VSC, terminal og som app var uvant, samt hvordan man kan være mer presis med språk for å få bedre resultat og slippe spørringer. 

- Repoet ble opprettet 9. september. Product brief ble skrevet og fikk tilbakemelding fra foreleser.
- 25. september ble briefen gjort om til en PRD (`bmad-prd`) med addendum og tre gjennomganger: kvalitetsrubrikk, avstemming mot briefen og en adversarisk gjennomgang av omfang og målbarhet. Testsettene ble halvert etter den siste, og flere terskler ble endret.
- 27.–28. september ble bildeinnlesing tatt inn og Mapper tatt ut. Etikken rundt datakjeden ble skrevet ut (personvern, opphavsrett, hvor data behandles).
- 29.–30. september kom arkitektur ([arkitektur-lesevenn.md](arkitektur-lesevenn.md), AD-1 og utover), fremdriftsplan og proposal.
- **KI-bruk:** Claude Code skrev utkastene. Jeg styrte med spørsmål og innvendinger og godtok, endret eller forkastet. KI-logg oppføring 1–9 er fra denne fasen: blant annet feil målgruppe i hele dokumentet, et testsett som bare dekket ett programområde, og et krav om kjørbarhet som PRD-en manglet og som foreleser fant.
- Promptene fra fasen står i [promptlogg.md](promptlogg.md).

**Fase 2: Utvikling (oktober – november)**
  
  - I utviklingsfasen måtte jeg først legge grunnvollen med å koble på Vercel for hosting, Neon for database, og fikse Claude API-en. Så var det første steget for koding innloggingen, og å teste ulike, potensielle sikkerhetshull der. Deretter gikk jeg i gang med å jobbe med "kjerneløypa" altså den intenderte ruta for en bruker. Fra start handlet dette om å kunne lime inn en tekst, eller laste opp en pdf. Dette var greit, men så var det litt jobb  klare å definere overskrifter (som aktiveringen av forkunnskaper tar utgangspunkt i). Neste steg i løypa er at KI-en skal klare å plukke ut de viktigste fagbegrepene, for så å gi en god forklaring på dem. Til dette ble gullsettet utviklet og brukt. Dette var seks ulike tekster (ulike i stil og sjanger), hvor jeg skulle prøve å plukke ut det jeg mente var fagord. Dette var for å ha noe som KI-en kunne måles opp mot, mtp. reliabilitet og indrevaliditet. Neste steg i løypa er øvingen i etterkant, quiz, øvekort, fagsamtale og minnevers. I utviklingen av spesielt quiz, fagsamtale og minnevers ble gullsettet også brukt. Her var det mange iterasjoner frem-og-tilbake for å vurdere KI-ens svar og mine egne (jeg sleit med å konsekvent forholde meg til reglene vi hadde definert, og da måtte vi vurdere om reglene var hensiktsmessige eller burde endres). I denne fasen ble "minnevers" funksjonen utforsket i flere omganger, hvor vi rett-og-slett ikke klarte å lage gode nok rammer for KI-en til at den klarte å gjennomføre oppgaven på en måte som tilfredsstilte meg. Det er fristende å formulere det som: KI-en klarte ikke å balansere mellom rigide rammer og kreativ utforming. For å teste funksjoner gjorde vi stadige tester på mobil og pc-plattformer i forbindelse med uttrulling, for å sjekke at ting fungerte. 
  
  -Videre funksjonaliteter 
  Vi jobbet også med å legge inn funksjoner som styrker for brukere med andre morsmål, hvor de viktigste fagbegrepene blir oversatt. For å kvalitetssikre ukrainsk fikk jeg en person med ukrainsk som morsmål til å lese gjennom språk og formuleringer og svare på noen spørsmål til det språklige i teksten. 
  Fagsamtalen ble også testet ved at jeg skulle skrive spørsmål til ulike tekster, og potensielle elevsvar, som vi skulle teste at KI-en kategoriserte som planlagt. Dette krevde også en del iterasjoner. 
  Bilde-funksjonalitet ble lagt inn igjen, med begrunnelse i at dette nok er den måten målgruppen trolig vil bruke appen mest på: det er ikke sikkert man har fagbøker digitalt, og da kan man hverken lime inn tekst eller laste opp pdf.
  Når dette var gjort var fokuset å få til et design som jeg syns apperlerte, bygget opp under konseptet, og dekket ulike brukerbehov (en tanke om universell utforming). Her testet jeg ulike funksjonaliteter med skjermleser, tydelige knapper, mulighet for å endre skriftstørrelse og spacing, gode kontraster, noe venstrehendt-funksjon, og genrelt se til at ting ikke bryter åpenbart med designprinsipper som konsistens, affordance, feedback etc. Vi utviklet maskoten Buddy, som er med i både navn, konsept, og som samtalepartner. Vi jobbet med fargeprofiler for å finne noe som kunne være både appelerende og ikke distraherende, samtidig som det skiller seg litt ut. I denne subfasen ble subagenter flittig brukt for å su(b)plere hovedagenten, og det ble mange itereringer for å tweeke funksjoner. 

  Gjennom hele utviklingsfasen ahr det blitt gjort vurderingen mhp. etikk og regelverk: hvem behandler data, hva bør man tenke på når det er unge involvert, og da på slutten her ble det laget vilkår for bruk, og lagt inn en aldersgrense. 

  På slutten ble det også lagt til en funksjon som egentlig var tatt ut av løypa, nemlig mappe-muligheter: det å kunne samle flere tekster sammen hvis de tilhører samme tema, og kunne få litt konsolideringsaktiviteter som går på tvers av flere tekster. Her er det enda potensial for videreføring, men pga. gjenstående tid, ble det valgt å ikke gjøre så mye mer med det. 

- **Kjerneløypen og M0 (oktober):** innlesing (innliming, PDF), overskriftskontroll, aktivering, lesevisning med fagord, quiz, øvekort, fagsamtale og morsmål. Parallelt annoterte jeg gullsettene og målte promptene mot dem: fagord (FR-8), quiz (FR-14), minnevers (FR-31) og oversettelse (FR-28, kontrollert av en morsmålsbruker). M0 ble ferdigstilt 29.–30. oktober.
- **M1 (november):** et samtalegullsett med 36 elevsvar som jeg skrev selv, og som består sikkerhetsporten (0 misoppfatninger lest som dekkende). Videre bildeinnlesing, telefontest i prod og flytendringer etter den.
- **Designfase og slakk (12.–25. november):** design og opplevelse ble spesifisert med `bmad-ux` (DESIGN.md og EXPERIENCE.md, navnet LeseBuddy) og bygget i bolker med `bmad-build`. Hver bolk fikk egen spesifikasjon, implementering og gjennomgang av en til tre agenter som ikke hadde skrevet koden. Deretter Mapper i en lett variant (FR-50–52), vilkår og aldersgrense (FR-53), bruksgrenser (FR-54) og tre runder med prodtest på telefon og PC, med rettelser.
- **Kodefrys:** kontrollrunden før taggen ga 806 av 806 enhetstester, demotest 3 av 3, tilgjengelighet 656 av 656 og README-test 9 av 9.
- **KI-bruk:** Claude Code skrev koden, testene og måleskriptene og rullet ut når jeg sa ja. KI-logg oppføring 10–26 og alle 28 kodefunn er fra denne fasen. Spesifikasjonene fra hver bolk ligger i `_bmad-output/implementation-artifacts/`, og sesjonsloggene i `.logs/arve/`.
- Promptene fra fasen står i [promptlogg.md](promptlogg.md).

---

## 3. Utfordringer og løsninger

### 3.1 Tekniske utfordringer

**Utfordring 1: Målingene overskrev mine utfylte vurderingsark**
- Problem: 9. november kjørte agenten hele testpakken (`npx vitest run`) i stedet for `npm test`. Da ble også måleskriptene kjørt, og de skrev nye, tomme versjoner av vurderingsarkene for quiz, minnevers og forklaringer over arkene jeg allerede hadde fylt ut.
- Løsning: arkene var committet og ble hentet tilbake fra git. To dager etter ble målingene endret, så de aldri skriver over et ark som finnes (`maaling/skriv-ark.ts`), og `npm test` holder målingene utenfor.
- KI sin rolle: agenten gjorde feilen, oppdaget den selv i `git status`, sa fra og rettet den. Dette var jo litt skummelt, da det kunne ført til en del merarbeid, men jeg opplevde det egentlig som tillitsbyggende at det var KI-en som fant det selv. Jeg hadde nok ikke klart å finne feilen, og måtte kanskje bare lete i git etter versjoner hvor arkene ikke var overskrevet, gitt at jeg hadde klart å konkludere med at det var det som var feilen. Siden vi jevnlig har commitet endringer til git, så var det heldigvis ikke så mye konsekvenser, men det ble en liten oppvekker til meg om viktigheten ved å bruke git, selv med KI-agenter. 

> 📎 Underlag: [ki-logg.md](ki-logg.md) 2026-11-09, kodefunn 25.

**Utfordring 2: Koden lovet at IP-adressen ikke ble lagret, men den ble lagret**
- Problem: en kommentar i koden og en grønn test sa at IP-adressen ikke ble lagret. Innloggingsbiblioteket (Better Auth) lagret likevel adressen i klartekst i tabellen `rate_limit`, fordi telleren for innloggingsforsøk bruker IP-adressen som nøkkel. Testen sjekket bare øktene.
- Løsning: funnet 19. november da vilkårsteksten skulle si nøyaktig hva som lagres. Telleren lagrer nå en HMAC-SHA256-hash av nøkkelen, og de gamle radene ble slettet i migrasjon 0010. Nye tester sjekker at nøkkelen ikke inneholder adressen.
- KI sin rolle: den KI-skrevne koden og testen inneholdt feilen. Funnet kom av at et personvernkrav måtte sjekkes mot hele databasen, ikke bare mot det kommentaren pekte på. Dette opplevdes litt mer som en tilfeldighet at det ble nøstet opp i. Hadde vi ikke gått i gang med vilkårsutviklingen, så hadde det nok ikke blitt funnet, og det overrasker meg litt, når det stod så eksplisitt i forkant at det ikke skulle lagres, og jeg er glad at det ble funnet. 

> 📎 Underlag: [kodefunn.md](kodefunn.md) funn 28 (samme mønster som funn 3 og 4).

**Utfordring 3: Måling av en ikke-deterministisk modell**
- Problem: et modellkall gir ikke samme svar to ganger. En test som krever et bestemt svar, feiler tilfeldig, og fagorduttrekket varierte fra kjøring til kjøring (Jaccard 0,734 med ett kall).
- Løsning: testene som sjekker flyten (demotesten), ble skilt fra målingene av kvalitet (gullsettene). Lagrede modellsvar i `testdata/modellsvar/` gjør at appen og testene kan kjøres uten API-nøkkel. Fagorduttrekket kjøres fem ganger, og et uttrykk beholdes når minst tre av kjøringene fant det (Jaccard 0,865).
- KI sin rolle: Her var det i stor grad KI som oppdaget utfordringen, og det ligger jo tett opp mot måten KI er bygget på, som probabilistisk, så jeg syns det var en fin løsning. Så kunne man sikkert kjørt uttrekket enda flere ganger, og stilt høyere krav, men her stolte jeg på KIens vurdering om at dette var et bra krysningspunkt mellom reliabilitet og kost. 

> 📎 Underlag: [prd-lesevenn.md](prd-lesevenn.md) §9.5 («Hva demoløypen ikke tester»), `prompts/gjeldende.json` (`_om_konsistens`), [generatorer/lagretsvar.ts](../../generatorer/lagretsvar.ts).

### 3.2 Samarbeidsutfordringer

Prosjektet er gjennomført av én person. De som har bidratt utenfra:
- foreleser, med tilbakemelding på brief og PRD og oppsett for sesjonslogg;
- en morsmålsbruker som kvalitetssikret de ukrainske oversettelsene (FR-28);
- en utenforstående leser som vurderte tonen i fagsamtalen;
- en testbruker (SM-10).

Jeg vil ikke si at det har vært noen særlige utfordringer med noen av disse partene egentlig. De utenforstående har vært veldig behjelpelige og effektive, uten at jeg har måttet mase, så det har gått veldig fint. 

### 3.3 KI-spesifikke utfordringer
Jeg har for det meste brukt Claude Opus 5.5 på medium, og den syns jeg har vært god til å forstå hva jeg mener, og stoppe opp og stille spørsmål hvis jeg har vært inkonsistent eller tvetydig. Likevel er det noen erfaringer med at jeg ikke har vært god nok til å være presis, eller hvor KI-en ikke har klart å forholde seg til all informasjon godt nok (kanskje litt for fullt kontekstvindu), eller at jeg forventer at den skal oppføre seg mer menneskelig enn den klarer.

**Eksempler på brukerfeil:**
- Den antok at appen var laget for ungdomsskoleelever, mens jeg hadde tenkt at den skulle være for videregående elever, men det hadde jeg ikke sagt. 
- KI-en foreslo å droppe bildeinnlesing, fordi jeg ikke hadde gitt i kontekst at de fleste elever har papirbøker, og ikke pdf-er.

**Dokumenterte eksempler på KI-feil:** (se [ki-logg.md](ki-logg.md) og [kodefunn.md](kodefunn.md)):
- **Feil i utdata som besto alle kontroller:** quizen hadde en gal fasit (renter som terminbeløp, oppføring 12), og minnevers som rimet og var faktariktige, løste likevel ikke oppgaven (oppføring 14).
- **Svakt kildegrunnlag:** agenten konkluderte riktig om Anthropics vilkår og om forskning.no, men på for tynt grunnlag. Det kom fram fordi jeg spurte etter kilden (oppføring 7 og underlaget 8.10).
- **Feil i prosessen:** vurderingsark overskrevet (oppføring 21) og utrulling uten å si hva som fulgte med (oppføring 22).
- **Feil i KI-skrevet kode:** 28 kodefunn, blant annet en endring i flyten som brøt to sjekkskript ingen kjørte (funn 27) og IP-adressen over (funn 28).

**Eksempler på forventningsproblemer:**
- Jeg forventet at den skulle klare å være mer kreativ med minneversene, men den forholdt seg veldig rigid til reglene vi hadde satt (egentlig åpenbart), noe som gjorde at vi måtte kjøre mange iterasjoner for å spisse reglene, men da ble det etter hvert for mange til at den klarte å følge alle samtidig. Dette tydeliggjorde det for meg a) hvor lite konsekvent jeg er, b) hvor vanskelig det er å formulere regelsett, c) at nettopp dette kanskje er noe av det menneskelige touchet som er vanskelig å replisere.

Slik ble det håndtert: gullsett med fasit som jeg skrev selv, uavhengige gjennomganger av koden, testing i prod på telefon, og faste rutiner etter feilene (`npm test` i stedet for full vitest, liste over endringer før hver utrulling).

---

## 4. Kritisk vurdering av KI sin påvirkning

### 4.1 Fordeler med KI-assistanse

**Effektivitet og produktivitet:**
- Jeg har virkelig fått øynene opp for hvor stor gevinsten er ved å bruke KI til slike prosjekter. For meg som nybegynner var KI-en helt uerstattelig når det kommer til alt av koding, implementering og teknologisk forståelse, og det er imponerende hvor raskt den jobber med å skape og evaluere disse tingene. Dette gjelder alt av koding, å skape en grafisk profil på slutten, men også å skape tester og mål som brukes for å evaluere det som er laget. Når jeg har jobbet med webutvikling før, har jeg prøvd å skape ting som jeg ser for meg, og det er bemerkelsesverdig hvor mye bedre KI-en er på det enn jeg er til å gjøre det selv: den gjør tekniske ting som jeg ikke forstår, og den gjør det så utrolig raskt.
- Jeg har også blitt veldig overrasket over hvor behagelig det har vært å jobbe innenfor et satt rammeverk (BMAD), hvor min rolle er å ha oversikt og ta beslutninger, mens det meste av arbeidet blir delegert til agenter, og hvor de hele tiden forholder seg til dokumentene med regler og mål. Dette har mye å si for fremdriften, og ikke minst for hvor målrettet vi klarte å jobbe.

**Læring og forståelse:**
- En ting som jeg har lært en del av, er å se hvordan KI stadig må formulere tester og mål for å se om noe er godt nok. Dette har både gått på ting som reliabilitet og validitet, men også brukergrensesnittet. Til dette hører det også at KI-en lager tester som jeg har måttet utføre, som den selv ikke kan vurdere. Det at den har en så klar tanke om hvilke svakheter den har, og at den da legger opp til å delegere oppgaver til meg for å løse dette, syns jeg er interessant. Generelt det å vurdere seg selv, og komme med innspill til når den skal bruke sub-agenter eller at jeg bør sette opp innsatsen, det syns jeg har vært spennende. Samlet sett vekker dette tillit til at den fungerer bra, siden den sier ifra når den "trenger støtte".

**Kvalitet på koden:**
- ✍️

> 📎 Forslag til kvalitet på koden, der KI selv fant eller foreslo forbedringer: (1) κ-metoden ble regnet ut for hånd før verktøyet ble skrevet, og KI så at den aldri kunne gi et positivt tall (KI-logg 2026-10-16, kodefunn 12). (2) KI-gjennomgangene av PRD-en fant krav som opphevet hverandre (FR-20/FR-21) og et vern som aldri kunne slå inn ([underlaget](underlag-refleksjonsrapport.md), «Kvalitetssikring som faktisk fant feil»). (3) En gjennomgangsagent fant at README-testen og tilgjengelighetssjekken var brutt (kodefunn 27). (4) Etter de overskrevne arkene ble målingene endret så de aldri skriver over et ark (kodefunn 25), og mutasjonstesten viser at testene merker når sikkerhetssjekkene ødelegges (14 av 14, [gjennomgang-innlogging.md](gjennomgang-innlogging.md)). Flere: kodefunn 15, 16 og 18. Motpunkt til 4.2: lesebredden (KI-logg 28), der KI var sikker og tok feil.

> 📎 Underlag: fremdriftsplanen (timeanslag og delingen mellom hva som kan delegeres og ikke), testtallene ved kodefrysen, gjennomgangene i bmad-build (KI-logg 2026-11-12).

### 4.2 Begrensninger og ulemper

**Kvalitet og pålitelighet:**
- ✍️

**Avhengighet og forståelse:**
- ✍️

**Kreativitet og problemløsning:**
- ✍️

> 📎 Underlag: KI-logg oppføring 12, 14, 15 (minnevers v4–v6 forkastet), 16, 17 og 23 (din vurdering endret etter KI-argument); kodefunn 27 og 28.

### 4.3 Sammenligning: Med og uten KI
✍️

### 4.4 Samlet vurdering
✍️

> 📎 Underlag: avsnittet «Et mønster verdt å skrive om» under «Status mot FR-38» i [ki-logg.md](ki-logg.md).

---

## 5. Etiske implikasjoner

### 5.1 Ansvar og eierskap
✍️

> 📎 Underlag: [underlag-refleksjonsrapport.md](underlag-refleksjonsrapport.md) («Eierskap og opphavsrett», forskning.no forkastet på vilkårene), [addendum-lesevenn.md](addendum-lesevenn.md) §6.

### 5.2 Transparens
✍️

> 📎 Underlag: promptlogg, KI-logg, kodefunn og at appen sier at vurderingen kan være gal (FR-23, svarvurderingen er aldri en karakter).

### 5.3 Påvirkning på læring og kompetanse
✍️

### 5.4 Arbeidsmarkedet
✍️

### 5.5 Datasikkerhet og personvern

**Hvilke data som ble delt (fakta):**
- **Med Claude Code under utviklingen:** kildekoden, planleggingsdokumentene, gullsettene og samtalene. Forbrukervilkårene tillater trening som standard, og transkripsjoner lagres i seks år.
- **Fra appen til Anthropics API:** elevens tekst, svarene i fagsamtalen og bilder av boksider. Det skjer under Commercial Terms, som ikke tillater trening på innholdet. Behandlingsstedet er ikke låst til EU, og standardkontraktene i databehandleravtalen er overføringsgrunnlaget.
- **I appens egen database (Neon, Frankfurt):** konto, tekster og svar. Bilder lagres ikke, og IP-adressen lagres bare som hash.
- **Tiltak i appen:** invitasjonskode, aldersgrense 15 år, avtale som behandlingsgrunnlag (ikke samtykke), sletting av konto, innsyn med `data/innsyn.mjs`, tegngrense på 8 000 og inntil fire bilder.

✍️ [Risikoer, og hvordan man bør tenke om sikkerhet]

> 📎 Underlag: [underlag-refleksjonsrapport.md](underlag-refleksjonsrapport.md), «Etisk refleksjon: datadeling». Den er allerede skrevet av deg 2. oktober («jeg er mye mer blottstilt enn mine brukere»). [gjennomgang-innlogging.md](gjennomgang-innlogging.md).

---

## 6. Teknologiske implikasjoner

### 6.1 Kodekvalitet og vedlikehold
✍️

### 6.2 Standarder og beste praksis
✍️

> 📎 Underlag: `prompts/gjeldende.json` (`_om_tenkning`: to modeller i samme familie krevde motsatt innstilling for tenkemodus, så en regel basert på modellnavnet ville gitt feil 400), kodefunn 3, 4 og 28 (kommentar og grønn test som lovet mer enn koden holdt).

### 6.3 Fremtidig utvikling
✍️

---

## 7. Konklusjon og læring

### 7.1 Viktigste lærdommer
1. ✍️
2. ✍️
3. ✍️

### 7.2 Hva ville dere gjort annerledes?
- Tekniske valg: ✍️
- Bruk av KI: ✍️
- Samarbeid og organisering: ✍️

### 7.3 Anbefalinger
- Råd om effektiv bruk av KI: ✍️
- Fallgruver å unngå: ✍️
- Beste praksis dere oppdaget: ✍️

### 7.4 Personlig refleksjon (individuelt)

**Arve Esteban Handeland:**
✍️

---

## 8. Vedlegg

- GitHub-repo: <https://github.com/IBE160-2026/G129-handeland> (kodefrys: taggen `kodefrys`)
- Appen i drift: [URL]
- KI-logg: [ki-logg.md](ki-logg.md)
- Promptlogg: [promptlogg.md](promptlogg.md)
- Kodefunn: [kodefunn.md](kodefunn.md)
- Promptregister med måletall per versjon: [prompts/REGISTER.md](../../prompts/REGISTER.md)
- PRD, arkitektur og fremdriftsplan: [prd-lesevenn.md](prd-lesevenn.md), [arkitektur-lesevenn.md](arkitektur-lesevenn.md), [fremdriftsplan.md](fremdriftsplan.md)
- Demotest ved kodefrys: [maaling/resultater/demotest-2026-11-28.md](../../maaling/resultater/demotest-2026-11-28.md)
- Skjermbilder: [legg inn]

---

**Ordantall:** [Ca. antall ord]

**Forventet lengde:** 3000-5000 ord (avhengig av gruppestørrelse og prosjektets kompleksitet)
