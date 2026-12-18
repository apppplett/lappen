Lappen v2 som installerbar webbapp (PWA)

1. Lägg HELA den här mappen på en webbplats med https. Enklast: GitHub Pages
   (nytt repo -> ladda upp filerna -> Settings -> Pages -> Deploy from branch -> main / root).
2. Öppna adressen på telefonen.
   Android (Chrome): meny -> "Installera app" / "Lägg till på startskärmen".
   iPhone (Safari): dela-knappen -> "Lägg till på hemskärmen".
3. Efter första besöket fungerar appen även utan nät. Filer sparas som vanliga nedladdningar
   (iPhone: i Filer-appen, Android: i Hämtat).

Projekten sparas i webbläsaren på just den telefonen. Använd appens egen export för att flytta dem.
Byter du index.html: höj V i sw.js (t.ex. lappen-v2-2) så att telefonerna hämtar den nya.
