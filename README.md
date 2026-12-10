# Viktcoach

Viktcoach hjälper dig att följa måltider, vikt och vätska och planera veckans mat i ChatGPT.

## Näringsunderlag och ansvar

Viktcoach sammanställer de livsmedel och portioner du registrerar, näringsvärdena i receptbanken och de mål du själv anger. När en uppgift behöver uppskattas ska Viktcoach markera det. Saknade näringsvärden ska anges som okända. Hur träffsäker en sammanställning blir beror bland annat på hur väl råvaror, produkter och portionsstorlekar är beskrivna.

Jag som har tagit fram Viktcoach är utvecklare. Jag är varken läkare eller kostrådgivare. Viktcoach är ett stöd för egen loggning, planering och uppföljning. Vid medicinska frågor eller behov av individuella kostråd, vänd dig till vården eller en legitimerad dietist.

## Installera Viktcoach 1.5.2 i ChatGPT

### Hämta paketet

[Ladda ner viktcoach.zip](https://github.com/fresel/viktcoach-releases/releases/download/v1.5.2/viktcoach.zip) från [förhandsversionen 1.5.2](https://github.com/fresel/viktcoach-releases/releases/tag/v1.5.2). Välj filen **viktcoach.zip** under **Assets** och behåll den som ZIP.

### På iPhone eller Android

1. Spara `viktcoach.zip` på mobilen och öppna en ny chatt i **Work** i ChatGPT-appen.
2. Bifoga ZIP-filen och välj **@Plugin Creator**. Om du saknar Plugin Creator, leta efter den under **Pluginer**.
3. Skriv: **Lägg till Viktcoach från den bifogade filen viktcoach.zip som en privat plugin på mitt konto. Använd paketet som det är.**
4. Öppna pluginlänken som ChatGPT ger dig och välj **Installera** om knappen visas. Gå sedan till **Starta din egen logg** nedan.

Flödet kräver att **Work** och **Plugin Creator** är tillgängliga på kontot. Hela mobilflödet med just Viktcoach 1.5.2 återstår att testa på ett separat konto.

### På webben för en hanterad arbetsyta

1. Öppna ChatGPT i en webbläsare. Öppna [administratörskonsolen](https://admin.openai.com/) och välj arbetsytan där du vill använda Viktcoach.
2. Gå till **Plugins → Add → Upload plugin** (**Pluginer → Lägg till → Ladda upp plugin**) och välj `viktcoach.zip`.
3. Öppna **Plugins** i ChatGPT, välj **Viktcoach** och klicka på **Installera** om knappen visas.

Uppladdningen kräver att alternativet **Ladda upp plugin** finns för arbetsytan och att du har behörighet. Om en kollega saknar alternativet kan en behörig administratör ladda upp paketet en gång för arbetsytan och göra Viktcoach tillgänglig för medlemmarna. För ett personligt konto utan uppladdningsalternativ finns ingen verifierad väg att installera den här ZIP-filen direkt i ChatGPT på webben.

## Starta din egen logg

1. Öppna en ny konversation i **Chat** på det konto och i den arbetsyta där du installerade Viktcoach. Skriv `@` och välj **Viktcoach**. Om Viktcoach bara visas i **Work** på ditt konto kan du göra första starten där.
2. Skriv `Diagnostik`. Kontrollera att Viktcoach har tillgång till **Pages**. Utan Pages kan Viktcoach hjälpa till i chatten, men loggar och receptbank kan inte sparas.
3. Skriv `Starta`. Viktcoach letar först efter din befintliga **Matlogg**. Vid en ny start skapar den privata Pages-dokument för bland annat mat, vikt, vätska, mål och recept. **Matlogg** innehåller länkarna till de andra dokumenten. Du kan fylla i mål och preferenser efter hand.
4. Prova `Dag` för dagens översikt. När du vill logga något kan du till exempel skriva `Regga 1 ägg som frukost`, `Vatten 250 ml` eller `Vikt 87,2` med dina egna värden.

## Använd Viktcoach i Chat

Använd gärna **Chat** för daglig loggning, recept och uppföljning när `@Viktcoach` finns där. I praktisk användning har Chat gett tydligare diagram och en smidigare upplevelse. Prova `Visa min vikttrend som diagram` eller `BMI` när du har lagt in mätningar. Kör `Diagnostik` om du byter läge och vill kontrollera att Viktcoach hittar dina sparade uppgifter.

### Exempel i chatten

![Illustrerade exempel på registrering och dagsöversikt](docs/viktcoach-chattexempel.webp)

Illustration med fiktiva uppgifter. Utseendet kan variera i ChatGPT.

1. Skriv `Regga 1 ägg som frukost och 2 dl vatten`. Kontrollera att Viktcoach bekräftar både frukosten och vattnet.
2. Skriv `Dag` eller `Visa min dag` för att se vad som finns registrerat idag.
3. När du har flera vägningar, prova `Visa min vikttrend som diagram`.

### En dag med Viktcoach

När du har loggat dina måltider kan du skriva `Visa min dag` för att se dem samlade.

**Ditt energimål är personligt.** Du kan använda Viktcoach för att gå ner i vikt eller för att behålla vikten och följa dina matvanor. Målet kan justeras över tid när dina behov eller mål förändras. Om du vill äta mer hälsosamt kan du också följa måltidernas innehåll och variation. De 2 100 kcal som visas i bilden är ett fiktivt exempel.

<img src="docs/viktcoach-dagens-maltider.webp" width="420" alt="Fiktiv dag med frukost, lunch, middag, två mellanmål och kvällsmål. Totalt 1 900 kcal registrerat av ett mål på 2 100 kcal, med 200 kcal kvar.">

*Illustration av en fiktiv matlogg. Energisumman visar registrerat intag mot dagens mål. I exemplet är kvällsmålet inräknat eftersom det har registrerats.*

### Följ utvecklingen över tid

Skriv `Visa min utveckling de senaste fyra veckorna` för att sammanfatta vikt, midjemått och hur många dagar du har loggat måltider. För en bild av själva vikttrenden kan du skriva `Visa min vikttrend som diagram`.

<img src="docs/viktcoach-utveckling.webp" width="420" alt="Fiktiv fyraveckorsöversikt med vikt, midjemått, antal vägningar och antal dagar med matlogg.">

Diagrammet visar åtta fiktiva vägningar. Vikten går ibland upp mellan två mätningar samtidigt som utvecklingen över hela perioden pekar nedåt.

![Fiktiv vikttrend från 87,4 till 86,0 kg över fyra veckor, med flera mindre uppgångar längs vägen.](docs/viktcoach-vikttrend.webp)

### Kontrollera att allt sparas

Öppna en ny chatt i samma konto och arbetsyta. Välj `@Viktcoach` och kör `Diagnostik` och sedan `Dag`. Du ska kunna se det du precis registrerade. Öppna gärna Matlogg i Pages om du vill se dokumenten direkt. Skriv `Hjälp` för fler kommandon.

## Kom igång med recept

### Lägg till de 50 standardrecepten

1. Tacka ja när Viktcoach erbjuder standardpaketet efter `Starta`. Om du hoppade över det kan du skriva `Importera standardpaket`. Recepten följer med pluginpaketet.
2. Läs förhandsgranskningen och godkänn importen uttryckligen. Har du redan recept visar förhandsgranskningen bland annat vilka som är nya, redan finns eller behöver granskas.
3. Skriv `Recept` för att söka, till exempel `Recept med kyckling`. Skriv `Visa recept REC-ID` och ersätt `REC-ID` med ID:t från sökresultatet. Du kan sedan skriva `Registrera en portion av det här receptet som middag idag`.

### Lägg till egna recept eller importera en receptbank

Klistra in ingredienser och tillagning, ange antal portioner och skriv `Spara det här som ett recept i min receptbank`. Har du en `.vcr`-fil kan du bifoga den och skriva `Importera receptbank`. Granska förhandsgranskningen och godkänn importen. Med `Exportera receptbank` eller `Exportera favoriter` kan du skapa en `.vcr`-fil att dela. Receptpaketet innehåller receptuppgifter. Personliga loggar och betyg ingår inte.

## Om något saknas

| Det du ser | Gör så här |
| --- | --- |
| `@Viktcoach` syns inte i Chat | Kontrollera att du är inloggad på rätt konto och arbetsyta och att Viktcoach syns bland installerade pluginer. Prova Work om Viktcoach finns där. |
| Viktcoach hittar ingen sparad logg | Kör `Diagnostik` och kontrollera att du är i samma konto, arbetsyta och eventuella projekt som när du loggade. Om du redan har en logg, be Viktcoach hitta den innan du skapar en ny. |
| Receptbanken är tom | Kör `Receptpaket` för att se om standardpaketet har importerats. Kör `Importera standardpaket` om det saknas och godkänn efter förhandsgranskningen. |

Har du redan Viktcoach? Kör `Version` och `Diagnostik` i din befintliga installation. Efter att du uppdaterat paketet kan du köra `Uppgradera` för att förhandsgranska eventuella ändringar av dina sparade dokument. Granska innan du godkänner.

Installationen och första starten i en separat ChatGPT-arbetsyta återstår att verifiera för den här förhandsversionen.

[OpenAI:s guide till pluginer och uppladdningsbehörighet](https://help.openai.com/sv-se/articles/20001256-plugins-in-chatgpt)
