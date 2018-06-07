# Dependinator

Dependinator är lite som Google Maps, fast för program. Dependinator visualisera strukturer och beroenden mellan olika delar av ett program för att ge en överblick och göra det lättare att undersöka vilka beroende som finns. 

Senaste versionen finns på:
https://github.com/michael-reichenauer/Dependinator/releases/latest

Denna version är mest tänkt att visa grundläggande concept. Jag tar mycket gärna emot feedback, stort som smått. 

## Översikt
Genom att zooma ut och in kan man röra sig från översikt till detaljer ända ner till    
Där finns mycket som kan bli betydligt bättre, men nu kan man ha lite nytta av kunna se och undersöka beroenden och struktur i sin kod. Programmet fungerar genom att skanna .NET assemblies där Typer och byte kod analyseras för att skapa en modell. På samma sätt som man kan  

## Öppna projekt
Om man vill testa lite snabbt, så kan man trycka på "Open Example Project" som öppnare en model av själva Dependinator programmet. 
Man kan öppna andra .NET .sln, .exe eller .dll filer. För .sln filer gäller att man har byggt Debug byggen, vars assemblies då kan parsas.
Det funkar att t.ex. öppna stora projekt som t.ex. AdmAcs/AllAssemblies.sln fil, det kan ta c.a. 20 sekunder (min dator) innan det är helt färdigt, men man kan börja se resultat redan efter någon sekund.

## Modellen
Namespaces, solution och andra grupperingar är streckade, Typer har en titel linje och metoder rundande hörn.
Linjer representerar alla beroenden från den noden och dess sub-noder till någon annan nod och dess sub-noder.
Linjer lämnar noder nertill och går till noder upptill. 
Man kan zooma med scroll-hjulet och flytta runt genom att dra (som i Google Maps).
Man kan flytta noder genom att klicka och dra. 
Man kan böja linjer genom att klicka och dra.
Klickar man på en nod kommer några knappar att dyka upp. Increase/Decrease för att snabbare ändra storlek på noden för att tydliggöra hur viktig noden är. 
Man kan se dekompilerad kod genom att trycka på "Show Code" på noder som är typer och metoder.
Man kan editera (zoom/pan) inuti en nod genom att trycka på edit mode knapp i nodens tool bar.
Modellens layout sparas automatiskt när man stänger fönstret.
I Hamburger menyn kan man gömma/visa noder. Bra när vissa utility noder har många beroenden som inte alltid är intressanta.
Klicka F5 för att Refresh/uppdatera modellen efter kompilering. (tar kanske 6 sekunder av hela AdmAcs solution.

## Dependency Explorer (DE)
På noder finns en "Show Dependency Explorer" knapp. Den visar beroenden för noden i två träd vyer. 
Man kan klicka runt i träden för att justera filtreringen. Smidigt när man vill se detaljer för vilka beroenden ett name space har.
Man kan växla riktning genom att klicka på stora pilen (eller knapp i titeln) (till och från markerade noder.
Även linjer har context meny som kan starta DE för noder som linjen går mellan.
Håller man musen över item i trädet och det är en typ/metod kan man visa koden för den.
Finns refresh i DE för att uppdatera beroenden efter kompilering.
