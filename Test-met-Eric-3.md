# Concept
<img width="1421" alt="Screenshot 2021-04-22 at 12 46 29" src="https://user-images.githubusercontent.com/59770136/115711401-be0cab80-a373-11eb-8dd6-ab8a7718268b.png">

[Link naar prototype](https://www.figma.com/proto/IQmXc9TfQgCk4cDwVrOlaR/VUI-2?page-id=0%3A1&node-id=1%3A2&viewport=1280%2C493%2C0.17925964295864105&scaling=min-zoom)


Dit concept is een iteratie op basis van de vorige test. Hierbij heb ik me op een aantal punten gefocust:

### Het aantal stappen verminderen (een sneller proces)
Dit heb ik gedaan door het selecteren van het begin van de tekst die je wil kopiëren niet meer afhankelijk te maken van 1 woord. Met 1 woord zijn er namelijk meerdere overeenkomsten op 1 pagina, waardoor je vervolgens moest aangeven welke je bedoeld van de meerdere mogelijkheden. In versie 2 kan je meerdere woorden inspreken, waarbij hij aangeeft wanneer je combinatie van woorden uniek is. Dit doet hij door aan te geven hoeveel matches er op de pagina zijn, en als hij uniek is de kleur van de woorden groen te maken. 

Verder heb ik ook aangepast hoe de app naar de volgende 'stap' gaat. Bij de eerste versie moest je zeggen: "selecteer" "vanaf" <begin van tekst> "tot" <einde tekst>. En daarna nog de specifieker aanduiden wat je precies bedoelde. Bij dit nieuwe prototype hoeft dit niet meer. Als je start luistert hij gelijk naar het <begin van tekst>. Als je dan een seconde stil bent gaat hij automatisch luisteren naar <einde van tekst>. Deze splitsing van "selecteer <begin>" en "selecteer <einde>" zorgen er voor dat je niet een extra stap hoeft te doen van de oude versie, en je spreek minder tekst uit doordat je niet zelf hoeft aan te geven naar de volgende te willen gaan.

### Meer directe feedback
Feedback is bij een VUI belangrijk aangezien je niet veel visuele indicaties krijgt van waar de applicatie mee bezig is. Het was daarom bij deze versie belangrijk om feedback te krijgen. Ik heb een bolletje toegevoegd die groter en kleiner wordt als de VUI naar je luistert, zodat je weet wanneer het mogelijk is om te praten. Verder wordt in real time elk woord dat je op de pagina 'zoekt' gehighlight met een blauwe achtergrond en als je woorden combinatie uniek is dan wordt de achtergrond groen. In de balk onderaan de pagina staat naast de woorden die je spreekt ook een indicatie van hoe veel matches er zijn van je gesproken woorden combinatie. Ten slotte staat er nog in de balk onderaan de pagina elk woord wat je spreekt (zodat je weet of de speech recognition goed werkt), en wat de stap is die je moet uitvoeren.

### Het starten van de applicatie
Ik had tijdens de vorige test twee verschillende versies met een andere manier om de applicatie te laten starten/beginnen. Bij de eerste versie deed dit door middel van een spraak opdracht zoals "start kopiëren". Bij de tweede versie deed ik dit door middel van een knop die in je scherm staat. Hij vond de knop fijner o.a. omdat je hier een short-cut aan kon verbinden. 

Als je toch een short-cut gaat gebruiken is de knop niet meer nodig. Daarom laat ik bij deze versie het kopiëren starten door een shortcut. De spatie lijkt mij het meest comfortabel voor Eric aangezien deze het grootste is. Hierbij denk ik aan de spatie 3 seconde ingedrukt houden, om te voorkomen dat je hem per ongeluk start.

# Vragen
**Stap 1**  
- Wat zou je een comfortabele short-cut vinden om de speech recognition te starten?

**Stap 2**
- Wat vind je van de melding in de balk onderaan? (Is deze duidelijk)
- Is het duidelijk dat de app nu naar jou spraak luistert? Zo nee wat zou je hierbij helpen?

**Stap 3**
- Vind je het highlighten van je gesproken woorden op de pagina van toegevoegde waarde, of leidt dit af?
- Vind jij deze stap handig, of is het beter om deze tussenstap weg te laten?

**Stap 4**
- Hoe zou jij willen dat er aangeduid wordt dat er nog maar 1 match op de pagina is?

**Achteraf**
- Heb je nog algemene ideeën of feedback over di concept?
- Is er iets dat toegevoegd kan worden aan het concept om dit voor jou leuker te maken om te gebruiken? (Bijvoorbeeld een spelelement, of dat hij je een grap kan vertellen)

# Aannames
- Het starten van de applicatie zonder knop is fijner aangezien er geen knop constant in je scherm staat
- De vermindering van het aantal stappen zal sneller en fijner werken
- Er wordt genoeg feedback gegeven

# Antwoorden
Hier staan de antwoorden die voor mij nuttig waren. De tekst die Eric spreek is geparafraseerd.  

### Wat zou je een comfortabele short-cut vinden om de speech recognition te starten?
(Het blijkt dus dat die short-cut niet handig was voor Eric zelf, maar een kennis van hem)
Het gaat er mij eigenlijk meer om dat ik mijn hand op de muis wil houden. Als ik eenmaal mijn hand op de muis heb vind ik het lastig om hem los te laten en weer naar het toetsenbord te gaan. Daarom vind ik spraak ook handig om mee te werken.

### Vind je de feedback op deze pagina duidelijk?  
Ja, maar je zou hem nog een andere kleur kunnen geven om hem meer te laten opvallen.
- **Dus je zou willen dat de balk meer opvalt?**
Ja nou wellicht eigenlijk ook niet. Maar dan zou ik wel het feedback bolletje meer naar het midden verplaatsen, want als ik de tekst lees staat dat bolletje dan wel erg ver weg, buiten mijn gezichtsveld.

### Vind je het highlighten van je gesproken woorden op de pagina van toegevoegde waarde, of leidt dit af?  
Ja ik vind dit wel fijn. Het is namelijk een goede feedback loop om te laten zien dat wat je selecteert wel echt is wat je wil selecteren. 

### Is dit duidelijke feedback voor deze stap?  
<Hij klikt naar de volgende stap, waar de tekst groen is en zegt gelijk "Ja precies"> (Goed teken).
Ja. Je zegt alleen dat als je stopt met praten dat hij automatisch verder gaat. Ik zou goed zelf testen hoe lang je stil bent voordat hij verder gaat. Sommige mensen praten namelijk snel, en sommige wat slomer. Ook zou ik nadenken over wat er gebeurd als je niet de goede tekst geselecteerd hebt. Wel staat er in de balk "U kunt spreken tot" en dat is logisch.

Je moet ook goed nadenken over het einde. Want het einde weet je van tevoren al, dus dan moet je het juiste aantal woorden voor het einde zeggen om het uniek te maken. Dus daar moet je ook goed over nadenken.

### Zou er nog iets aan de applicatie toegevoegd kunnen worden om het een leukere ervaring voor jou te maken?
Ik zeg je eerlijk, het gaat bij mij om efficiëntie met deze dingen. Dus het is het belangrijkst dat hij snel werkt. Maar je zou wellicht kunnen nadenken dat als hij merkt dat je vaak hetzelfde woord kopieert dat hij daar een opmerking over maakt Haha. 

### Is er verder nog een tekst die jij vaker kopieert? (voor een mogelijke short-cut?)
Adres gegevens ofzo? Maar dat is eigenlijk belangrijker voor plakken. Je zou wellicht een template kunnen maken waar je plak mogelijkheden is plaatst. Zeker als je veel met adresboeken werkt. dat je dan bijvoorbeeld de naam noemt: "Kopieer gegevens van die en die" en dat hij dat gelijk plakt. 

Je kan daarbij ook een AI ding toevoegen, dat als hij merkt dat je vaak dingen kopieert dat hij vraagt "Ik zie dat je dit vaak kopieert, wil je dit toevoegen aan je short-cuts? 

# Inzichten

## Inzichten van mijn test
- `Shortcut is niet handig om speech reconition te starten (was voor iemand anders handig)`
- `Eric wil het lieft zijn hand altijd op de muis houden`
- `Spraak feedback bolletje moet duidelijker in gezichtsveld komen`
- `Custom plak shortcuts kunnen handig zijn`
- `Zou handig zijn als hij zelf herkent wanneer je iets vaak kopieert`
- `Moet nadenken over spraakopties voor stap terug of annuleren`
- `Het gaat hem niet om een leuke ervaring, maar hij wil het gewoon snel`
- `(Add nonsense hoeft niet de snelheid te beperken)`

## Inzichten van andermans test
- `Het is handig als je iets selecteert om nog de optie te krijgen om het begin en het einde te verslepen`
- `Knop om te beginnen in het scherm is fijn, zeker als je hem ook zelf kan verslepen op je scherm om hem te positioneren`