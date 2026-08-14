# Reflekterande slutrapport: AI-driven träningsanalys

**Kurs:** AI for students in higher education (D0048E)
**Författare:** Tobias Undeland
**Datum:** augusti 2026

---

## Del 1: Reflektion över projektet

### Vad som fungerade

Det starkaste i projektet blev kopplingen mellan språkmodellen och en extern datakälla. Genom att ansluta Strava som verktyg (MCP) kunde AI:n hämta min faktiska träningshistorik själv, i stället för att jag skulle exportera filer eller klistra in siffror för hand. Det förändrade karaktären på arbetet: AI:n gick från att vara en textgenerator till att bli en komponent i ett litet dataflöde. När datan väl var hämtad producerade modellen en sammanhängande nulägesanalys med kvantitativa uppskattningar och en periodiserad plan som faktiskt vägde in mina parallella idrotter.

Promptdesignen fungerade också bra. Genom att ge modellen en fast outputstruktur i sex delar och uttryckligen be den att inte gissa blev svaren konsekventa och användbara. Att göra mallen parametriserad gjorde den återanvändbar för framtida månader och för andra löpare med andra mål.

### Vad som inte fungerade

Det tydligaste misslyckandet var lärorikt. Tidigt drog AI:n slutsatsen att jag var en löpare i uppstartsfas efter ett långt uppehåll. Det stämde inte alls, jag hade sprungit ett maraton några månader tidigare. Felet berodde på att verktygsuttaget inte täckte rätt tidsintervall, så vårens data saknades helt. Analysen var alltså korrekt formulerad men byggd på ofullständigt underlag. Det bekräftade en viktig insikt: en AI-slutsats är aldrig bättre än datainhämtningen bakom den, och det är mitt ansvar som användare att kontrollera att underlaget är komplett innan jag litar på resultatet.

### Tid sparad

Att bygga hela workflowet tog ungefär 85 minuter i den första sessionen. Att göra motsvarande baseline-analys för hand, alltså gå igenom ett halvårs aktiviteter, summera veckovolym, uppskatta kapacitet via prestationsformler och skriva ihop en plan, uppskattar jag till 3 till 4 timmar. Den större vinsten ligger dock i återanvändningen. Den månatliga uppföljningen tar nu ungefär en minut att köra mot uppskattningsvis 45 till 60 minuter manuellt, och den tidsvinsten återkommer varje månad fram till loppet.

### Risker

Tre risker blev tydliga. Den första är hallucination, att modellen fyller i troliga men påhittade värden när datan är tunn. Jag hanterade den med en uttrycklig instruktion i prompten om att flagga hellre än att gissa. Den andra är felaktig datainhämtning, vilket jag såg konkret och nu kontrollerar aktivt. Den tredje är övertro på modeller: prestationsformler som Riegel är kalibrerade på elitdata och överskattar systematiskt hur snabbt en motionär klarar maraton, så AI:ns siffror måste läsas som riktvärden. Utöver detta finns integritetsaspekten att personlig träningsdata delas med en tjänst, vilket kräver medvetenhet om vad som lämnas ut.

### Nästa steg

Workflowet är inte en engångsartefakt utan något jag faktiskt tänker använda. Planen är att köra månadsanalysen kontinuerligt fram till Lissabon Marathon i oktober 2027 och justera träningen efter den. Nästa förbättring vore att spara varje månads svar strukturerat så att AI:n kan jämföra mot flera tidigare månader och peka på längre trender, inte bara mot närmast föregående.

## Del 2: Reflektion mot kursens lärandemål

Projektet flyttade min förståelse på flera av kursens intended learning outcomes.

När det gäller att **använda AI-verktyg för att automatisera och höja kvaliteten på eget arbete** (ILO 4) gav projektet mig en konkret erfarenhet jag inte hade sedan tidigare. Jag hade använt AI för att generera text och kod, men att koppla en modell till ett externt verktyg och bygga ett återkommande flöde var nytt. Det gav mig en mer praktisk bild av vad "att använda AI" faktiskt kan betyda när det går bortom en enskild fråga och blir en del av en process.

Min medvetenhet om **risker och möjligheter med generativ AI** (ILO 2) skärptes framför allt av datafelet. Att se med egna ögon hur en självsäkert formulerad analys kunde vila på ofullständig data gjorde risken konkret på ett sätt som ingen lärobokstext hade gjort. Jag förstår nu bättre varför mänsklig validering inte är en formalitet utan en nödvändig del av flödet.

Projektet knöt också an till **medvetenhet om forskning och grundläggande begrepp** (ILO 3 och ILO 0). Genom att grunda planen i publicerade källor, Riegels prestationsformel, Vickers och Vertosicks empiriska korrigering av den, och Seilers forskning om polariserad träningsintensitet, fick jag öva på att koppla vetenskaplig litteratur till ett praktiskt beslut och att förhålla mig kritisk till en modells begränsningar. Att sätta workflowet i relation till kurslitteraturen gav dessutom en aha-upplevelse: min månatliga analys kan beskrivas med Russell och Norvigs ramverk för rationella agenter, alltså en agent som väljer den handling som förväntas maximera ett prestationsmått givet vad den uppfattar (Russell & Norvig, 2010, kap. 2). Samtidigt blev begränsningen tydlig, mitt flöde är inte en autonom agent utan har en människa kvar i loopen som validerar underlaget, och miljön är bara delvis observerbar. Att kunna placera ett eget praktiskt projekt i bokens teoretiska vokabulär var det som fick begreppen att kännas konkreta snarare än abstrakta.

Slutligen berörde projektet **etiska och praktiska överväganden** (ILO 7) genom frågan om vilken personlig data som delas och genom kravet på transparent redovisning av AI:ns roll, vilket jag dokumenterade i processloggen.

### Framtidsplaner

På kort sikt fortsätter jag köra workflowet månadsvis mot mitt maratonmål, vilket ger mig en löpande testbädd för att förbättra prompten. På längre sikt ser jag att samma princip, att koppla AI till en datakälla och bygga ett återkommande analysflöde med inbyggd validering, är överförbar till studier och arbete. Den mest värdefulla behållningen är inte den specifika träningsanalysen utan mönstret: att AI blir kraftfullt först när det kopplas till riktig data och kombineras med ett kritiskt öga på underlaget.

## Källor

1. Russell, S. J., & Norvig, P. (2010). *Artificial Intelligence: A Modern Approach* (3rd ed.). Pearson. (Kap. 2, Intelligent Agents.)
2. Riegel, P. S. (1981). Athletic Records and Human Endurance. *American Scientist*, 69(3), 285–290.
3. Vickers, A. J., & Vertosick, E. A. (2016). An empirical study of race times in recreational endurance runners. *BMC Sports Science, Medicine and Rehabilitation*, 8:26.
4. Seiler, S., & Kjerland, G. Ø. (2006). Quantifying training intensity distribution in elite endurance athletes: is there evidence for an "optimal" distribution? *Scandinavian Journal of Medicine & Science in Sports*, 16(1), 49–56.
