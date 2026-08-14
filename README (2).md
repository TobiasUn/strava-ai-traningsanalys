# AI-driven träningsanalys via Strava och MCP

Ett återanvändbart AI-workflow för månatlig analys av egen träningsdata, byggt som projekt i kursen **AI for students in higher education (D0048E)** vid Luleå tekniska universitet.

**Författare:** Tobias Undeland
**Mål för workflowet:** styra träning mot sub-3:15 maraton (Lissabon, oktober 2027)

---

## Vad projektet gör

Workflowet kopplar en språkmodell till Strava via MCP så att modellen hämtar träningsdata själv, och kör den genom en parametriserad promptmall som producerar en strukturerad månadsanalys: sammanfattning, trend, status mot målet, flaskhalsar, planjustering och viktigaste åtgärd.

Poängen är återanvändbarheten. Mallen byggs en gång och körs sedan varje månad på under en minut, mot uppskattningsvis 45–60 minuter för motsvarande manuell analys.

## Filer

| Fil | Innehåll |
|---|---|
| `promptmall_traningsanalys.md` | **Artefakten.** Den parametriserade promptmallen, connected-version med copy-paste som fallback |
| `baseline_analys_maraton_sub315.md` | Nulägesanalys och periodiserad plan, referenspunkt ("before"-mått) |
| `analys_2026-08.md` | Första skarpa körningen av mallen, med riktig Strava-data |
| `processlogg.md` | Prompts, verktyg, källor, valideringsnoteringar och tidsåtgång |
| `projektproposal.md` / `.tex` | 2-sidig projektproposal |
| `slutrapport_reflektion.md` / `.tex` | 2-sidig reflekterande slutrapport med ILO-koppling |
| `videomanus.md` | Manus till videopresentationen |

## Så kör du workflowet

1. Öppna en chatt med Strava anslutet som connector (MCP). Kopplingen måste aktiveras per session.
2. Öppna `promptmall_traningsanalys.md` och fyll i sektion A med mål, nyckelvärden och begränsningar. Detta görs en gång.
3. Klistra in prompten. Modellen hämtar själv den senaste periodens aktiviteter.
4. Spara svaret som `analys_ÅÅÅÅ-MM.md`. Över tid bygger detta en jämförbar tidsserie.

Saknar du MCP-kopplingen finns en fallback-sektion i mallen där data klistras in manuellt.

## Reproducerbarhet

Mallen är parametriserad, så den fungerar för valfri löpare och valfritt mål genom att fälten inom `{{ }}` byts ut. Kör samma modell varje månad för jämförbara resultat. All data i exemplen kommer från författarens eget Strava-konto.

## Kvalitetsåtgärder mot hallucination

Prompten instruerar uttryckligen modellen att inte gissa och att flagga när underlaget är för tunt. Detta validerades i den första skarpa körningen, där modellen avstod från att uppskatta maratonkapacitet eftersom underlaget bara bestod av tre löppass. Se `analys_2026-08.md`, avsnitt 3.

En känd felkälla dokumenteras i `processlogg.md`: verktygsuttag som inte täcker rätt tidsintervall ger en korrekt formulerad men felaktig analys. Kontrollera alltid att hämtad period stämmer.

## Källor

- Russell, S. J., & Norvig, P. (2010). *Artificial Intelligence: A Modern Approach* (3rd ed.). Pearson.
- Riegel, P. S. (1981). Athletic Records and Human Endurance. *American Scientist*, 69(3), 285–290.
- Vickers, A. J., & Vertosick, E. A. (2016). An empirical study of race times in recreational endurance runners. *BMC Sports Science, Medicine and Rehabilitation*, 8:26.
- Seiler, S., & Kjerland, G. Ø. (2006). Quantifying training intensity distribution in elite endurance athletes. *Scandinavian Journal of Medicine & Science in Sports*, 16(1), 49–56.

## AI-användning

Projektet är byggt med hjälp av en språkmodell, vilket är hela poängen med workflowet. Processloggen redovisar transparent vilka prompts som användes, vilka verktyg som anropades, vad som gick fel och hur lång tid varje moment tog.
