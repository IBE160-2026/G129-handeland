# Til sensor

## Prøv appen

- **Appen:** <https://lesevenn.vercel.app> (utad heter den LeseBuddy)
- **Invitasjonskode:** `lese-gvr2a7`

1. Gå til <https://lesevenn.vercel.app/registrer>.
2. Fyll inn invitasjonskoden over, en e-postadresse og et passord på minst 8 tegn (to ganger). E-posten bekreftes ikke, så en du ikke bruker til noe annet, går fint.
3. Kryss av for «Jeg er 15 år eller eldre» og for at du har lest vilkårene.

Appen er laget for telefon, men virker like godt på PC.

## Forslag til hva du kan teste

Lim inn en fagtekst, gjerne en av eksempeltekstene i [`testdata/eksempeltekst/`](testdata/eksempeltekst/), eller ta bilde av en side i en lærebok. Appen fører deg så gjennom tre steg:

1. **Før lesing:** kontroll av overskriftene, hva du kan fra før, og ett «lurer på»-spørsmål.
2. **Under lesing:** fagordene er markert, og hvert har en forklaring du kan åpne. Brilleknappen endrer tekststørrelse og linjeavstand.
3. **Etter lesing:** quiz, øvekort og en skriftlig fagsamtale der en språkmodell vurderer svaret ditt.

Du kan også velge morsmål på kontosiden (ukrainsk er kvalitetssikret av en morsmålsbruker), og samle flere tekster i en mappe.

**Bruksgrenser:** hver konto kan legge inn 5 tekster og starte 5 fagsamtaler per døgn, og hele appen stopper nye modellkall når døgnets samlede forbruk passerer 30 kroner. Får du beskjed om en grense, er det denne.

## Kjøre appen lokalt

Appen kan også kjøres lokalt uten API-nøkler og uten betalte kontoer, med lagrede modellsvar. Se [README](README.md#komme-i-gang). Lokalt er invitasjonskoden `lokal`.

## Dokumentasjon

| Hva | Hvor |
|---|---|
| Refleksjonsrapport | [`refleksjonsrapport.md`](_bmad-output/planning-artifacts/refleksjonsrapport.md) |
| KI-logg (min vurdering av KI-bruken) | [`ki-logg.md`](_bmad-output/planning-artifacts/ki-logg.md) |
| Promptlogg (alle promptene, ordrett) | [`promptlogg.md`](_bmad-output/planning-artifacts/promptlogg.md) |
| Feil og svakheter i KI-skrevet kode | [`kodefunn.md`](_bmad-output/planning-artifacts/kodefunn.md) |
| Kravspesifikasjon, arkitektur og plan | [`prd-lesevenn.md`](_bmad-output/planning-artifacts/prd-lesevenn.md), [`arkitektur-lesevenn.md`](_bmad-output/planning-artifacts/arkitektur-lesevenn.md), [`fremdriftsplan.md`](_bmad-output/planning-artifacts/fremdriftsplan.md) |
| Koden slik den var ved kodefrysen | git-taggen `kodefrys` |

Arve Esteban Handeland, G129
