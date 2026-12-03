# Case study: UniClean, ny webbplats

> **Till dig (Claude) som bygger portfoliosidan.** Det här är underlaget till en case study om projektet UniClean Website. Allt nedan är kontrollerat mot kod, issues och den publicerade sajten den 25 november 2026. Anpassa längd, ton och layout efter portfolion, men lägg inte till siffror, resultat, citat eller påståenden som inte står här. Det som saknas står under "Det här saknas" längst ner. Fråga portfolions ägare om det i stället för att fylla i själv.

## Kort om projektet

| | |
| --- | --- |
| Kund | UniClean, städföretag (hemstäd, storstäd, flyttstäd, fönsterputs) |
| Sajt | https://uniclean.nu |
| Kod | https://github.com/DelucaGit/UniClean-Website (publikt repo) |
| Typ | Ny webbplats som ersätter en WordPress-sajt |
| Period | Första commit 12 november 2026, publicerad 24 november 2026 |
| Teknik | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, nodemailer, Node.js testverktyg |
| Drift | Node-app hos Hostinger |
| Arbetssätt | Specdriven utveckling med AI-agenter (Claude Code), en issue per uppgift |

**En mening:** UniCleans gamla sajt bad besökaren begära en offert. Den nya visar tjänsterna och skickar besökaren direkt till bokning i UniCleans app.

## Problemet

UniClean hade en WordPress-sajt där allt ledde till knappen "Begär prisoffert". Samtidigt hade företaget fått en egen app där kunden ser priset efter RUT-avdrag och bokar själv, och där städare tar emot uppdrag. Sajten och appen drog åt olika håll: appen kunde ta emot en bokning direkt, men sajten bad fortfarande kunden att vänta på en offert.

Sajten skulle fungera för tre grupper:

1. Kunder som vill boka städning, oftast i mobilen.
2. Städare som vill ansöka som partner.
3. Befintliga kunder som behöver hjälp med en bokning.

## Målet

Besökaren ska kunna gå från webbplatsen till bokning i appen utan offert. Det bröts ned i mätbara krav:

- Varje avsnitt har en tydlig väg till appen, och "Boka nu" syns i menyn hela tiden.
- Ingen offertförfrågan finns kvar.
- En städare hittar partneransökan under "Jobba hos oss".
- Gamla adresser från WordPress-sajten leder rätt, så att sökträffar och sparade länkar inte går förlorade.

Sajten bokar ingenting själv. Bokning, priser och inloggning sköts av appen. Webbplatsens uppgift är att förklara och visa vägen dit.

## Lösningen

En startsida med tio avsnitt och en sida för integritetspolicy:

1. **Startvy** med rubrik och två knappar, en för att boka och en för att bli partner.
2. **Tjänster**, fyra kort.
3. **Pris**, "Du ser priset innan du bokar", med appens skärm för storlek och pris.
4. **Så funkar det**, fyra klickbara steg där mobilen i bild byter skärmbild.
5. **Trygghet**, om BankID-verifierade städare.
6. **Omdömen**, riktiga Google-omdömen med betyg och antal.
7. **Video** (visas först när det finns en video).
8. **Jobba hos oss**, väg till partneransökan.
9. **Öppna appen**, ett kort för kunder och ett för städare.
10. **Hjälp**, kontaktuppgifter och supportformulär.

### Design

Platt och luftig layout: vit bakgrund, mörk meny, stora rubriker, mörka knappar med understruken länk bredvid. Färgerna är hämtade från appen så att steget från sajt till app inte känns som ett byte av varumärke.

- Färger: mörk `#16324a`, accent `#2166ef`, ljus yta `#f3f6fa`, text `#0f2233`, dämpad text `#56636f`, linje `#e4e8ee`, stjärnor `#f5a800`.
- Typsnitt: Nunito. Hörnradie 12 px.
- Riktiga foton och riktiga skärmbilder från appen.

Designen hade uttalade förbud, för att sajten inte skulle se ut som en mall: inga emojier, inga toningar eller glaseffekter, inga kort som lyfter vid hover, inga AI-genererade bilder, inga påhittade siffror eller omdömen.

Designen togs först fram som en enda HTML-prototyp som kunden kunde titta på och godkänna. Sedan byggdes den om i Next.js och jämfördes mot prototypen avsnitt för avsnitt.

## Tekniska beslut värda att lyfta

### 1. Innehåll skilt från komponenter

Länkar, telefonnummer och e-post finns på ett enda ställe (`src/config/site.ts`). Tjänster, steg, omdömen och meny ligger i egna innehållsfiler. Ingen komponent hårdkodar en länk. README har en tabell "Jag vill ändra X, öppna fil Y", skriven för någon som inte är utvecklare.

Det löste också ett praktiskt problem: sajten byggdes klart innan kunden hade levererat allt material. Uppgifter som saknas markeras som platshållare, och gränssnittet anpassar sig. Telefonnumret visas först när det är ifyllt och videoavsnittet först när det finns en video. Sajten kunde därför publiceras utan döda länkar eller tomma rutor.

### 2. Ett supportformulär som tål en publik adress

Formuläret skickar ärenden som mejl via en API-route. En säkerhetsgenomgång före lansering visade att första versionen inte höll: en enda förfrågan kunde låsa servern, spärren mot skräppost gick att kringgå med ett förfalskat IP-huvud, förfrågans storlek var obegränsad och mejllösenordet kunde skickas okrypterat om porten ställdes in fel.

Det ledde till en egen spec och fyra uppgifter. Resultatet:

- **Billiga kontroller först.** Ordningen är ursprung och innehållstyp, storlek, JSON, gränser, honeypot, fältkontroll, mejl. Dyra steg körs aldrig före gränserna.
- **Storleksgräns på 16 kB** som räknas medan kroppen läses, inte bara från `Content-Length`.
- **Spärr per besökare som inte går att förfalska.** Adressen läses från höger i `X-Forwarded-For` utifrån hur många proxyer som är betrodda. IPv6 räknas per /64-nät och samma adress i olika skrivsätt delar gräns.
- **Två gränser:** fem försök per besökare på tio minuter, och ett tak på 60 skickade ärenden i timmen totalt så att mejlkontots sändgräns inte förbrukas.
- **Tak för minnet.** Räknaren håller högst 5 000 adresser, och en full räknare släpper aldrig en redan spärrad adress.
- **Mejl skickas bara krypterat,** med kontrollerat certifikat. Det går inte att stänga av med en miljövariabel.
- **Ingen CAPTCHA.** Ett honeypot-fält stoppar enkla robotar utan att besvära kunden.
- **Inget sparas.** Ingen databas, inga meddelanden i loggar.

### 3. Säkerhetshuvuden på alla svar

Content-Security-Policy som utgår från `default-src 'none'` och bara tillåter egna resurser, `frame-ancestors 'none'` och `X-Frame-Options: DENY` mot inbäddning, `nosniff`, `Referrer-Policy`, `Permissions-Policy` och HSTS. Kontrollerat mot den publicerade sajten: huvudena skickas på uniclean.nu.

En avvägning som är ärlig att nämna: sidorna är statiska, så inline-skript från Next.js tillåts i CSP. En nonce hade krävt dynamisk rendering av varje sida, vilket inte var värt priset för en sajt utan inloggning.

### 4. Tester mot den byggda sajten

Testerna startar den färdigbyggda sajten som Node-server tillsammans med en lokal låtsas-mejlserver och pratar bara HTTP med den. De ser svar, svarstider och mottagna mejl, aldrig intern kod. Inga nya beroenden, bara Nodes inbyggda testverktyg. Vid lanseringen gick 34 av 34 tester igenom.

Exempel på vad som testas: en 80 kB lång e-postadress ska avvisas på under en sekund, en förfrågan utan slut ska få svar 413 innan den är färdigläst, förfalskade IP-huvuden ska inte runda spärren, samtidiga förfrågningar ska inte spränga gränserna, radbrytningar i namnfältet ska inte bli egna mejlhuvuden och en mejlserver utan TLS ska aldrig få inloggningsuppgifter.

### 5. Flytten från WordPress

Gamla adresser som `/hemstadning-info-bokning`, `/bokning` och `/kontakt` pekas om permanent till rätt avsnitt på den nya sajten. Anrop till www och en gammal adress går till slutmålet i ett enda hopp i stället för två. Listan och motiveringen är dokumenterad, och testerna kontrollerar att omdirigeringarna finns kvar. Till det kommer metadata, delningsbild, sitemap och strukturerad data.

### 6. Tillgänglighet och prestanda

Hoppa-till-innehåll-länk, synlig fokusmarkering för tangentbord, mjuk scrollning bara för den som inte bett om minskad rörelse. Bilder levereras som AVIF och WebP. Skärmbilderna från appen får högre kvalitet än fotona, eftersom text i dem annars blir suddig.

### 7. Ett fel som bara syntes i produktion

Bygget fungerade lokalt men kraschade hos Hostinger. Orsaken var att Turbopack, som är standard i Next.js 16, inte kunde starta en ny process i Hostingers byggmiljö när CSS skulle byggas. Lösningen var att bygga med webpack i stället. Det är en rad i `package.json`, men den är dokumenterad på tre ställen (driftguiden, README och reglerna för AI-agenter) så att ingen tar bort flaggan av misstag.

## Arbetssättet

Projektet byggdes med AI-agenter (Claude Code), och det som gjorde det hanterbart var strukturen runt dem:

- **Allt började i en PRD** som en GitHub-issue: bakgrund, mål, målgrupper, omfattning, vad som ligger utanför, design, teknik, beroenden och öppna beslut.
- **PRD:n bröts ned** i 8 epics, 10 user stories och numrerade tasks. Totalt har repot över 110 issues.
- **Varje task anger vilka filer den får röra,** så att parallella ändringar inte krockar. Sidans sammansättning skrevs en gång, och sedan byggdes varje avsnitt i sin egen fil.
- **En task = en branch = en liten PR.** Drygt 40 pull requests. Grunden och 22 avsnitt och funktioner byggdes första dagen, tack vare att uppgifterna var små och oberoende.
- **Storleksgräns per uppgift.** Ingen task fick kräva mer än 100 000 tokens för en agent. Blev den större delades den upp.
- **Regler i `AGENTS.md`:** bygg det som efterfrågas och inget mer, merga bara på klartecken, kör lint och tester före PR.
- **Kunden som beroende, inte som blockerare.** Det som kunden skulle leverera (länkar, telefonnummer, foton, video, skärmbilder, godkända texter) fick egna issues, och sajten byggdes klart med platshållare under tiden.

Efter lanseringen skrevs README om för en icke-teknisk läsare, och en driftguide lades till: hur sajten publiceras, vad man gör när bygget misslyckas och hur man backar en ändring.

## Läget i dag

- Sajten är publicerad på uniclean.nu och ersätter WordPress-sajten.
- Offertflödet är borta. Alla avsnitt leder till appen.
- Supportformuläret är färdigbyggt och testat men medvetet dolt tills kundens mejlkonto är inställt. Besökaren ser e-postadressen i stället.
- Kvar att göra: de slutliga länkarna för partners och en färdigskriven integritetspolicy (öppna issues).

## Lärdomar

- **Små uppgifter med egna fillistor är det som gör AI-agenter användbara.** Tempot kom från nedbrytningen, inte från verktyget.
- **Granska säkerheten innan lansering, även på en "enkel" sajt.** Ett kontaktformulär är en publik ingång till en server och en brevlåda.
- **Testa det byggda, inte det interna.** Tester som bara pratar HTTP överlever omskrivningar av koden.
- **Produktion är en egen miljö.** Turbopack-felet gick inte att hitta lokalt. Dokumentera sådant där nästa person letar.
- **Bygg så att sajten tål saknat material.** Platshållare som gränssnittet förstår gjorde att lanseringen inte behövde vänta på allt.

## Det här saknas (fråga ägaren, hitta inte på)

- **Roll och team.** Vem gjorde vad, och om projektet gjordes ensam eller med andra. PRD:n säger "vi bygger webbplatsen" och att en annan person äger appen.
- **Resultat i siffror.** Det finns ingen mätning av klick till appen, bokningar eller trafik. Påstå inga förbättringar i procent.
- **Prestandasiffror.** Målet var Lighthouse 90 i prestanda, men inget mätvärde är sparat. Mät på nytt om en siffra ska stå med.
- **Citat från kunden.** Finns inget.
- **Bilder.** Ta skärmbilder från https://uniclean.nu (dator och mobil). Den ursprungliga prototypen finns i repot som `design/prototyp/index.html` och fungerar som "före bygget". En bild på den gamla WordPress-sajten finns inte i repot.
- **Tillstånd.** Kontrollera att kunden godkänner att nämnas med namn och att personer inte namnges utan att de sagt ja.
