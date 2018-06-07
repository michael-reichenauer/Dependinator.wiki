# Dependinator

Dependinator är lite som Google Maps, fast för program. Dependinator visualisera strukturer och beroenden mellan olika delar av ett program för att ge en överblick och göra det lättare att undersöka vilka beroende som finns. 

Senaste versionen finns på:
* https://github.com/michael-reichenauer/Dependinator/releases/latest

Denna version är tänkt att visa grundläggande concept. Jag tar mycket gärna emot feedback, stort som smått. 

## Översikt
Ungefär som med ett kart program, kan man genom att zooma in och ut och in röra sig från att se en översikt av högnivå moduler ända ner till att se enskilda metoder och dekompilerad kod. På varje nivå ser man en översikt över vilka beroende en del har till andra delar. Förutom den visuella modellen finns även en Dependency Explorer där man kan utforska beroenden mellan delar i detalj. 
  
Programmet fungerar genom att skanna .NET assemblies (andra plugins är planerade) där typer och byte kod analyseras för att skapa en modell. Modellen byggs upp lite så som många ofta gör när de ombeds att rita upp en programstruktur på en whiteboard. Ofta ritas ett antal hierarkiska fyrkanter med linjer mellan som representerar beroenden. En linje representerar alla beroenden från en modul till en annan. Men genom att zooma eller använda Dependency Explorer kan detaljerna sedan undersökas.  

## Öppna projekt
Om man vill testa lite snabbt, så kan man trycka på "Open Example Project" som öppnare en model av själva Dependinator programmet. 
Man kan öppna andra .NET .sln, .exe eller .dll filer. För .sln filer gäller att man har byggt Debug byggen, vars assemblies då kan skannas.
Det funkar att t.ex. öppna även stora projekt som t.ex. AdmAcs/AllAssemblies.sln fil, det kan ta c.a. 20 sekunder (min dator) innan det är helt färdigt, men man kan börja se resultat redan efter någon sekund.

## Modellen
* Grupperingar så som t.ex. solution och namespaces streckade, medan typer har en titel linje och metoder rundande hörn.
* Linjer representerar alla beroenden från den noden och dess sub-noder till någon annan nod och dess sub-noder.
* Linjer lämnar noder nertill och går till noder upptill. 
* Zooma med scroll-hjulet och flytta runt genom att dra (som i Google Maps).
* Flytta noder genom att klicka och dra. 
* Böj linjer genom att klicka och sedan dra.
* Klickar man på en nod kommer några knappar att dyka upp. 
   * Increase/Decrease för att snabbare ändra storlek på noden för att tydliggöra hur viktig noden är. 
   * Man kan se dekompilerad kod genom att trycka på "Show Code" på noder som är typer och metoder.
   * Man kan editera (zoom/pan) inuti en nod genom att trycka på edit mode knapp i nodens tool bar.
* Modellens layout sparas automatiskt när man stänger fönstret.
* I hamburger menyn kan man gömma/visa noder. Bra när vissa utility noder har många beroenden som inte alltid är intressanta.
* Klicka F5 för att Refresh/uppdatera modellen efter kompilering. (tar kanske 6 sekunder av hela AdmAcs solution.

## Dependency Explorer (DE)
* På noder finns en "Show Dependency Explorer" knapp. Den visar beroenden för noden i två trädvyer. 
* Man kan klicka runt i träden för att justera filtreringen. Smidigt när man vill se detaljer för vilka beroenden ett name space har.
* Man kan växla riktning genom att klicka på stora pilen (eller knapp i titeln) (till och från markerade noder.
* Även linjer har context meny som kan starta DE för noder som linjen går mellan.
* Håller man musen över item i trädet och det är en typ/metod kan man visa koden för den.
* Finns refresh i DE för att uppdatera beroenden efter kompilering.
