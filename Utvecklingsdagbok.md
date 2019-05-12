##
### Vad har jag gjort?
* 
### Vad ska jag göra?
*
### Vad hade jag för problem?
*

## 2019-05-12
### Vad har jag gjort?
* Jag har använt media queries för att ändra min layout på shop sidan så att den använder display flex med en margin för att separera bilderna som tidigare låg ovanpå varandra. Jag har också lagt till hover effekter på shop bilderna samt knapparna i menyn.
### Vad ska jag göra?
* Skapa min about sida.
### Vad hade jag för problem?
* Jag har ett problem med att min border som dyker upp när jag hovrar över en shop box puttar allt i lådan så att de ser lite dumt ut. Jag hade först bordern utanför lådan men då puttade bordern på den andra lådan vilket var sämre än att ha den på insidan med box-sizing: border-box;.
 
## 2019-05-09
### Vad har jag gjort?
* Jag har skapat min shop sida som består av två lådor som innehåller en h3 en p och en låda med bilder. Lådan som innehåller bilder har position relative och bildlådorna i den har position absolute. Dessa bildlådor är positionerade med en viss offset utifrån varandra som är skriven med nth-child(n) vilket jag automatiserade med en loop i ruby som skrev ut 6 sådana selektorer. 
### Vad ska jag göra?
* Jag ska skapa min about sida.
### Vad hade jag för problem?
* Jag hade vissa problem när jag försökte göra min automatiska text skrivar grej. Det berodde dock mest på att jag missade något semikolon eller annat skrivfel, när jag löste dessa funkade den bra. 

## 2019-05-06
### Vad har jag gjort?
* Jag har redigerat ett antal bilder i photoshop, några med lager och lagermaskar för att lägga ihop två bilder. Jag har lagt in dessa bilder i mitt grid och använt mediaquerys för att byta bild om skärmen är stor till en större bild. Jag har även skapat en annat grid för min desktop sida och ändrat storleken på lådorna i mitt grid på desktop för att vara bättre anpassat till den större skärmen. Jag har också skapat en animation för mina upp och ner pilar på min index sida för att göra dessa tydligare. Animaitonen består av en border som ökar och minskar i storlek från 3 px till 5 px tillbaka till 3 px. 
### Vad ska jag göra?
* Jag ska skapa en shop sida och en about sida. Jag ska även skapa fler bilder till min sida och fixa problemen jag har.
### Vad hade jag för problem?
* Jag har ett problem med min animation som jag har lyckats hålla centrerad i x led men inte i y led. Jag har använt transform: translateX(-50%) för att centrera x led vilket fungerar som det skall. Problemet är dock att samma sak inte fungerar på Y. Jag har också ett problem i att jag skulle vilja loopa i css för att sätta bakgrundsbilder med nth-type(i) i mitt grid. Just nu använder jag tio nth-type(n) selektorer för att sätta bild på varje element individuellt. Eftersom jag har tre bildsidor kommer det bli 30 sådana och sedan med mediaqueries kommer det totalt bli 60 vilket inte är så roligt. Jag funderade på att försöka lösa detta med html img bilder istället för css background-image, men jag kom fram till att mediaqueries inte skulle fungera med denna metod då bilderna skulle vara inlaggda i html istället för css.

## 2019-05-02
### Vad har jag gjort?
* Jag har skapat min layout för mina bildsidor samt att göra så att min Javascript fungerar som den ska. Javascripten fick jag att fungera genom att räkna ut var jag är på sidan med window.scrollY och sätta current position utifrån det. 
### Vad ska jag göra?
* Jag ska fortsätta skapa resten av sidorna utifrån min skiss.
### Vad hade jag för problem?
* Jag hade problem med att skapa ett dynamiskt antal rader i mitt grid, detta löste jag genom att ta bort grid-template-rows: ; och genom att sätta en höjd på elementen istället för på raderna.

## 2019-04-28
### Vad har jag gjort?
* skrivit javascripten för navigering på index sidan. Den fungerar genom att man trycker på en pil nedåt eller uppåt för att aktivera var sin funktion, den ena ökar current position med 1 vilket och scrollar sedan till current position vilket innebär att man scrollar nedåt. Den andra gör omvänt. 
### Vad ska jag göra?
* Jag ska fortsätta med min andra sida samt skapa min meny
### Vad hade jag för problem?
* När jag tryckte på pilarna tryckte jag även i en länk vilket gjorde att pilarna inte fungerade, detta berodde på att pilarna låg i en länk i alla element förutom första. Jag fixade detta genom att lägga länken och pilarna separat i en div. Ett problem som jag inte löst ännu är att javascript är skit och att, om man refreshar sidan så sätts current position till 0 men man hamnar inte på toppen av sidan utan är kvar där man är vilket förstör hela sidan då det inte längre fungerar att navigera i vissa fall.

## 2019-04-25
### Vad har jag gjort?
* Jag har börjat skapa min sida. Jag har skapat en menyknapp som med hjälp av posiiton fixed, alltid sitter 10 px från uppe högra hörnet. Jag har även skapat min förstasida förutom bilder, en fungerande meny och javascript. Index sidan består av fyra element som innehåller text centrerad med hjälp av display flex. De innehåller även pilar som man senare kommer att klicka på för att gå upp eller ner på sidan då elementen täcker 100 vh.
### Vad ska jag göra?
* Jag ska fortsätta med min andra sida samt skapa min meny och min javascript för navigering i index.
### Vad hade jag för problem?
* Jag försökte byta till slim vilket inte var en bra idé eftersom det inte fungerar med stasis och det inte finns tid att fatta hur det fungera.

## 2019-04-11
### Vad har jag gjort?
* Skissat olika designs för min sida
### Vad ska jag göra?
* Göra klart skisser och börja med sidan
### Vad hade jag för problem?
* inga

## 2019-04-04
### Vad har jag gjort?
* Jag har kommit på att jag ska göra en typ av fotobok/portfolio med bilder jag har tagit. Jag har kollat på olika sidor för att samla inspiration och börjat skissa lite förhand och sedan i xd.
### Vad ska jag göra?
* Fortsätta skissa
### Vad hade jag för problem?
* Inga