# Projektproposal: AI-driven träningsanalys som studieworkflow

**Kurs:** AI for students in higher education (D0048E)
**Författare:** Tobias Undeland
**Datum:** augusti 2026
**Workflow:** månatlig analys av egen träningsdata med språkmodell och verktygskoppling, för styrning mot ett maratonmål (sub-3:15, Lissabon okt 2027)

---

## Problembeskrivning

En ambitiös motionslöpare samlar snabbt på sig stora mängder träningsdata. Varje pass loggas i Strava med distans, tid, tempo, puls och mer. Problemet är inte brist på data utan brist på tolkning. För att omvandla ett halvårs aktiviteter till ett beslut om hur nästa månad ska tränas krävs att man summerar veckovolym, bedömer intensitetsfördelning, uppskattar nuvarande kapacitet, identifierar mönster och väger in yttre faktorer som parallella idrotter och skaderisk. Gör man det för hand är det tidskrävande och lätt att slarva med, och de flesta hoppar därför över steget och tränar på känsla.

I mitt fall finns en konkret komplikation som gör den manuella analysen ännu svårare: jag spelar innebandy på div 2-nivå (sep–april), vilket lägger tre högintensiva pass i veckan ovanpå löpningen och konkurrerar om återhämtningen. Säsongen krockar dessutom med det mest belastande maratonblocket. Att manuellt balansera dessa scheman mot varandra månad för månad är precis den typ av återkommande, regelstyrd analys som lämpar sig för automatisering.

Frågan projektet undersöker: kan ett AI-workflow göra den här analysen snabbare och mer konsekvent än manuellt arbete, utan att kvaliteten sjunker eller att modellen hittar på slutsatser?

## Vad som är nytt för mig

Till skillnad från mitt tidigare arbete med regelbaserade agenter och mockdata är tre saker genuint nya här: att koppla en språkmodell till en live extern datakälla via MCP och låta den hämta data själv, att bygga ett återkommande och parametriserat workflow tänkt att köras om varje månad i stället för en engångsartefakt, och att applicera AI på personlig dataanalys med kvantitativa prestationsmodeller. Nyhetsvärdet ligger alltså i den verktygskopplade datapipelinen och det återanvändbara flödet, inte i AI-användning i allmänhet.

## För- och nackdelar med AI för uppgiften

**Fördelar.** En språkmodell kan på sekunder läsa in strukturerad aktivitetsdata, tillämpa etablerade formler (t.ex. prestationsprediktion) och producera en läsbar analys med konkreta rekommendationer. Kopplad till Strava via ett verktyg (MCP) kan den dessutom hämta datan själv, vilket tar bort manuell export och minskar handhavandefel. Eftersom prompten är återanvändbar blir varje efterföljande månadsanalys nästan gratis i tid. Modellen är också konsekvent: den glömmer inte att väga in innebandybelastningen, vilket en trött människa lätt gör.

**Nackdelar och risker.** Den allvarligaste risken är hallucination, att modellen fyller i troliga men påhittade värden om underlaget är tunt. En andra risk är att verktygsuttaget hämtar fel tidsintervall, vilket ger en korrekt formulerad men felaktig analys (detta inträffade faktiskt tidigt i projektet, se processloggen). En tredje är övertro: prediktionsformler som Riegel är kalibrerade på elitdata och överskattar systematiskt hur snabbt motionärer klarar maratondistansen (Vickers & Vertosick, 2016), så AI:ns siffror måste läsas som riktvärden, inte sanning. Slutligen är träningsdata personlig, vilket kräver eftertanke kring vilken data som delas med vilken tjänst.

## Föreslagen lösning

Lösningen är ett lättviktigt workflow i tre delar, med minimal kod och tyngdpunkt på promptdesign:

1. **Baseline-analys.** En engångs-sammanställning av hela träningshistoriken som fastställer nuläge, mönster, flaskhalsar och en periodiserad plan mot målet. Denna fungerar som referenspunkt och som "before"-mått.

2. **Återanvändbar promptmall.** En parametriserad prompt som varje månad hämtar den senaste periodens data direkt från Strava och producerar en fast analysstruktur: månadssammanfattning, trend mot föregående månad, status mot målet, flaskhalsar, planjustering och en viktigaste åtgärd. Mallen instruerar uttryckligen modellen att inte gissa och att flagga orimlig data.

3. **Analyslogg.** Varje månads svar sparas, vilket bygger en tidsserie som gör utvecklingen mätbar och utgör bevis på effekt.

Konceptuellt kan workflowet beskrivas med kursbokens ramverk för rationella agenter. Russell och Norvig definierar en rationell agent som en som för varje möjlig perceptsekvens väljer den handling som förväntas maximera dess prestationsmått, givet det agenten uppfattar och känner till (Russell & Norvig, 2010, kap. 2). I mitt fall är prestationsmåttet framsteg mot sub-3:15, perceptionen är den träningsdata som hämtas från Strava, och handlingen är den rekommenderade planjusteringen. En viktig avgränsning är dock att detta inte är en autonom agent: människan står kvar i loopen och ansvarar för att validera datan innan rekommendationen används, vilket visade sig nödvändigt (se processloggen). Uppgiftsmiljön är dessutom, med bokens vokabulär, endast delvis observerbar och dynamisk, eftersom sömn, stress och form aldrig fångas helt i datan.

Träningslogiken vilar på etablerad forskning. Nuvarande kapacitet och gapet till målet uppskattas via Riegels prestationsformel (Riegel, 1981), med Vickers och Vertosicks korrigering i åtanke för att inte överskatta. Planens intensitetsfördelning följer principen om polariserad träning, där merparten av volymen läggs på låg intensitet och en mindre andel på hög, vilket visat sig effektivt för uthållighetsidrottare (Seiler & Kjerland, 2006). Just den principen motiverar också min hantering av innebandyn: eftersom två högintensiva pass i veckan räcker för att driva anpassning, kan innebandyn under säsong få stå för intensiteten medan löpningen hålls lätt, i stället för att stapla hård träning på hård träning.

## Källor

1. Russell, S. J., & Norvig, P. (2010). *Artificial Intelligence: A Modern Approach* (3rd ed.). Pearson. (Kap. 2, Intelligent Agents.)
2. Riegel, P. S. (1981). Athletic Records and Human Endurance. *American Scientist*, 69(3), 285–290.
3. Vickers, A. J., & Vertosick, E. A. (2016). An empirical study of race times in recreational endurance runners. *BMC Sports Science, Medicine and Rehabilitation*, 8:26.
4. Seiler, S., & Kjerland, G. Ø. (2006). Quantifying training intensity distribution in elite endurance athletes: is there evidence for an "optimal" distribution? *Scandinavian Journal of Medicine & Science in Sports*, 16(1), 49–56.

## Planering

| Steg | Aktivitet | Uppskattad tid |
|---|---|---|
| 1 | Aktivera Strava-koppling, hämta och kontrollera data | 0,5 h |
| 2 | Bygga baseline-analys | 1 h |
| 3 | Designa och testa promptmall (v1 copy-paste, v2 connected) | 1,5 h |
| 4 | Skriva processlogg med valideringsnoteringar | 1 h |
| 5 | Köra första skarpa månadsanalysen som validering | 0,5 h |
| 6 | Spela in videopresentation med demo | 1,5 h |
| 7 | Skriva reflekterande slutrapport | 1,5 h |
| | **Summa** | **ca 7,5 h** |

Validering sker genom att jämföra AI:ns kapacitetsuppskattning mot mina faktiska tävlingsresultat, samt genom att köra samma prompt två gånger och kontrollera att slutsatserna är stabila. Effekten mäts som tid sparad mot manuell analys och som stabiliteten i månadsuppföljningen över tid.
