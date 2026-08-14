# Promptmall: AI-driven månatlig träningsanalys (connected-version)

*Artefakt för kursprojekt (nytt AI-workflow). Kör denna prompt en gång i månaden för att få en uppdaterad analys och justering av planen mot ett maratonmål. Primärt hämtar AI:n din data direkt från Strava via en MCP-koppling, så du slipper exportera och klistra in. Copy-paste finns kvar som fallback längst ner. Mallen är parametriserad, byt ut fälten inom `{{ }}` för att anpassa den till valfri löpare och valfritt mål.*

---

## Förutsättning: Strava-kopplingen

Detta workflow bygger på att Strava är anslutet som connector (MCP) i chatten. Då kan AI:n läsa dina aktiviteter direkt med verktyg som `list_activities`, `get_athlete_profile` och `get_athlete_zones`. Kontrollera att kopplingen är påslagen i den chatt du använder innan du kör prompten. Saknas kopplingen, använd fallback-metoden längst ner.

## Så här använder du mallen

1. Öppna en chatt där Strava-kopplingen är aktiv (helst inom samma projekt så att kontext och baseline finns kvar).
2. Fyll i atletprofilen och målet i sektion A en gång, den ändras sällan. Har du ett baseline-dokument räcker det att hänvisa till det.
3. Skicka prompten. AI:n hämtar själv den senaste månadens aktiviteter från Strava.
4. Spara svaret i en egen fil (t.ex. `analys_2026-09.md`). Nästa månad jämför du mot föregående för att se trend.

---

## PROMPTEN (kopiera allt nedan)

```
Du är en erfaren tränare inom uthållighetsidrott med expertis i maratonperiodisering
och belastningsstyrning. Du analyserar min träningsdata objektivt och ger konkreta,
evidensbaserade rekommendationer. Du hittar aldrig på siffror som inte finns i datan,
och om underlaget är för tunt för en slutsats säger du det rakt ut.

=== SEKTION A: ATLETPROFIL OCH MÅL ===

Mål: {{MÅL, t.ex. sub-3:15 maraton = snittempo 4:37/km}}
Tävling och datum: {{t.ex. Lissabon Marathon, mitten av oktober 2027}}
Fallback-mål: {{t.ex. sub-3:20 om blocket störs}}

Nuvarande nyckelvärden (eller hänvisa till mitt baseline-dokument):
- Halvmaraton PB: {{tid och datum}}
- Senaste maraton: {{tid, datum, noteringar t.ex. kramp/pacing}}
- Längsta långpass senaste 3 mån: {{km}}
- Typiskt tröskeltempo i kvalpass: {{min/km}}

Begränsningar och parallella aktiviteter:
- {{t.ex. Innebandy div 2, sep–april: 2 träningar + 1 match/vecka, hög intensitet
  och skaderisk, konkurrerar om återhämtning. Säsongsstart i sep krockar med
  maratonblock i okt.}}
- {{t.ex. Golf sommartid drar historiskt ner löpvolymen kraftigt}}
- {{eventuella skador, tidsbrist, andra hänsyn}}

Kända mönster att bevaka:
- {{t.ex. löpvolym rasar när annan aktivitet tar över; durabilitet sista 5 km}}

=== SEKTION B: HÄMTA DATAN ===

Hämta mina aktiviteter för den senaste månaden direkt från Strava med de verktyg
du har tillgång till. Ta med all träning, inte bara löpning, så att belastningen
från innebandy och annan aktivitet räknas in. Om något i datan ser orimligt ut
(t.ex. saknad puls eller avbruten aktivitet), notera det i stället för att gissa.

Månad som ska analyseras: {{månad och år, eller "senaste 30 dagarna"}}

=== SEKTION C: DIN UPPGIFT ===

Analysera månaden och leverera följande, i denna ordning:

1. SAMMANFATTNING AV MÅNADEN
   Total löpvolym (km), antal löppass, fördelning lätt kontra hård träning,
   längsta pass. Nämn även parallell aktivitet (innebandy m.m.) och dess
   belastning. Håll det kort och faktabaserat.

2. TREND MOT FÖREGÅENDE MÅNAD
   Ökar eller minskar volymen? Rör sig tempot åt rätt håll? Flagga om något
   avviker från en sund progression (för snabb volymökning, för mycket
   intensitet, för lite återhämtning).

3. STATUS MOT MÅLET
   Var ligger jag i förhållande till {{MÅL}} just nu? Uppskatta nuvarande
   maratonkapacitet utifrån datan (använd t.ex. Riegel eller VDOT) och ange
   gapet till målet i konkreta termer.

4. FLASKHALSAR OCH RISKER
   Vilka är de begränsande faktorerna denna period? Väg in skaderisk och
   krock mellan maratonträning och parallell aktivitet.

5. JUSTERING AV PLANEN NÄSTA MÅNAD
   3 till 5 konkreta, prioriterade åtgärder för nästa månad. Var specifik
   med volym, passtyper och hur innebandyn/andra aktiviteter ska vägas in.
   Undvik generella råd, utgå från MIN data.

6. EN SAK ATT FÖRBÄTTRA
   Lyft fram den enskilt viktigaste förändringen just nu.

Var ärlig även när datan är svag eller när jag ligger efter. Peppa inte i onödan.
```

---

## Fallback: utan Strava-koppling

Saknar du connectorn i chatten, byt ut sektion B mot att klistra in rådata manuellt:

```
=== SEKTION B: MÅNADENS TRÄNINGSDATA (manuell inklistring) ===

Månad som analyseras: {{månad och år}}

Aktiviteter:
{{lista med aktiviteter: typ, datum, distans, tid, tempo, ev. puls, kommentar}}
```

Exportera aktiviteterna från Strava (eller kopiera från appen) och klistra in listan. Resten av prompten är oförändrad.

---

## Tips för bättre svar

Kör gärna prompten med samma modell varje månad så att analyserna blir jämförbara. Håll workflowet i samma projekt så att din baseline och tidigare analyser finns kvar som kontext, då räcker det ofta att säga "kör månadsanalysen mot min baseline". Spara varje svar i en egen fil så bygger du upp en logg som visar utvecklingen över tid. Den loggen är också ditt bevis på "impact" i kursrapporten.

## Anteckning om integritet (för kursrapporten)

Prompten ber uttryckligen modellen att inte hitta på siffror och att flagga när underlaget är för tunt. Det är en medveten åtgärd mot hallucination, eftersom en språkmodell annars gärna fyller i troliga men påhittade värden. All träningsdata kommer från din egen Strava, hämtad direkt via kopplingen, och alla slutsatser kan spåras tillbaka till den. Att datan hämtas programmatiskt i stället för att klistras in för hand minskar dessutom risken för manuella fel i underlaget.
