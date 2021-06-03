# Java Clicker

Christian Berggren Bäckström 03/06-2021

## Inledning

Detta var ett slurprojekt där ett program skulle skapas med syfte att ihopkoppla antigen kommunikation via internet eller att integrera en databas i projektet. För detta projekt valde jag att göra ett spel som highscore med highscore namn skulle sparas i databas. Man skulle sedan kunna kolla de top 10 bästa highscorsen med tillhörande namn. Jag valde att göra ett clicker spel för att enkelt kunna få poäng vilket skulle vara mängden pengar spelaren har när programmet stängs ner. Jag började med att planera hur spelet skulle funka och sedan gjorde ett klassdiagram över spelet. Sedan började att koda ihop en väldigt simpel grund bas till spelet för att sedan integrera databasen.

## Bakgrund

Som sagt tidigare i inledningen började jag med att göra en flowchart över hur clicker spelet skulle funka för att jag skulle veta hur jag skulle lägga upp planeringen. Den var endast designad för att vara en basic clicker. När jag väl hade gjort en flowchart över hur spelet skulle funka gjorde jag ett klassdiagram till spelet. När väl all planering var klar gjorde jag en bas till spelet vilket endast var att klicka och få ett poäng för varje klick. Detta gjorde att jag då kunde integrera databasen till detta. Jag gjorde en databas med två olika värden (name, point) vilket var för att få ett namn till varje poäng. ett namn var även tvunget att tillägas för att inte tomma namn skulle finnas på leaderboarden. Efter att jag hade integrerat databasen gjorde jag klart mer detaljer på spelet för att det skulle bli lite mer inlevande. 


![flowchart över hur clicker spelet kommer vara utlagt](https://raw.githubusercontent.com/ChristianBackstrom/Java-Clicker/master/Clicker%20Flowchart.png)

![clicker klassdiagram](https://raw.githubusercontent.com/ChristianBackstrom/Java-Clicker/master/Clicker.png)

## Positiva erfarenheter

Jag tycker att det gick väldigt bra för mig att lista ut hur jag skulle kunna visa de top 10 bästa poängen med respektive namn. Jag började med att läsa dokumentation på mysql för att sedan snabbt hitta att det har en lösning på hur man kan göra det mysql kommando och inte behöver sortera de i java efter värdena är hämtade. Det vill säga att om det är något sorts nytt ramverk som man håller på med borde man läsa dokumentation för att kunna hitta svar på frågor. 

## Negativa erfarenheter

Det största problemet jag hade med detta projekt var att lista ut hur jag skulle göra för att poängen skulle kunna öka varje sekund. Jag löste detta genom att jag lärde mig göra en ny tråd som hade en if sats i sig som skulle köras varje sekund. Skället till att detta blev svårt var för att jag inte hade förbrett min planering inför detta. Jag borde planera bättre och även gå lite djupare i mitt klassdiagram över vad som behöver göras i projektet. 

## Sammanfattning

Jag har lärt mig att jag ska planera ännu bättre och att ta klassdiagram lite mer seriöst och faktiskt göra invecklad planering. Jag har även lärt mig hur bra dokumentation är för att kunna lära sig saker som man inte har koll på. Detta gäller även för mig själv hur viktigt det är att jag gör bra dokumentation som är lätt att förstå. Jag tycker att mitt spel saknar mer saker att kunna sikta på. Det är ganska tråkigt i nuläget och saknar en design som är rolig och intressant.
