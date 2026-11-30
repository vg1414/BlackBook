# Changelog

## 2026-11-30
- Ny: varje session visar sitt kr/p (pågående session, avslutade sessioner, historik och sessionsdetaljer). Saknas värdet i en grupp som annars räknar i kr står det "kr/p saknas"
- Bump: SW-cache till v25

## 2026-11-05
- Ny: session utan namn får dagens datum som namn (t.ex. "5/11"); datumet visas som platshållare i namnfältet
- Ändrat: formprickarna under spelarnamnen har nu samma färgstyrka – äldre sessioner bleknar inte längre
- Bump: SW-cache till v24

## 2026-10-12 (del 3)
- Fix: välkomstguiden ("Välkommen till Black Book") för nya användare dök upp ovanpå splashen – den väntar nu tills splashen har tonat ut
- Bump: SW-cache till v23

## 2026-10-12 (del 2)
- Ny: splashen börjar med en glödande guldorb där guldet virvlar som vätska (WebGL, ny fil `splash-orb.js`). Orben plattas ut till bokens form och boken tonar fram ur guldet
- Borttaget: guldstoftet på splashen (orben ersätter det)
- Ändrat: splashens tempo styrs av en variabel (`--splash-k`, satt till 1.5); splashen visas nu 5 s och kan fortfarande hoppas över med ett tryck
- Bump: SW-cache till v22

## 2026-10-12
- Fix: dubbeltryck på "Starta session" kunde skapa två aktiva sessioner – appen kunde sedan byta till den tomma kopian så att sessionen såg nollställd ut
- Ny: globalt skydd mot dubbeltryck – samma knapp kan inte tryckas igen inom 0,8 s (växlar som +/− och enhet undantas)
- Ny: "Registrera runda" och "Starta session" spärras medan de sparar; finns redan en aktiv session öppnas den i stället för att en ny skapas
- Ändrat: finns flera aktiva sessioner väljer appen den med flest rundor (nyast vid lika) i stället för den första i listan
- Ny: "Radera session"-knapp i sessionsinställningarna
- Bump: SW-cache till v21

## 2026-10-01 (del 4)
- Ändrat: guldlinjen under titeln på splashen är nu rak i stället för vågig
- Bump: SW-cache till v20

## 2026-10-01 (del 3)
- Ny: levande splash – boken landar med en studs och gungar, titeln skrivs fram med en glödande pennspets, en guldlinje dras under, guldstoft stiger i bakgrunden
- Ny: "dagens rad" på splashen – en slumpad handskriven rad som byts varje gång appen öppnas
- Ändrat: splashen visas 2,4 s räknat från sidladdning (förut 1,8 s från init) och kan hoppas över med ett tryck
- Ny: Höjdpunkter för två spelare visar bådas siffror sida vid sida (streak, bästa runda, vunna rundor, snitt per vunnen runda, sessionsvinster, topp och botten)
- Fix: statistikkorten sträcks inte längre ut över hela fönstret på datorskärm (max 560 px, centrerat)
- Bump: SW-cache till v19

## 2026-10-01 (del 2)
- Ny: formkurva i saldolistan – en prick per session för spelarens fem senaste avslutade sessioner (grön = plus, röd = minus, grå = noll), nyast till höger
- Ändrat: Duell på Statistik-sidan visas bara när minst tre spelare har spelat – med två spelare säger den samma sak som övrig statistik
- Bump: SW-cache till v18

## 2026-10-01
- Ny: gruppstatistiken summerar nu all statistik från sessionerna – vunna/förlorade/oavgjorda rundor (med stapel och vinstprocent), bästa streak i rundor, snitt per runda, snitt per vunnen runda, bästa topp och djupaste botten i en enskild session
- Ny: "Höjdpunkter" på Statistik-sidan – gruppens rekord (längsta streak, bästa runda, flest sessionsvinster, flest vunna rundor, högsta topp, djupaste botten) med vem som har rekordet och i vilken session
- Ny: Gruppen-rutorna visar även rundor spelade, total speltid och min/runda
- Ändrat: spelarkorten är uppdelade i Rundor / Saldo / Sessioner; "Högsta runda" för gruppen flyttad till Höjdpunkter
- Bump: SW-cache till v17

## 2026-09-24 (del 2)
- Ny: egen bekräftelseruta i guld/läder (modules/dialog.js) ersätter webbläsarens confirm() – Avsluta, Fortsätt, Radera, Bekräfta/Ångra betalning, Lämna grupp, Ta bort spelare
- Ny: rullande siffror (modules/countup.js) – saldo och totaler på startsidan, totalpanelen i sessionen, statistikkorten räknas upp från 0
- Ny: Duell på Statistik-sidan – välj två spelare och jämför sessionsvinster, resultat ihop, snitt/session och bästa runda
- Design: diagrammen i guld/läder – guldig nollinje, glödande linjer, läder-tooltip
- Bump: SW-cache till v16 (dialog.js och countup.js cachas)

## 2026-09-24
- Design: ny visuell uppfräschning "svart läderbok med guldpressning" (ny fil refresh.css) – läderstruktur, guldfolie-skimmer på knappar och rubriker, sydda guldsömmar, flytande guldstoft i lobbyn
- Design: ledaren i saldolistan får guldkant, krona och glans; mjukare grönt/rött; avatarer som präglade mynt
- Design: flytande bottenmeny med SVG-ikoner (ersätter emojis), SVG-ikoner i headers, FAB som guldmynt
- Design: anteckningsblocket i sessionen är nu en pergamentsida; svävande totalpanel; kompakt "Avsluta"-knapp
- Design: modaler som läderark, gruppkoden visas stort med knappar under
- Typsnitt: Manrope för brödtext (Playfair Display + Caveat kvar)
- Fix: "Fredagspoker"-exempel → "Fredagskväll"; "(Du)" → guldbricka "Du"; odefinierad --positive-färg i historikchips
- Bump: SW-cache till v15, refresh.css cachas

## 2026-06-11
- Fix: appen återgår nu till sessions-skärmen (inte saldo-skärmen) när mobilen vaknar från skärmsläckaren

## 2026-05-28
- Fix: confirmTransaction/unconfirmTransaction är nu idempotenta och atomära – samma betalning kan inte dubbelregistreras (löste bugg där saldo blev fel efter bekräftelse, t.ex. mottagare på -192 kr trots betald skuld)
- Bump: SW-cache till v14 så alla klienter får den fixade firebase.js

## 2026-05-13 (uppdatering 67)
- Ny: Enter i "Ny session"-modalen startar sessionen (fungerar på desktop och Android)
- Ny: poängvärde-fältet visar "Klar" på Android-tangentbordet (enterkeyhint=done)

## 2026-05-13 (uppdatering 66)
- Ny: stats per session visar genomsnittlig vinst per vinnande runda (🏆 ∅ X/vinst)
- Ny: oavgjorda rundor (amount = 0) visas nu som T i gult i W/L-chipen, t.ex. 9W / 5L / 7T
- Fix: landscape-spärr visas inte längre på datorn (nu bara för skärmar under 900px bred)

## 2026-04-30 (uppdatering 65)
- Ny: onboarding visar demo-session (5 steg) med slumpmässiga spelare – registrering, nollsumma, ångra, graf, inställningar
- Fix: tooltip-pil nollställs korrekt i center-läge
- Fix: "skuldboken" → "skuldbok"

## 2026-04-30 (uppdatering 64)
- Fix: onboarding-tooltip mäter nu höjd efter reflow (requestAnimationFrame) så positionering blir korrekt på mobil

## 2026-04-30 (uppdatering 63)
- Fix: onboarding-tooltip mobilanpassad – mäter faktisk höjd, clampar vertikalt, centreras om det inte finns plats

## 2026-04-30 (uppdatering 62)
- Fix: 📈-knappen i stängd session öppnar nu direkt grafen (inte stats-panelen)
- Fix: session-detail-modalen stängs automatiskt när grafmodalen öppnas

## 2026-04-30 (uppdatering 61)
- Ny: Animerad tooltip-rundtur (onboarding) visas första gången man går med i en ny grupp – 8 steg med spotlight, guld-design och Hoppa över-knapp

## 2026-04-29 (uppdatering 60)
- Ny: Antal vunna (W) och förlorade (L) rundor visas per spelare under "Per spelare" i sessionsstats

## 2026-04-29 (uppdatering 59)
- Fix: Bokbilden på lobby-skärmen avskärs inte längre i toppen
- Fix: Glödet runt bokbilden tonar nu ut mjukt istället för att klippas abrupt
- Fix: "Made by: David Hefner" visas nu längst ner vid scroll, inte fast på skärmen

## 2026-04-29 (uppdatering 58)
- UX: Tog bort spade-ikonen (♠) och "Black Book"-titeln från lobby-skärmen – bokbilden räcker

## 2026-04-29 (uppdatering 57)
- Ny: Splash screen med bokbild och "Black Book"-titel visas i ~2 sekunder vid appstart
- Ny: Hero-bild av boken visas ovanför loggan på lobby-skärmen med guld-glow och animation

## 2026-04-26 (uppdatering 56)
- Fix: Sessionens namn förifylls nu korrekt i sessionsinställningar (saknades i lokalt state-cache)
- Fix: Poängvärde förifylls nu korrekt i sessionsinställningar (läste fel fält – pointValue istället för _storedPointValue)
- Fix: Spara i sessionsinställningar sparar nu poängvärdet till rätt fält (_storedPointValue) så toggle-logiken fungerar korrekt

## 2026-04-22 (uppdatering 55)
- Fix: 📈-knapp i stängda sessioners detaljmodal öppnar nu graf för den sessionen
- Fix: scroll i session-detail-modalen fungerar nu korrekt på mobil
- Fix: rundgrupperingsgräns sänkt från 5s → 500ms på alla fyra ställen i koden (förhindrar att snabbt bokförda rundor slås ihop)
- Fix: streak-räkning hoppade ibland över rundor pga 5s-buggen – nu korrekt

## 2026-04-21 (uppdatering 52)
- UX: Topp och Botten visas nu på en egen rad under Streak och Bästa runda i per-spelare-stats

## 2026-04-21 (uppdatering 51)
- Fix: streak inom session nollställs nu bara om spelaren hade negativt resultat (<0) i rundan – breakeven eller plus håller streaken igång

## 2026-04-21 (uppdatering 50)
- UX: 📊-knappen i bottom nav är nu kontextberoende – på session-skärmen öppnas sessionsstatistik (modal-chart), på övriga skärmar öppnas gruppstatistik som vanligt

## 2026-04-21 (uppdatering 49)
- UX: flikarna Stats/Diagram i chart-modalen ersatta med en 📊-knapp längst ner i stats-panelen; klickar man öppnas diagrammet, med "← Stats"-länk för att gå tillbaka

## 2026-04-16 (uppdatering 48)
- Ny funktion: ⌂ och ⚙-knappar visas nu i headern på Historik och Statistik – samma layout som Saldo-fliken

## 2026-04-16 (uppdatering 47)
- Fix: diagram-switchen i statistik-modalen fungerar nu – p/kr-knapp längst ner till höger i modalen

## 2026-04-16 (uppdatering 46)
- Ny funktion: 📈-knappen i statistik placerad på samma rad som "Gruppen" (längst till höger)
- Ny funktion: linjediagram i modal visar netto per session per spelare, med switch för p/kr

## 2026-04-16 (uppdatering 45)
- Boken stängs nu automatiskt när alla transaktioner är bekräftade – alla spelare ser en informationsruta med OK-knapp (ingen funktionell knapp behövs längre)

## 2026-04-16 (uppdatering 44)
- Fix: stängningsdialogen ("Stäng boken") visas nu bara på enheten som bekräftade sista transaktionen – inte hos alla anslutna spelare

## 2026-04-16 (uppdatering 43)
- Fix: saldon återställdes till gamla värden efter stängd bok – recalcTotals räknade med sessioner från innan clearBook; nu filtreras sessioner på clearedAt-tidsstämpel

## 2026-04-16 (uppdatering 42)
- Fix: "Stäng boken"-dialogen visades redan efter en bekräftad transaktion – nu visas den enbart när alla transaktioner är bekräftade

## 2026-04-16 (uppdatering 41)
- Hotfix: återställ transaktionshistorik-funktionalitet (getTransactionHistory, renderTxHistory, handleOpenTxHistory) som felaktigt togs bort i uppdatering 40

## 2026-04-16 (uppdatering 40)
- Hotfix: appen kraschade (kunde inte gå med i grupp) p.g.a. importer av funktioner som inte existerar (getTransactionHistory, renderTxHistory) – borttagna

## 2026-04-16 (uppdatering 39)
- Fix: "Stäng boken"-dialogen visas nu på mobil också när alla transaktioner är bekräftade (race condition med Firebase-lyssnare åtgärdad)

## 2026-04-16 (uppdatering 38)
- Fix: dashboarden startar nu alltid i poäng-läge ("p") på alla enheter – tidigare defaultade den till "kr" om inget var sparat
- Fix: borttagen debug-loggning ([recalc]) i firebase.js

## 2026-04-16 (uppdatering 37)
- Fix: "Alla skulder uppgjorda"-dialogen centreras nu korrekt på skärmen (horisontellt och vertikalt) istället för att hamna nere till vänster

## 2026-04-16 (uppdatering 36)
- Fix: radera-knappen och datum på avslutade sessioner krockade – knappen flyttad inuti headern, nu på samma rad som datum

## 2026-04-16 (uppdatering 35)
- Fix: nya sessioner startar nu alltid i poäng-läge ("p") även om ett poängvärde angetts – kan växlas till "kr" via toggle-knappen
- Feature: radera-knapp på avslutade sessioner på dashboarden (diskret ✕ uppe i högra hörnet)
- Feature: "Radera session"-knapp i session-detail-modalen
- Fix: efter radering räknas totals om och UI uppdateras automatiskt

## 2026-04-15 (uppdatering 34)
- Fix: saldo i kr nollställdes direkt vid bekräftelse av sista transaktionen – "Stäng boken"-knapp visas nu explicit istället för automatisk dialog
- Fix: saldo i kr visade gammalt värde efter stängd bok – använder nu `totals` (nollställs vid clearBook) istället för `history` (permanent)
- Fix: session-detail öppnas nu i poäng-läge som standard istället för kr

## 2026-04-15 (uppdatering 33)
- Fix: Stäng-knappen (✕) i session-detail-modalen försvann när man scrollade – gjord sticky så den alltid syns

## 2026-04-15 (uppdatering 31)
- Feature: "Gruppens totaler" – hopfällbar panel på dashboarden som visar ackumulerat saldo per spelare över alla stängda sessioner
- Feature: Totalen räknas om automatiskt vid sessionsstängning och radering
- Feature: Bootstrap-logik – om `/totals/` saknas i Firebase körs `recalcTotals` automatiskt vid inladdning

## 2026-04-15 (uppdatering 30)
- UX: "Totalt spelade" borttaget från Höjdpunkter i chart-modal (visas redan i meta-raden)
- UX: chart-modal stats-vy komprimerad (sd-body--compact) – mindre text/padding/avatarer men fortfarande läsbart per iOS/Android-standard
- Feature: exakt samma stats som stängd session (Resultat, Höjdpunkter, Per spelare) visas i aktiv sessions diagramknapp

## 2026-04-15 (uppdatering 29)
- Feature: diagramknappens stats-flik visar nu samma innehåll som en stängd session – Resultat, Höjdpunkter (streak, bästa runda, sessionsvinnare), Per spelare
- UX: stats-fliken öppnas som standard (inte diagram), flikordning ändrad till Stats | Diagram

## 2026-04-15 (uppdatering 28)
- Feature: diagram-modalen har nu två flikar – Diagram och Stats
- Stats-fliken visar totalt saldo, topp och botten per spelare för aktiv session

## 2026-04-15 (uppdatering 27)
- Fix: scrollning i session-skärmen fungerar nu på mobil (touch-action: pan-y på scroll-area)
- Fix: scrollning i övriga skärmar (Saldo, Historik, Statistik) fick samma fix
- Fix: scroll-i-scroll i session-detaljmodal borttagen (detail-entries-list begränsade inte längre listan)
- Feature: Statistik visar nu högsta och lägsta löpande saldo per spelare (grön/röd färgkodning)

## 2026-04-15 (uppdatering 25)
- UX: spelarrader komprimerade – padding från 7px→4px, gap från 6px→4px, avatar från 36px→28px, inputhöjd 34px
- UX: touch-yta på +/− behålls (44px via ::after pseudo-element) trots att knappen syns mindre
- UX: spelarnamnets font-size sänkt till 14px för kompaktare rad

## 2026-04-15 (uppdatering 24)
- Fix: trycka − på tom input sparar nu "pending sign" – siffror som skrivs in efteråt blir automatiskt negativa
- UX: negativa belopp visas i rött, positiva i vitt – lättare att se om man råkat ange fel tecken
- Fix: färg och tecken återställs till standard efter att en omgång skickas in

## 2026-04-15 (uppdatering 23)
- Fix: gruppnamn hämtas nu från Firebase och sparas lokalt när man joinar på en ny enhet
- Fix: gruppnamnet visas nu i dashboard-headern (ersätter "Black Book")
- Fix: gruppkoden visas inte längre felaktigt som gruppnamn – gamla grupper utan namn faller tillbaka till "Black Book"
- Fix: CSS-specificitet för amber-gradient på gruppnamn löst – korrekt guld-färg på alla enheter

## 2026-04-15 (uppdatering 22)
- Fix: +/- knapp bredvid varje inmatningsfält så man kan ange minusvärden på iPhone (där tangentbordet saknar minustecken)
- Fix: Summa-raden byter nu enhet (kr/p) direkt när man trycker på växla-knappen

## 2026-04-14 (uppdatering 21)
- Feature: modaler är nu swipebara – dra nedåt för att stänga, modalen följer fingret och glider ut ur botten

## 2026-04-14 (uppdatering 20)
- Feature: gruppnamn – sätts obligatoriskt vid skapandet, visas i mitten i "Dina grupper"-listan (kod till vänster, ditt namn till höger)
- Fix: uppgörelse visar nu alltid kr i alla update-vägar när pointValue är satt

## 2026-04-14 (uppdatering 19)
- Fix: förslag till uppgörelse visar nu alltid kr (inte p) när poängvärde är satt – `onPlayersUpdate` och `onConfirmationsUpdate` skickade inte med `pointValue`

## 2026-04-14 (uppdatering 18)
- Fix: session-sticky-total rensas nu korrekt vid early-return (ingen session / inga entries), förhindrar att spelare från en tidigare session visas i totalsumma-raden

## 2026-04-14 (uppdatering 17)
- UX: kr/p-switchen i sessiondetalj-modalen flyttad till höger på meta-raden (rundor/tid) – långt ifrån stäng-knappen, naturlig plats i flödet

## 2026-04-14 (uppdatering 16)
- Fix: header-avskärning – `height` → `min-height` med korrekt padding-top för safe-area/notch
- UX: ångra-knapp (↩) i marginalen på senaste omgången i anteckningsblocket

## 2026-04-14 (uppdatering 15)
- UX: animationer – screen-transitions, staggerade listor, ripple på knappar, spring-animationer
- UX: lobby – logo faller in med studs, kort glider upp, guld-glöd i bakgrunden
- UX: bottom nav – guld-pill-indikator, aktiv ikon skalas upp
- UX: FAB – pulserar med guld-glöd, gradient
- UX: toast – slide-in med backdrop blur
- UX: modaler – backdrop blur på overlay, rundare hörn
- UX: inputs – guld-glow vid fokus
- UX: header och bottom nav – glassmorphism (blur-bakgrund)
- UX: touch-targets uppgraderade till 44px minimum (Apple HIG)
- Fix: lade till `mobile-web-app-capable` meta-tag för Android PWA
- Fix: raderade oanvända icon-192.png och icon-512.png

## 2026-04-14 (uppdatering 14)
- Fix: stavning "Grupptinställningar" → "Gruppinställningar"
- UX: "Kopiera länk"-knapp även i gruppinställningarna

## 2026-04-14 (uppdatering 13)
- UX: "Kopiera länk"-knapp i sessionsinställningar – kopierar en join-länk med gruppkoden inbakad (?join=KOD)
- UX: deep link-stöd – om man öppnar appen med ?join=KOD fylls koden i automatiskt och namnsteget visas direkt

## 2026-04-14 (uppdatering 12)
- Fix: poängvärde i kr förifyllt korrekt när sessionsinställningar öppnas (|| → ?? för att inte missa värdet 0)
- UX: gruppkod visas och kan kopieras direkt från sessionsinställningarna

## 2026-04-14 (uppdatering 11)
- UX: papperskorgen borttagen från session-headern (radering sker via kugghjulet)
- UX: kr/p-switchen flyttad till bredvid Registrera-knappen istället för i headern
- UX: anteckningsblocket visas alltid direkt när sessionen öppnas, inte bara efter första registrering

## 2026-04-14 (uppdatering 10)
- Fix: SW v8 – alla /BlackBook/-paths bytta till / för att matcha Cloudflare-hosting
- Fix: manifest.json start_url och scope uppdaterade till /

## 2026-04-14 (uppdatering 9)
- Fix: SW v6 – cacheinstallation kraschar inte längre om en enstaka fil saknas

## 2026-04-14 (uppdatering 8)
- Fix: borttaget felaktigt anrop till renderBuyinMode (funktionen finns inte längre)
- UX: anteckningsblocket syns alltid, även innan första rundan registrerats
- UX: p/kr-switchen flyttad till session-headern (aldrig i vägen för innehållet)
- UX: inputfält börjar tomma istället för "0" – enklare att föra score
- UX: namnraden längst ner layoutas smart per antal spelare (2→2 kol, 3→3, 4→2+2, 5→3+2)

## 2026-04-14 (uppdatering 7)
- Session: spelarregistreringen är nu sticky – bara historiken under scrollar
- Diagram: visar poäng (p) eller kronor (kr) baserat på sessionens inställning
- Anteckningsblock-look på rundhistoriken (session-rounds-list)
- Registreringsdelen återställd till tidigare utseende

## 2026-04-14 (uppdatering 6)
- 2-spelarläge: nytt anteckningsblock-gränssnitt – ange belopp och tryck på vinnaren
- Skrivstilsfont (Caveat) på siffror och spelarnamn i registreringen
- Fix: service worker bumpad till v3 för att tvinga om iOS PWA-cache

## 2026-04-14 (uppdatering 5)
- 2-spelarläge: tryck på den nedre spelaren för att byta vem som är plus (inputfältet)

## 2026-04-14 (uppdatering 4)
- Stäng-knappar ersatta med X i höger hörn på alla modaler
- Ny sessionsinställningsmodal (⚙) för namn och poängvärde direkt i sessionen
- Modaler har nu slide-up-animation och swipe-to-close-gest
- Omvänd historikordning i session: nyaste rundan visas överst
- 2-spelarläge: visar bara vinnarens namn per runda
- Sticky totalrad längst ner med grid-layout – fungerar snyggt för 5 spelare

## 2026-04-14 (uppdatering 3)
- Sticky totalrad redesignad: grid-layout med färgprick, namn och värde per spelare
- Hanterar 5+ spelare utan att bli trång

## 2026-04-14 (uppdatering 2)
- Poängläge: sessioner visar poäng istället för kronor
- Poängvärde (kr/poäng) kan anges vid sessionstart och justeras i efterhand
- Saldo visar kronor om poängvärde är satt, annars poäng
- Historik och uppgörelser visar rätt enhet baserat på poängvärde
- Registreringshistorik visas under Registrera-knappen i sessionen
- Tagit bort +/− knappar – bara direktinmatning av siffror
- 2-spelarläge: bara ett fält, motspelaren speglas automatiskt
- Inputfältet markeras automatiskt vid sessionstart

## 2026-04-14
- Spara flera grupper lokalt – alla grupper du är med i visas på startskärmen
- Klicka direkt på en sparad grupp för att gå med igen utan att skriva kod
- Radera grupp permanent (bara synligt för den som skapade gruppen, dubbel bekräftelse)
- Fix: "Hem"-knappen lämnar inte gruppen längre – gruppen finns kvar i listan
- Fix: Namnfält visas direkt när man klickar "Gå med" med förifylld kod

## 2026-03-26
- Diagram: tooltip-färgruta och legend-ruta är nu solid ifylld i spelarens färg

## 2026-03-25 (uppdatering 3)
- Namnfältet döljs tills giltig gruppkod angetts
- Dropdown med befintliga spelarnamn vid join – undviker dubblettnamn
- Ny modal för namnval när man skapar en ny grupp
- ⌂-knapp i headern för att snabbt komma till startskärmen
- Gruppkodsfältet visar alltid versaler
- Belopps-inputfält fixad bredd (72px) – ryms 4-siffriga belopp
- Seed-skript uppdaterat: 5 spelare (Hefner, Bullen, Traxen, Dawod, Majscht), 50 rundor, datum 2026-03-24

## 2026-03-25 (uppdatering 2)
- Bekräfta transaktioner i Uppgörelse med ✓-knapp och bekräftelsedialog
- Ny sektion "Bekräftade transaktioner" med möjlighet att ångra
- Bekräftelser sparas permanent i Firebase för alla i gruppen
- "Stäng" på sessionsskärmen döpt till "Avsluta session"

## 2026-03-25
- Linjediagram-vy per spelare (📈-knapp i aktiv session), uppdateras löpande
- 25kr steg istället för 50kr i +/–-knapparna
- "(Du)" – stor D och större textstorlek
- Alla amount-input lika breda, högerjusterade, ingen zoom på iPhone/Android
- Möjlighet att fortsätta stängda sessioner (Historik → Fortsätt)
- Radera sessioner med bekräftelsedialog (aktiva via 🗑-knapp, stängda i historik)
- "Snabb"-text borttagen genomgående

## 2026-03-24
- Rensat bort poker/buy-in/cashout/rebuy – enda sessionstyp är nu Snabb
- Sessionsnamn finns kvar (valfritt) men typval borttaget
- Ta bort spelare via ✕-knapp i grupptinställningar

## 2026-03-24 (redesign)
- Helt ny design: brutalistisk kortlek-estetik (svart/vitt, hård typografi)
- Nya typsnitt: Bebas Neue (display) + DM Mono + DM Sans
- Aktiv session visas som prominent banner överst i dashboard
- Historik nedprioriterad visuellt – numrerade rader
- Modaler: helbredd sheet med tjock topborder
- FAB: fyrkantig med shadow-offset för grafisk känsla
- Borttaget guld-tema, ersatt med kritvitt på kolsvart + blodrött

## 2026-03-24
- Initial release: Black Book PWA
- Firebase Realtime Database-integration med realtidssynk
- Lobby/Join-skärm med gruppkod (6 tecken) och spelarnamn
- Dashboard med saldo per spelare och uppgörelseförslag
- Snabbläge (+/-) med nollsumma-validering
- Buy-in-läge med rebuys och cashout
- Smart uppgörelsealgoritem (minimerar transaktioner)
- Historik över avslutade sessioner
- Grupptinställningar: lägg till spelare, kopiera kod
- PWA: manifest.json + service worker (cache-first)
- Svart/guld design, mobilfirst, iOS safe-area-stöd
- Soft delete (ångra transaktioner)
