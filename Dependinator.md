Dependinator är lite som Google Maps, fast för program. Dependinator visualiserar strukturer och beroenden i ett program för att ge en överblick och underlätta att undersöka vilka beroende som finns. 

Senaste versionen finns på:
* https://github.com/michael-reichenauer/Dependinator/releases/latest

Denna version är tänkt att visa grundläggande concept. Jag tar mycket gärna emot feedback, stort som smått. 

## Översikt
Ungefär som med ett kartprogram kan man, genom att zooma in och ut, röra sig från att se en översikt av högnivå moduler ända ner till att se enskilda metoder och kod. På varje nivå ser man en översikt över vilka beroende en del har till andra delar. Förutom den visuella modellen finns även en Dependency Explorer där man i detalj kan utforska beroenden mellan delar. 

Programmet fungerar genom att skanna .NET assemblies (andra plugins är planerade) där typer och byte-kod analyseras för att skapa en modell. Modellen byggs upp ungefär så som många ofta gör när de ritar upp en programstruktur på en whiteboard. Ofta ritas ett antal hierarkiska fyrkanter med linjer mellan, som representerar beroenden. En linje representerar alla beroenden från en del till en annan del. Genom att zooma eller använda Dependency Explorer kan detaljerna sedan undersökas närmare.  

## Öppna projekt
* Använd "Open Example Project" för att skanna och visa en exempel model av själva Dependinator programmet. 
* Öppna .NET .sln, .exe eller .dll filer. För .sln filer gäller att man har byggt debug-byggen, vars assemblies då skannas.
* Det funkar att öppna även stora projekt som t.ex. AdmAcs/AllAssemblies.sln. Det tar c.a. 20 sekunder (min dator) innan analysen är helt färdigt, men man kan börja se resultat redan efter någon sekund.

## Modellen
* Grupperingar så som t.ex. solution och namespaces är streckade, medan typer har en titel linje och metoder rundande hörn.
* Linjer representerar alla beroenden från den noden och dess sub-noder till någon annan nod och dess sub-noder.
* Linjer lämnar noder nertill och går till noder upptill. 
* Zooma med scroll-hjulet och flytta runt genom att dra (som i Google Maps).
* Flytta noder genom att klicka och dra. 
* Böj linjer genom att klicka och sedan dra.
* Klickar man på en nod kommer några knappar att dyka upp. 
   * Increase/Decrease för att snabbare ändra storlek på noden för att tydliggöra hur viktig noden är. 
   * Man kan se dekompilerad kod genom att trycka på "Show Code" på noder som är typer och metoder.
   * Man kan editera (zoom/pan) inuti en nod genom att trycka på edit mode knapp i nodens tool bar.
* I hamburger-menyn kan man gömma/visa noder. Bra när vissa utility noder har många beroenden som inte alltid är intressanta.
* Klicka F5 för att uppdatera modellen efter kompilering. (tar runt 6 sekunder av hela AdmAcs solution).
* Modellens layout sparas automatiskt när man stänger fönstret och detta state visas nästa gång för denna modell.

## Dependency Explorer (DE)
* På noder finns en "Show Dependency Explorer" knapp. DE visar beroenden för noden i två träd-vyer. 
* Man kan klicka runt i träden för att justera filtreringen på source eller target. Smidigt när man vill se detaljer för vilka beroenden en nod har till eller från sig.
* Man kan växla riktning genom att klicka på stora pilen (eller knapp i titeln) (till och från markerade noder.
* Även linjer har context meny som kan starta DE för noder som linjen går mellan.
* Håller man musen över item i trädet och det är en typ/metod kan man visa koden för den.
* Finns refresh i DE för att uppdatera beroenden efter kompilering.

## Framöver
* Givetvis finns mycket kvar att förbättra och många nya funktioner att lägga till. 
* Kom gärna med förslag på vad ni skulle vilja förändra eller saknar helt.


/Michael