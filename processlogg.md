# Processlogg: AI-driven träningsanalys

*Dokumentation av arbetsprocessen för kursprojektet. Loggen redovisar vilka prompts som användes, vilka verktyg och datakällor som utnyttjades, valideringsnoteringar samt tidsåtgång per moment. Syftet är transparens (integrity) och att någon annan ska kunna följa och återskapa workflowet (reproducibility).*

**Projekt:** AI-workflow för månatlig maratonträningsanalys
**Mål för workflowet:** analysera egen Strava-data och styra träning mot sub-3:15 maraton (Lissabon, okt 2027)
**Datum för sessionen:** augusti 2026

---

## Verktyg och versioner

| Verktyg | Roll i projektet | Not |
|---|---|---|
| Claude (Anthropic, via chattgränssnitt) | Analys, promptdesign, dokumentgenerering | Modellval hålls konstant mellan månadskörningar för jämförbarhet |
| Strava MCP-connector | Hämtar aktivitetsdata direkt (list_activities, get_athlete_profile, get_athlete_zones) | Kräver att kopplingen är aktiv i chatten |
| Webbsökning | Verifiera tävlingsdatum för Lissabon Marathon | Källkontroll, se nedan |
| Markdown | Format för baseline, promptmall och denna logg | Enkelt att versionshantera |

## Datakällor

All träningsdata kommer från mitt eget Strava-konto, hämtad live via MCP-kopplingen under sessionen. Ingen data är påhittad eller manuellt uppskattad utan att det anges. Tävlingsdatum för Lissabon verifierades via webbsökning i stället för att gissas.

---

## Kronologisk logg

### Moment 1: Val av projekt och avgränsning
**Tid: ca 15 min**
Utgick från kravet att workflowet ska vara nytt för mig och relevant för en engineering- eller dataworkflow. Efter att ha vägt flera alternativ (multiagentsimulering, litteratur-RAG, e-postassistent, reseplanering) valdes träningsanalys av egen löpdata, eftersom det ger personlig nytta, tydlig databehandling och mätbar effekt. Avgränsades till minimal kod och fokus på promptdesign plus verktygskoppling.

### Moment 2: Aktivering och första datauttag från Strava
**Tid: ca 10 min**
Strava-kopplingen aktiverades i chatten. Prompt i klartext: *"hämta min profil och senaste löppass"*. AI:n körde `get_athlete_profile`, `list_activities` och `get_athlete_zones`. Första uttaget gav aktiviteter för hösten 2025 samt från juni 2026 och framåt.

### Moment 3: Valideringsnotering och datakorrigering
**Tid: ca 5 min**
Vid genomgången drogs först slutsatsen att jag var en löpare i uppstartsfas efter uppehåll. Detta visade sig vara fel: mina datumintervall i de första uttagen täckte inte januari till maj 2026. När jag nämnde mitt maraton i våras hämtades det saknade intervallet (`range_start 2026-01-01`, `range_end 2026-06-04`), vilket avslöjade en full maratonuppbyggnad, Vasaloppet 90 km, och maratonet 10 maj på 3:33:30. **Lärdom: verktygsuttag måste täcka rätt tidsintervall, annars blir analysen felaktig. En AI-slutsats är aldrig bättre än datainhämtningen bakom den.** Denna korrigering är medvetet dokumenterad som exempel på nödvändig mänsklig validering.

### Moment 4: Målformulering och inhämtning av tävlingsfakta
**Tid: ca 10 min**
Mål sattes till sub-3:15 (snittempo 4:37/km) med sub-3:20 som fallback. Tidshorisont hösten 2027, Lissabon som exempeltävling. Webbsökning användes för att verifiera att Lissabon Marathon går i mitten av oktober, i stället för att anta datumet.

### Moment 5: Baseline-analys
**Tid: ca 20 min (AI-assisterat)**
AI:n sammanställde en nulägesanalys utifrån hela dataunderlaget: nyckelprestationer, mönster (stor vinterbas via skidor, volymdipp på sommaren), flaskhalsar (kramp/durabilitet, volymkontinuitet) och en periodiserad plan aug 2026 till okt 2027. En central begränsning, innebandy på div 2-nivå (sep–april), vägdes in eftersom säsongen krockar med maratonblocket. Resultat sparat som `baseline_analys_maraton_sub315.md`.

### Moment 6: Promptmall version 1 (copy-paste)
**Tid: ca 15 min**
En parametriserad promptmall skapades där användaren klistrar in månadens rådata. Innehöll atletprofil, datasektion och en fast outputstruktur i sex delar, plus en instruktion att inte hitta på siffror.

### Moment 7: Promptmall version 2 (connected)
**Tid: ca 10 min**
Mallen skrevs om så att AI:n hämtar datan direkt via Strava-kopplingen i stället för manuell inklistring. Copy-paste behölls som fallback. Motivering: mindre risk för handhavandefel och ett renare, mer automatiserat workflow. Resultat sparat som `promptmall_traningsanalys.md`.

---

## Valideringsnoteringar (sammanfattning)

Datakorrigeringen i moment 3 är den viktigaste: den visar att verktygsbaserad datainhämtning kräver kontroll av att rätt period täcks. Promptmallen innehåller därför en uttrycklig instruktion om att flagga orimlig eller saknad data i stället för att gissa. Tävlingsdatum verifierades mot webben. Alla kvantitativa påståenden i baseline kan spåras till konkreta aktiviteter i Strava.

## Tidsåtgång och effekt (impact)

| Moment | Tid med AI |
|---|---|
| Projektval och avgränsning | 15 min |
| Datauttag Strava | 10 min |
| Validering och korrigering | 5 min |
| Mål och tävlingsfakta | 10 min |
| Baseline-analys | 20 min |
| Promptmall v1 + v2 | 25 min |
| **Summa** | **ca 85 min** |

**Jämförelse manuellt:** att för hand gå igenom ett halvårs aktiviteter, summera veckovolym, uppskatta maratonkapacitet via VDOT/Riegel, identifiera mönster och skriva ihop en periodiserad plan tar uppskattningsvis 3 till 4 timmar, och den återkommande månadsanalysen tar cirka 45 till 60 min manuellt mot någon minut med den färdiga prompten. Den största vinsten ligger alltså i återanvändningen: mallen är byggd en gång och sparar tid varje månad framåt.

## Filer som producerades

- `baseline_analys_maraton_sub315.md` (nulägesanalys och plan, "before"-underlag)
- `promptmall_traningsanalys.md` (återanvändbar artefakt, connected-version med fallback)
- `processlogg.md` (detta dokument)
