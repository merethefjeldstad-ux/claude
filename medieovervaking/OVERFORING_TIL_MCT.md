# Overføring av medieovervåkingen til Maritime CleanTech (Claude Team + Google Workspace)

Utgangspunkt for en ny Claude Code-økt i organisasjonens konto. Skrevet 2026-12-01.
Dokumentet oppsummerer hva som er bygget i kode, hvor alt ligger nå, hva som må flyttes, og hva som må settes opp på nytt.
Den fullstendige tekniske beskrivelsen står i overleveringsdokumentet «Overlevering Opoint-test 2026-11-20.md» (se punkt 7).
Det som ikke er sikkert, er merket «(usikker)».

---

## 1. Kort om systemet
- **Hva det gjør:** én daglig e-post med medietreff for Maritime CleanTech, laget i **Google Apps Script** (JavaScript i et regneark).
- **To kilder til treff:**
  1. **«Originalen» / Apps Script-delen** (filene `01_`–`15_*.gs`): henter ca. 50 RSS-kilder, filtrerer på søkeord, vurderer med Claude (Anthropic API) og sender merkevaredesignet e-post.
  2. **Opoint-delen** (`Opoint.gs`, `OpointTest3.gs`, `OpointKjoring.gs`): henter nyheter fra Opoint Search API (35 søk), grupperer saker med KI og prioriterer.
- **Fellesløpet** (`FellesTest.gs`) slår begge sammen til én e-post. Det er dette som er i test nå.

## 2. Hvor alt ligger i dag (privat konto, skal flyttes)

| Hva | Hvor |
|---|---|
| Kildekode | GitHub `merethefjeldstad-ux/claude`, gren `claude/laughing-maxwell-fqc8c4`, mapper `medieovervaking/` og `medieovervaking-mal/` (gjenbrukbar mal). Siste commit da dette ble skrevet: «Ettersending av daglig felles-e-post for 28.–30. nov» (`b526d76`). |
| Testregneark med bundet Apps Script | Google Drive (privat): «AI Mediaovervåking_Opoint test» |
| Originalens produksjonsregneark | Eget regneark/prosjekt (privat konto). Sender «Medieovervåking Maritime CleanTech (test) - dd.mm.åååå» hver morgen ca. 07:08 til mottakerlisten i fanen «Mottakere» (usikker på nøyaktig prosjekt/eier). |
| Overleveringsdokument (full teknisk dokumentasjon) | Drive (privat): «Overlevering Opoint-test 2026-11-20.md» |
| HTML-kopier av sendte test-e-poster | Drive-roten (privat): filer «Felles-test …», «Felles-backfill …», «Felles-daglig …» (`DriveApp.createFile`) |
| Hemmeligheter | Script Properties i testprosjektet: `OPOINT_API_KEY`, `ANTHROPIC_API_KEY`, `AI_MODEL`, `TEST_EPOST` (verdiene står ikke her) |
| Daglig test som går nå | Tidsutløsere i testkopien: `opoint_ft_dagligKjor` ca. 07:40 og `opoint_ft_dagligVakt` ca. 08:25, 1.–14. des. 2026 (hvis `planleggDagligFellesTest()` er kjørt) |

## 3. Hva som er gjort i kode
### 3.1 Originalen (sep.–nov. 2026, filene 01–15). Bygget i tidligere økter, uendret i Opoint-arbeidet
- **Fase 1:** RSS-henting, søkeordfiltrering med tier og kontekstord, dedup mot «Sendte artikler», e-post og kjøringslogg.
- **Fase 2:** KI-vurdering per treff (relevant, kategori, «Nevner oss», KI-sammendrag, notat, nytt forsøk ved parsefeil), merkevaredesignet HTML-e-post med seksjonen «Mulig irrelevant».
- **Etterprøvbarhet og kvalitet:** «Artikkellogg», modell og promptversjon i «Kjøretidslogg», regresjonstest mot referansesett, utvidet tekstgrunnlag og skyggemodus (steg B–E).
- **Mal:** `medieovervaking-mal/` er en gjenbrukbar mal av dette.

### 3.2 Opoint (18.–19. nov.): `Opoint.gs`, `OpointTest3.gs`, `OpointKjoring.gs` (heter `18_OpointKjøring` i Apps Script)
- **Klient:** Opoint Search API med `Authorization: Token`, paginering med `context`, 1 s pause mellom kall og kalltak 80. Maks 4 batcher à 25 per søk (100 dokumenter).
- **35 søk i fire strømmer:**
  - **A:** eget navn og prosjekter, samt Tier 2-ord med kontekst fra «Søkeord».
  - **B:** engelske temaord i tittel + maritim kontekst + ANDNOT-liste.
  - **C:** norske temaord.
  - **D:** utvalgte norske fagkilder etter site-id.
- **Dedup:** på equalgroup, normalisert URL og identical_documents.
- **Kildeprioritet:** nivå 1–4 fra fanen «Kildeprioritet». Nivå 4 utelates.
- **KI-saksgruppering:** samme hendelse = én sak. Representanten velges etter nivå, åpen kilde og tidligste publisering.
- **Relevans/prioritet med KI:** høy/middels/lav og én linje begrunnelse.
- **Språkfilter:** no/nb/nn/sv/da/en.
- **IMO NZF/MEPC 85:** sakene samles etter vinkling til og med 4. des. 2026.
- **«Ellers i bransjen»:** KI-sammendrag av middels-sakene med kildelenke.
- **Robusthet:** robust JSON-tolking, fanen «KI-feil», mange test- og diagnosefunksjoner (recall mot Routine-fasit, dekning, dedup, range_count).

### 3.3 Fellesløpet (19.–30. nov.): `FellesTest.gs`
- **`kjorFellesTest()`:** Apps Script og Opoint i én e-post, med opprinnelse [AS]/[OP]/[AS+OP] (testvisning).
  - Tidsvakter mot Apps Scripts grense på 6 min.
  - Opoint kan aldri stoppe e-posten.
- **Oppfølging og Oppdatering:**
  - Historikk i fanen «Sendte saker» (7 dager).
  - Tidligste publisering eller dato i URL-en før vinduet → Oppfølging.
  - KI «samme hendelse?» og «vesentlig nytt ja/nei».
  - Maks én oppdatering per sak, vist i egen blokk «Oppdateringer» (maks 3).
- **Rangering under MAKS_KORT = 8:**
  - Egne treff og Apps Script-treff kommer alltid først.
  - Deretter nyhetsverdi («stor»), så tema; norsk aktør er tie-break.
  - `HOY_KREVER_TEMA = true`.
  - Verdensførste-regel og «norsk + tema ≥ middels».
- **Ingress:** renses (søppelmønstre, byline, «Image Credits» o.l.). Første gode ingress i gruppen brukes; ellers KI-oppsummering merket «oppsummert».
- **Språk:** artikler på andre språk får aldri eget kort, bare «Også omtalt: domene (de)» eller «Også omtalt på tysk: …».
- **Kontroll-lesing før sending:**
  - Regelsjekk og KI-sjekk.
  - Endringene gjøres i dataene, og e-posten bygges på nytt.
  - Apps Script-kort kan aldri fjernes.
- **HTML-validering før sending:** feiler den, sendes versjonen uten kontroll-endringer.
- **Ingen meta-språk eller «(sak N)»** i KI-tekst. Ingen henvisning til regnearket i e-posten.
- **Backfill** (`kjorNesteBackfill`, `tilbakestillBackfill`, fanen «Backfill-status»): gjenskaper felles-e-post for tidligere datoer fra det originalen faktisk sendte (Sendte artikler + Artikkellogg + den sendte e-posten i Gmail) og kjører hele Opoint-løpet. Kjørt for 16.–20. nov. i variantene A–D.
- **Daglig test** (`planleggDagligFellesTest`, `avbrytDagligFellesTest`): kjøring ca. 07:40 og vakt ca. 08:25, med feilmelding til TEST_EPOST hvis kjøringen krasjer eller ikke blir ferdig. Første periode 21.–27. nov.; forlenget 1.–14. des.
- **Ettersending 28.–30. nov.:** `opoint_ft_ettersend28/29/30`, kjøres én om gangen.
- **Dekningssøk** (`opoint_ft_dekningD`): sjekker om saker som mangler, finnes i Opoint.

### 3.4 Tester
- 11 Node-testsett i `medieovervaking/tests/opoint/*.js`. De kjører koden i Node med mocks for Apps Script.
- Kjør alle: `for t in medieovervaking/tests/opoint/*.js; do node $t; done` (alle skal gå grønt).
- Det finnes ingen automatiske tester inne i Apps Script.

## 4. Slik flyttes det (forslag til rekkefølge)
1. **Kode til organisasjonens GitHub.**
   - Opprett et repo under MCTs GitHub-konto (eller annen git-tjeneste) og push grenen dit:
     `git remote add mct <ny-url>` og `git push mct claude/laughing-maxwell-fqc8c4:main`.
   - Koble repoet til Claude Code i Team-kontoen. En ny Code-økt trenger tilgang til repoet.
   - Alternativ uten git: last opp mappen `medieovervaking/` som filer (usikker på hva Team-oppsettet støtter).
2. **Regneark og Apps Script til Workspace.**
   - Lag en kopi av testregnearket i organisasjonens Drive: «Fil → Lag en kopi», logget inn med MCT-kontoen, eller del regnearket med MCT-kontoen og kopier derfra. Kopien får med seg det bundne skriptprosjektet og alle faner (Kilder, Søkeord, Kildeprioritet, Sendte saker, Sendte artikler, Artikkellogg osv.).
   - **Ikke med i kopien:** Script Properties og tidsutløsere. De settes opp på nytt (punkt 3 og 5).
   - Sjekk at filene i Apps Script er identiske med repoet: `OpointKjoring.gs` = `18_OpointKjøring`.
3. **Script Properties** (Prosjektinnstillinger → Skriptegenskaper):
   - `OPOINT_API_KEY`: avklar om nøkkelen følger MCT-avtalen med Opoint.
   - `ANTHROPIC_API_KEY`: MCTs egen nøkkel (Anthropic Console), ikke Claude Team-abonnementet. API-bruk faktureres separat.
   - `AI_MODEL`: loggene viser `claude-sonnet-5-5`. Sjekk at `AI_PRISER` i `09_AITest.gs` har modellen hvis den byttes.
   - `TEST_EPOST`: testmottaker i MCT-domenet.
4. **Tillatelser:** første kjøring i den nye kontoen ber om godkjenning av regneark, Gmail (sende og søke), Drive, eksterne kall (UrlFetch) og utløsere. I Workspace kan administratoren ha sperret ikke-verifiserte skript eller eksterne kall. Avklar med IT (usikker på MCTs innstillinger).
5. **Utløsere:**
   - Stopp den daglige testen i den private kopien med `avbrytDagligFellesTest()` når den nye er på plass, så det ikke går to utsendelser samtidig.
   - Kjør `planleggDagligFellesTest()` i den nye kopien, etter å ha justert `DAGLIG_FRA`/`DAGLIG_TIL` i `FellesTest.gs`.
6. **Originalen (produksjon):** skal den også flyttes, kopieres produksjonsregnearket på samme måte. Sett Script Properties og produksjonsutløseren opp på nytt, og stopp den gamle utløseren i den private kontoen.
7. **Dokumentasjon:** kopier «Overlevering Opoint-test 2026-11-20.md» og denne filen til organisasjonens Drive. Begge ligger også i repoet (denne filen som `medieovervaking/OVERFORING_TIL_MCT.md`).

## 5. Ting som endrer seg ved bytte av konto (sjekk før første kjøring)
- **Gmail-søk:** backfill og ettersending (`opoint_ft_finnSendtEpost`) leter i **sendt-mappen** til kontoen som kjører skriptet. Etter flyttingen finnes ikke de gamle originale e-postene der, så backfill av gamle datoer bruker bare fanene «Sendte artikler»/«Artikkellogg», eller henter RSS på nytt. Den daglige kjøringen påvirkes ikke.
- **Avsender:** e-postene sendes fra kontoen som eier utløseren. Kvoter for e-post og UrlFetch er normalt høyere i Workspace enn i privat Gmail (usikker på MCTs grenser).
- **Drive:** HTML-kopier av e-postene legges i Drive-roten til den nye kontoen.
- **Historikk:** fanene «Sendte saker» og «Sendte artikler» følger med kopien, så Oppfølging fortsetter. Kopieres regnearket etter siste daglige kjøring, er historikken komplett.
- **Mottakerliste:** fanen «Mottakere» brukes bare av originalen. Testkoden sender kun til `TEST_EPOST`.

## 6. Åpne punkter (viktigst først)
1. **«Ellers i bransjen» kuttes:** grensen på 900 tokens er for lav når det er flere enn 5 middels-saker. I backfill D manglet seksjonen 17. nov. og hadde bare 1 setning 19. nov. Foreslått grense: 1500, med 3000 ved nytt forsøk.
2. **Andre KI-svar som kuttes:** relevans (8 saker per kall), «Hva er nytt?» (200 tokens), kontroll-lesing (1500) og «andre språk» (140).
3. **Kalibrering av Oppfølging:** nesten alle «Oppdatering»-kandidater ble undertrykt i C/D. Enkelte toppsaker ble skjult («NGOs urge», 18. nov.).
4. **Kontroll-lesingen** fjerner noen setninger for lett (Everllence/Brønnbåt Nord).
5. **Dekningshull i Opoint-indeksen:** bl.a. Sea1 Citrine, Bilbao OPS, Illinois-ferge, InfluenceMap, BIMCO, LR «Fuel for Thought». Et forslag til ferjesøk (`header:hybrid AND (ferry OR ferries OR vessel* OR ship)`) er testet, men ikke lagt inn.
6. **Kategorier:** Apps Script-kort og Opoint-kort kan få to ulike overskrifter for samme tema («Energi og fremdrift» / «Energi og framdrift») (usikker).
7. **Innstillinger som må avgjøres før produksjon:**
   - `VIS_OPPRINNELSE` ([AS]/[OP]) er en testvisning.
   - `NORSK_HOVEDTEKST` (av).
   - `ARKIV_URL` (tom).
   - Hvem som skal være mottakere.
8. **Kostnad:** ca. 0,30–0,37 USD i KI per daglig kjøring, ca. 9–11 USD i måneden, i tillegg til Opoint-abonnementet (usikker).

## 7. Første steg i den nye Code-økten
1. Åpne repoet. Les denne filen, så «Overlevering Opoint-test 2026-11-20.md». Den har:
   - funksjonskart over alle funksjoner,
   - alle konstanter,
   - alle KI-prompter ordrett,
   - de 35 Opoint-søkene,
   - forretningsreglene,
   - målinger,
   - kjente svakheter og gotchas.
2. Kjør Node-testene (punkt 3.4) og bekreft at alle går grønt.
3. Bekreft at koden i Apps Script-prosjektet i den nye kontoen er lik repoet.
4. Kjør `opoint_ft_sikkerhet()` i den nye kopien. Den logger hvilke utløsere som finnes og om nøklene er satt, uten å vise verdiene.
5. Gjør én testkjøring med `kjorFellesTest('<start>', '<slutt>')` på et kjent vindu før daglige utløsere settes opp.
6. Ta deretter åpne punkter fra seksjon 6. Hver endring testes med Node-testene og én kjøring på et kjent vindu.

**Arbeidsregler fra den private fasen** (anbefales videreført):
- Alle test-e-poster går bare til `TEST_EPOST`.
- Originalen endres ikke uten eget vedtak.
- API-nøkler står aldri i kode, logg, ark eller e-post.
- Opoint skal aldri kunne stoppe utsendingen.
