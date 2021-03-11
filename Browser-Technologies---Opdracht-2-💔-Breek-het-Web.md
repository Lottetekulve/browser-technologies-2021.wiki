# De opdracht
Het doel van deze opdracht is om erachter komen dat je misschien aannames hebt die niet kloppen, en om je in te laten leven in de eindgebruiker.

## Uitleg
Onderzoek minimaal twee features. Dat betekent uitvogelen wat het voor impact heeft op de sites die je kent en normaal gebruikt. Zoek uit hoe je de feature kan testen. Kies sites in je directe omgeving: van je werkgever, lokale vereniging, de cafetaria om de hoek, en/of eerdere projecten die je zelf gedaan hebt. Onderzoek de problemen, cijfers en/of meningen. Bedenk ook hoe je de problemen zou kunnen oplossen.

- Afbeeldingen uitzetten
- Kleur uitzetten & kleurenblindheid instellen

## Criteria
- Elke student onderzoekt 2 features
- Verdeel alle features in je team, met het team worden alle features 1 of 2 keer onderzocht
- Zoek uit welke problemen de features kunnen veroorzaken (verzamel cijfers, meningen, ervaringen)
- Zoek uit hoe je dit kunt testen (hoe kun je een feature ‘uitzetten’)
- Vind een aantal sites waar dit ook problemen oplevert (uit je directe omgeving)
- Beschrijf hoe je dit kan fiksen
- Neem je bevindingen en voorbeelden mee naar de les, de resultaten bespreken we in de teams


# Afbeeldingen
Afbeeldingen worden gebruikt om (meestal) iets toe te voegen aan de ervaring. Hierdoor is het belangrijk dat zelfs als een afbeelding niet zichtbaar is, het te begrijpen moet zijn. Dit doen wij door middel van alt teksten. In deze tekst schrijf je wat de afbeelding is, laat zien en toevoegt aan de website. Wanneer de afbeeldingen niet gebruikt worden voor toevoeging kun je dit ook vermelden in de alt tekst. Of helemaal geen alt tekst schrijven.

## Problemen:
De meeste problemen die voorkomen met afbeeldingen is dat ze niet laden of dat er iets mis gaat bij het linken van de afbeelding.
Naast dat de afbeeldingen soms niet zichtbaar zijn, heb je ook dat veel websites geen alt tekst geven aan hun websites. Hierdoor heb je ook nog eens dat screen readers het niet kunnen lezen en het niet duidelijk is waar het over gaat wanneer de afbeelding niet inlaadt.

## Testen:
Ik gebruik een google chrome extension of images uit te zetten. De extension heet web developer.
![chrome extension](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/chrome.png)

Voor safari kan het ook zo:
- On Mac OSX, select the "Safari" menu.
- Click "Preferences".
- Click on the "Appearance" button.
- Uncheck "Display images when the page opens."

Op chrome kan het ook zo:
- Click top right icon on Google Chrome browser, then choose "Settings".
- Click "Show advanced settings" below, scroll to Privacy column, then click on "Content settings".
- On Images, either "Show all images" and click "Manage exceptions", then key in Wikipedia, or simply choose "Do not show any images".

Some more examples on this page:
https://en.wikipedia.org/wiki/Help:Options_to_hide_an_image


## Voorbeelden:

## cmd-Amsterdam.nl:
Iedereen op CMD gebruikt het of is er wel eens geweest, maar hoe ziet het eruit zonder afbeeldingen. En heeft CMD alt teksten geschreven of niet?
### Met afbeeldingen (hoe het hoort):
Je ziet dat de website er nu goed uitziet, maar wel meteen een grote afbeelding gebruikt.
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/met.png)

### Zonder afbeeldingen:
Je ziet dat wanneer de afbeeldingen uitstaan je de kleur er achter ziet.
Het logo links boven in is weg en de search icon is ook weg. Verder is natuurlijk de grote afbeelding als achtergrond verdwenen.
[[https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/zonder.png]]

### Met alt tekst:
Je ziet in het vorige plaatje dat de alt tekst niet meteen te zien is. Ik moest dit via mijn extension aan zetten. Daarnaast hebben ze niet voor alle afbeeldingen alt tekst geschreven. Alleen voor het cmd/hva icoon.
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/alt.png)

## Pinterest:
Pinterest draait 100% om de afbeeldingen. Wat gebeurd er als je hier de afbeeldingen weg haalt?

### Met afbeeldingen (hoe het hoort):
Je ziet dat de website er nu goed uitziet, veel verschillende afbeeldingen geupload door veel verschillende gebruikers.
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/before.png)

### Zonder afbeeldingen:
Je ziet dat wanneer de afbeeldingen uitstaan dat Pinterest de vlakken leuke random kleurtjes geeft om het alsnog op te vullen.
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/pinterest.png)

### Met alt tekst:
Je ziet in het vorige plaatje dat de alt tekst niet meteen te zien is. Ik moest dit via mijn extension aan zetten. Daarnaast hebben ze niet voor alle afbeeldingen alt tekst geschreven. Dit komt omdat gebruikers dit zelf moeten doen en veel gebruikers niet weten wat een alt tekst is. Overigens doet ook je eigen profielfoto het niet meer en wordt die hier een vreemde vorm door de alt tekst.
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/alt2.png)

## Zalando:
Zonder afbeeldingen met alt tekst:
Op deze wat meer professionele website zie je dat wel overal alt teksten zijn geschreven.
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/zalando.png)

## Fiksen:
Hoe los je dit probleem op:
Ik heb het eigenlijk al 100 keer gezegd, maar door middel van het gebruiken van alt teksten zorg je er voor de de gebruiker ondanks dat de afbeelding niet zichtbaar is, wel weten wat voor toevoeging het heeft voor de website. Daarnaast is alt tekst heel belangrijk voor screen readers. Wanneer je geen alt tekst hebt zal bijvoorbeeld een blind persoon niet de volledige ervaring van de website mee kunnen krijgen.

# Kleur
Elke website heeft kleur. Van zwart wit naar websites met alle kleuren van de regenboog. Maar hoe zit dit voor kleurenblinden, kleuren die uitgezet worden en kleur & contrast?

## Problemen:
De problemen die kunnen voorkomen met kleur zijn:
- kleur voorkeur, light mode, dark mode
- hoog contrast voor slecht ziende
- kleurenblindheid
- kleur willen uitzetten

Voor slecht ziende en mensen die kleuren blind zijn, kan het soms heel lastig zijn om met bepaalde websites om te gaan. Wanneer je bijvoorbeeld aan moet geven of je iets gedaan hebt of niet. Gedaan is groen en niet gedaan is rood. Er zijn mensen die geen verschil zien tussen groen en rood en dit zou dan een probleem veroorzaken.

## Testen:
Je kunt een extension downloaden voor kleur verwijderen. Ook bestaan er extensions voor color blindness.
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/kleur2.png)
Met deze extension kun je je contrast verhogen.
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/verhoogcontrast.png)

## Voorbeelden:
Teams:
De app teams gaat al heel goed met deze problemen om.
### Light mode:
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/light.png)
### Dark mode:
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/dark.png)
### Hoog contrast:
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/contrast.png)
Maar teams is een app en we hebben het natuurlijk over websites. Teams was even als voorbeeld hoe het zou moeten.

## Pinterest met extension:
Ik heb nu deze extension gedownload:https://chrome.google.com/webstore/detail/colorblinding/dgbgleaofjainknadoffbjkclicbbgaa/related
Er zijn veel verschillende soorten kleurenblindheden. Door deze extension kun je selecteren welke color blindness je wilt zien en hierdoor zie jij hoe een persoon die kleurenblind is deze website zou zien.
### Red-Blind / Protanopia:
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/red.png)
### Blue-Blind / Tritanopia:
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images//red2.png)
### Hoog contrast:
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/red3.png)
### Monochromacy / Achromatopsia:
![](https://github.com/Lottetekulve/browser-technologies-2021/blob/master/images/blackandwhite.png)

## Fiksen:
Je kunt op zulke problemen op te lossen een extension downloaden. Bijvoorbeeld deze:
https://chrome.google.com/webstore/detail/colorblind-dalton-for-goo/afcafnelafcgjinkaeohkalmfececool?hl=en
Kleurenblindheid is niet zo maar gefikst maar er is wel steeds meer in ontwikkeling, zoals bijvoorbeeld de bovenstaande extension. Daarnaast werken veel websites al met een dark of light mode.
Verder zijn er ook extensions om kleuren te verwijderen en zo 'clean' mogelijk te krijgen.

