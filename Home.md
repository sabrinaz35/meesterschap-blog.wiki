# Weekly nerd aantekeningen
## Kilian Valkhof 4 february
**Voorbereide vragen:**
- Welke webstandaarden of browserfeatures worden volgens jou nog te weinig benut?
- Wat zijn tips om te kijken naar wat de mogelijkheden zijn om te zien of het in html of css eerst kan in plaats van javascript?
- Zijn er websites/tools die jij gebruikt om de veranderingen te zien?

GitHub student developer pack voor polypane --> handig?


The rule of least power —> hoe je met webtechnologieen om moet gaan
Choose the least powerful language suitable for a given purpose 

**Handige dingen om te onthouden:**
Appearance: none; —> ik wil niet dat dit gestild wordt als een vorm element maar ik doe het zelf
:checked pseudo element

Input::before{
	content:’’; —> hij wordt getoond als inhoud maar inhoud is leeg
}

input:focus styling —> welk element ga ik interactie mee hebben
{
Outline-color: transparant;
}

https://polypane.app/blog/forced-colors-explained-a-practical-guide/ 

<Input type=“checkbos” switch/> —> dit werkt niet in chrome

**In-page transitions:**
Html {
Scroll-behavior: smooth;
}

In javascript behavior:”smooth”;

**Accessibility**
@media(
Prefers-reduced-motion:
No-preference —> iedereendie het aan heeft krijgt [reduce om minder animaties te tonen te doen]
) {html {
Scroll-behavior:smooth;
}

Scroll-margin-top: 100px; aangeven hoever een element van de top moet komen te staan. 

**Om elementen te highlighten**
:target {
	outline: 10px solid deeppink
	Transition: 1s ease-in-out outline 
}


**Accordions and modals:**
Details en summery element 
<details open> </details> —> dat staat die standaard open voor de eerste oogopslag
Summary::marker —> selecteert het pijltje {
Content: ‘’;
Font-size: ;
}
[open] summary::marker {
Content: ‘ ’;
Font-size: ;
}

Summary:hover {
	cursor: pointer;
	background: deeppink;
}

<details name=“set”></details> —> dan kan er een per keer geopend worden.

<dialogs> —> dialog toon je
<img width="1466" height="1000" alt="image" src="https://github.com/user-attachments/assets/a3d4e0bd-0608-4375-9eec-d841513ac770" />


## Peter Paul Koch 19 february
**Voorbereiding spreker**
Hij staat bekend om zijn lezingen van web monetization. Wat inhoud met micro-betalingen op basis van hoelang mensen op een website doorbrengen. Hij is een mobile device researcher en praat daarbij soms ook over viewports.

Welke browser heeft volgens jou historisch de meeste invloed gehad op het web?

**Browser & support detection**
_Geschiedenis over browsers._

**wat is een browser?**
Browser is een platform wat met het web connect.
Browsers moeten dingen ophalen, hmtl, css, javascript engine(leest het daadwerkelijke javascript), DOM(document object model, kopie van je html voor javascript), AOM(accesibility object model, bijna hetzelfde als de dom, maar dan voor screenreaders etc. bijvoorbeel aria-labels kan hij wel lezen en de dom niet), interface.

Node is dan niet met de dom.

Parser is een stukje programma die een string neemt en kijkt wat erin zit. Leest tekst en vertaald naar instructies.

Layout betekent hoe ziet de pagina eruit... er moet een stuk programma in zitten die html en css vertaald naar een visueel layout. Kijk uit met veranderingen van de layout. Doe niet te ingewikkeld.

Rendering engine het centrale deel van de browser, alles behalve interface en javascript engine. Dus verantwoordelijk voor HTML, CSS en rendering en constructie van de dom en aom trees. --> Dit wordt voor verschillende browsers gebruikt. Chrome,ARC, opera, vivaldie --> Chromium/blink zij interpeteren de html, css, dom etc op dezelfde manier.

Core: wat javascript een programmeertaal maakt. 

**Render blocking**
_Wachten met het inladen javascript tot de rest is ingeladen._

- als eerst komt html binnen
- we gebruiken css en javascript 

grote javascripts pas in laten laden als html is ingeladen 
- Async
- onderin je html zetten

Eerst css laten inladen en dan html zodat hij het dan meteen kan hij het meteen interpeteren.

**Met grote javascript bestanden dit gebruiken:**
Doe het later het inladen van de script:
<script defer src>

I don't care when you do it, just not now: 
<script async src></script>

**Backward compatibility**
Als iets ooit in 1 browser werkt, dan zou het in alle browsers altijd moeten werken.
--> als je doctype weglaat gaat het internet explorer 6 modus zitten.

[form.object].elements --> laat meteen alles zien
<body bgcolor="abdaca"> --> vroeger als je geen css doet maar dit bestaat nog op de web

<frameset> --> ouder, om consistent layout te laten zien... dit bestaat omdat het moet blijven ondersteunen...
- nu gebruiken we een <iframe>

historische fouten worden nog steeds ondersteund.

**Browsers als platform**
"Browsers are the most hostile development platforms in the world" - Douglas Crockford

json goed

**korte geschiedenis**
WWW browser (1990)--> eerste browser gebouwd door te Cern door Tim Berners-lee en consorten. 

Internet zorgt eigenlijk ervoor dat het web naar jou toekomt.
- tcp = transport control --> voor foutcontrole
- ip = waar moet het heen
- udp = voor de video's om het in te laden, geen foutcontrole gewoon laten zien zoals het is.

web is herbouwd in 2019

Kon je ook html in schrijven
https://worldwideweb.cern.ch/ 

Mosaic (1993) --> radicale inovatie voor mosaic - ervoor gezorgd om plaatjes te laten zien img tag\
Netscap (1994) --> bijna hetzelfde als mosaic maar minder commercieel, moet je voor betalen.
Internet explorer (1995) --> radicale nieuwheid, gratis 
Opera (1995) --> om te laten zien hoe css werkte, maar bleef heel klein en betaald (bestaat nog, gebruik niet)
IE 5 Mac (2000) --> eerste browser voor mac is anders dan de internet explorer voor microsoft

Konqueror(2000) --> Was eerst een hobby project van wat gasten. Rendering engine verbeteren tot iets nieuws - safari
Safari (2003) --> rendering engine van safari webkit, eerste drie jaar van peter paul koch hier javascript gerund
Firefox(2004) --> soort van opvolger netscape 4 maar dan beter, rendering engine gecco
Safari IOS (2007) --> mobiele browser met touch events nokia en blackberry hadden al browser ook door google
Chrome (2008) --> apple wilde niets nieuws in hun webkit en toen gingen ze over naar blink
Flow (2020) --> Engels bedrijf die dingen voor tv's maken. Hij ondersteund css niet goed.
Ladybird (2024) --> de maker gemaakt om van zijn drugsgebruik af te komen 

Core browsers nu:
- chrome
- firefox
- safari

Igalia --> Spaans bedrijf die zich sterk richten op rendering engines. Zoals grid. Geen browsermakers maar weten veel van browsers af.


## Nils Binder 4 maart  CSS to the rescue 
[His webairw](ichimetz.com)

At [9elements](9elements.com)
There are three units:
* Communication design
* Biggest unit -> Product development
* Web development unit --> simple websites but also the frontend development of the product development.

Hij heeft UX gedaan voor een app voor een voetbalclub. Dit is een van de grootste projecten waar hij aan gewerkt heeft en iedereen gebruikt dit.

OECD -> daar was het minder, want je zou er minder goed bij kunnen komen.
Veel gekeken naar kleuren en of ze toegankelijk gebruikt kunnen worden. En of iets toegankelijk is.

Some speakers at hthe css conference in 2023:
Tinkerer by night - by Sanne 
Creative coding - Jhey Topkins
Personal websites - Sophie Koonin 
Building components - Stephanie Eckles
structuring en restructuring - Manuel Matuzovic
Selector performance - Patrick Brosset

Ze gebruikte photoshop om een website te bouwen. Vandaag de dag dat is voornamelijk Figma. De interface van Figma is gewoon veel makkelijker om te gebruiken dan die in photoshop en is bijna gelijk aan hoe je het moet doen in css. Zelfs de auto-layout is hetzelfde als flexbox. Ook de variabele kleuren komen overeen met die van css. In ieder geval de manier ervan.

Vasilis zei toen tegen hem:  photoshop gebruikte deden wij dingen die nog niet mogelijk waren op het web.

Tailwind en nu hebben we AI, figma -> web development omgeving is dit nu.

**Display grid**
Kijk niet naar pixels maar kijk wat de ratio is van elkaar. Daarbij zou je css grid moeten gebruiken 1/3,2/3 en 3/3 etc. -> grid-template-columns

`.fancy-text {
display:grid;
grid-template-columns: 2fr 3fr auto 1fr;
}

h1 {
grid-column: 2/4}
p {grid-column: 3/4}`

Het past zich aan op basis van het scherm en een max-width aan de paragraaf geven. Dit is dus mooier op een groot scherm, maar niet op mobiel want te weinig ruimte.

**Animation**
Je kan ook animaties laten zien in stappen in plaats van ease-in etc en dat doe je met:
`animation: stop-motion 3s steps(31 , end) infinite`

De achtergrond is een lange strip met fases. Dan op basis van aantal stappen vul je de animatie in. Als je het dan niet zo doet en alleen linear gebruikt, dan gaat hij als een afbeelding werken en dat is dan niet wat je wilt.

mix-blend-mode: difference; -->  inverts de kleuren

**Sub grid**
[De blog hierover](https://9elements.com/blog/building-a-multi-stage-timetable-with-modern-css-using-grid-subgrid-round-and-mod/)
Laten groeien van blokken ten aanzicht van andere blokken als je bijvoorbeeld een tijdschema hebt. en eentje heeft 3 activiteiten in een uur en de ander is een blok van een uur.

subgrid gebruik je dan om de items te displayen - als de ene rij groeit dan groeien de andere mee.
grid-template-rows: subgrid;

In de blog staat hier meer over beschreven.

timetable head toevoegen, zodat je een sticky kan gebruiken deze staat dan direct boven de timetable body.


**first line selector **
Daarmee selecteer je dan de eerste line van de tekst die in beeld is.
--> first-line net als first-child selector

**view transitions**
Tussen verschillende pagina's een transition, van de ene en de andere pagina te switchen binnen hetzelfde scherm

## Robbert Broersma + Yolijn van der Kolk 12 maart
Van bedrijf Frameless 
**FF formulieren maken met NL Design System richtlijnen**

**Tips formulieren maken:**
**Opbouw van formulier:**
* Introductie tekst --> wat kunnen ze verwachten
* Informatie vragen die nodig is --> Dus niet vragen naar onnodige gegevebs.
* Gebruiker kan voor een inzending de ingevoerde waardes controleren, wijzigen of ongedaan maken
* Na volgende of verzenden verschijnt een samenvatting van alle fouten
* Na verzenden een duidelijke bevestiging

Uitlijnen aan een kant zodat het overzichtelijk en makkelijk te scannen zijn.

Een blok met meldingen bovenin de formulier, zodat er een opsomming is voor de gebruiker om te zien wat ze fout hebben gedaan.
Bovenin omdat zodra je weer tabt dat je bij de eerst volgende input fields terecht komt.

Een tussentijds opslaan button, zodat je het wegens redenen kan opslaan. 

Een printbutton voor mensen die het willen printen.

**Inhoud van een formulier**
* Alleen informatie vragen die nodig is
* Verplichte velden goed aangeven
* Uitleggen waarom specifieke informatie nodig is
* Niet info twee keer vragen
* geen jargon of gekke afkortingen gebruiken

**Componenten**
* Componenten gebruiken die al goed zijn, goed duidelijke contrasten, met een juiste achtergrondkleur
* Subtiele tekste als beschrijvingen en van de placeholder moet voldoende contrast hebben
* 44px 44px id gebruiksvriendelijker voor de componenten --> checkboxes min-width en min-height op die componenten aangeven in de css


**Design van het formulier**
* Staan buttons aan het eind van de regel zoals volgende, plaats de buttons aan het begin van de regel
* De voortgang wordt getoond boven het formulier in tekst stap 2 van 4
* De navigatie (volgende, vorige, annuleren) in consistent in elke stap
* Het is duidelijk in welke stap het formulier daadwerkelijk wordt verzonden --> Zet alle buttons onderin in een list, andere label etc
* Elk invoerveld heeft een zichtbaar label dat boven het veld staat 
* Er staat verplicht en niet verplicht bij. Beter niet verplicht

**Flow van het formulier**
* Staat heb op een logische volgorde?
* Zijn er meerder contactmogelijkheden om hulp te krijgen, e-mail, chat, telefoon
* Wordt het op meerdere plekken aangeboden
* voortgang getoodn boven het formulier in tekst bijvoorbeeld stap 2 van 4.

**Label**
* Label linken aan input
* Juiste termen in de labels geen afkortingen en jargon --> zet uitleg buiten de label
* Andere code voor een label zoals aria-label="" 
* describedby: verschillende id's aan meegeven. als memo --> ariaerrormessage? wordt niet helemaal ondersteund. (aria-describedby="idEen idTwee"

**Makkelijker invullen**
* Als gebruiker is ingelogd wordt bekende gegevens al ingevuld
* Knippen en plakken overal laten toestaan
* Controleer of je browser autocomplet toestaat 

**Beschrijvingen**
* Belangrijke uitleg zichtbaar
* Extra uitleg bij een formulier zijn gekoppeld met aria-describedby op het formulier element, zoals <input> of <select> 
- Beschijf foutmedlingen
- Feedback zoals "42 van de 100 tekend" of "Je wachtwoord voldoet aan de eisen"
* Zet foutmelding voor invoerveld voor de screenreader
* Als het complexe vragen zijn maak er dan een meerstaps formulier van
* aria-describedby voor een radio/checkbox zet het op de fieldset

**Controleren**
* Laatste stap samenvatting met ingevoerde gegevens
* Mogelijkheid om het te wijzigen of controleren of ongedaan maken
* voorkom met <bdi translate="no"> dat de gebruiker zelf heeft ingevoerd, wordt vertaald. --> zet je alleen om de ingevulde informatie 

inline-size en block-size gebruiken in plaats van width en height.

**Bevestiging**
* Gewoon een duidelijke bevestiging geven of verwijzen waar het te vinden is

**Validatie**
* De regels van onvoerveld moet vooraf duidelijk zijn, welke tekens en hoelang een tekst mag zijn
* Boven formulier aangeven wat verplicht is en niet-verplichte is
* geen onnodige minimum en maximum tekens
* Invalid wacht tot de gebruiker klaar is.

**design foutmelding**
* Een duidelijk icoon wat duidelijk is 

**Toetsenbord**
* Doorloop het formulier met een toetsenbord
* elk invoerveld elke button moet beriekbaar zijn met tab toets
* Tabvolgorde moet logisch zijn
* focus indicator moet zichtbaar zijn

Tab door je hele formulier heen!!!!!!!

**Screenreader**
* Label van het veld wordt voorgelezen als het veld gefcused krijgt
* De beschrijving wordt voorgelezen als het veld focus krijgt
* verplichte velden aangeduid voor het lezen
* foutmeldingen en feedback onderbreken de gebruiker niet bij het invullen
role status role is blur gebruiker in plaats van aria-live polite

* Positieve status berichten sturen zoals formulier verzonden + bevestiging van verzonden formulier

* Foutmeldingen voorgelezen worden
* Foutmelding legt uit wat er opgelost moet worden


## Rosa - 2 april 2026
**Hackers united**
Zij heeft 10 jaar geleden deze minor gedaan.

**Alternative infrastructure**
Eigen server hosten.

Ze maakt coole dingen zelf zoals een syntasizer. Eerste hands-on ervaring met hardware, servers, websites en networking kan creeeren.
Skill sharing. -> DIY DIWO

Planned obsolenscd werkt reperatie en hacken actief tegen, enige optie lijkt nieuwe kopen. Grotere afhankelijkheid.
* grotere afhankelijkheid van big tech.
* Niet alleen consument maar ook als producent, en ook de overheid.
* 

Waar leeft je website -> de cloud, maar het zijn gewoon gebouwen. 

**Kan het ook anders?**
Ja. 
* Raspberry pi -> low tech magazine.
* Rosa travelling server -> eentje waarmee je kan samenwrken
* Eco-driven server, je moet actief onderdeel aan deelnemen om erbij te horen

Server: Een computer waar je je html bestand opzet en vanuit iets anders dan bij kan komen. Een computer en een server.

Door te kiezen voor oude hardware, ga je anders nadenken over je maak proces. 

Het heeft impact op de keuze in frameweorks, en de snufjes html/css/javascript.
Static site generator --> minder impact op server, leesbare code, if all fails hebben we de markdown nog!


* linux --> hardcore kant
* yuno host --> kan je makkelijk een webserver kunnen maken

Zelf hosten: 
- Git (gitea, forgejo)
- Messaging platform (zulip, libera chat)
- je eigen websites 
- een radio show? icecast2!

LAG social evening elke vrijdagavond in Amsterdam --> Vondelpark in de buurt.
Elke donderdag avond in Rotterdam.

## Johan Huijkman 9 april
Voorheen werkzaam in Q42. 
**Stichting Accessibility**
Je gaat het pas zien als je het doorhebt en je hoort het pas als je luistert.

Hij liet iets horen wat heel snel afspeelt. Het leek op de manier waarop je iets afrekent bij bol.com via de screenreader. Maar het duurt wel heel lang. Maar het was de homepage van bol.com.

9292 -> opende voor hem zijn ogen omdat het totaal niet goed was wat hij had gemaakt.

4 basisprincipes wcag:
- Perceivable
- Operable
- Understandable
- Robust

Er zit een enorme focus met een visuele beperking, veel meer dan laaggeletterde. Het is een handig hulpmiddel, maar het is niet het enige wat je nodig hebt. Je kan het je anders interpeteren, en daar kan je heel erg de mist mee ingaan.

Als het niet belangrijk is voor de inhoud kan je het als decoratief bestempelen, en dan kan je het beter leeg laten. De alt attribuut heb je nodig, maar je kan hem wel gewoon leeg laten.

Je hoeft niet extra knoppen te maken om iets over te slaan, dit zorgt alleen maar voor extra elementen die worden voorgelezen. 

H zorgt dat je met de screenreader van kop naar kop te gaan. Rik gaat vaak van kop naar kop.

De oplossingen die je verzint, verzin je voor jezelf, dus eigenlijk moet je er samen met iemand naar kijken. 

_Martijn:_
_- Wat maakt het voor hem moeilijk?_
_Hij heeft trillende ogen, het kost hem veel energie om concentratie bij lange teksten te houden._
_Hij bekijkt alles uitvergroot en daar lijkt de site niet voor gebouwd te zijn._

_- Wat heeft hij nodig?_
_Een menu die aan de kant gaat. Iets wat gebouwd is om extra uitvergroot te worden, wat daarop reageerd._
_Nog meer dan responsive dan responsive._


_Websites worden vaak getest op 200% maar wat voor de mensen die nog meer moeten inzoomen. In en uitsliden. Informatie die wat meer bij elkaar moet meer bij elkaar te zetten._ 

Er zijn snelfuncties binnen een screenreader, daar moet je hem op wijzen en niet opnieuw te bedenken. 

_Naduah:_
_- Wat maakt het voor haar moeilijk?_
_Artritis en hypermobiliteit, felle kleuren triggert migraine. Veel info door elkaar is te veel moeite, veel moet zoeken en veel moet klikken dan krijgt ze last van haar handen. _

_- Wat heeft hij nodig?_
_Duidelijke lijnen in de website. Met niet te veel klikken. Ervoor zorgen dat er een darkmode is of de mogelijkheid om het aan te passen. _

_Guido:_
_- Wat maakt het voor haar moeilijk?_
_Visuele en audio prikkels het komt allemaal veel te hard binnen. Het wordt dan ervaren als overlast._ 

_- Wat heeft hij nodig?_
_Concreetheid, duidelijkheid met het invullen van inputs. Geen poespas. Voorspelbaarheid, een vast patroon._

Je moet geen aannames nemen over wat een gebruiker wilt. 

## Kevin Powell - new css toolkit 16 april 2026
- smashing workshop aantekeningen 

[New-css-toolkit-2026.kevinpowell.co](http://new-css-toolkit-2026.kevinpowell.co/) 

https://codepen.io/editor/kevinpowell/pen/019d6d9a-4d05-760a-91e2-94c70204ef29/a21c2c7befc44cf24454abe89fff7a58 
- Command p 

Support check: [Caniuse.com](http://caniuse.com/)   

Baseline is al 2 jaar beschikbaar 
Widely available is minder dan 2 jaar available 

Nesting:
- Native css nesting, hoe we het al doen - he kan je media query ook nesten 
- &:: kan zorgen voor een specificity probleem, het is dezelfde specificity als de parent

is()/where(): 
Je kan alles selecteren binnen de ()
:Where() is hetzelfde maar dan zonder specificity 
- Je kan hier ook in nesten

@layers:
Create own cascade in stylesheet 
- Je kan verschillende prioriteiten ermee definiëren.
- Base layer general styles h1 p etc.
- Component layer zoals buttons Enzo
De order is belangrijk, base, layout, components
Laatste laag is belangrijkste 

@layer reset, base, layout: Dit is de volgorde van de layers.
Je kan dit in de dev tools zien welke als eerste komt. 

Alles wat erbuiten valt wins! En is automatisch de hoogste prioriteit.
- Je kan ze nesten en dat werkt op dezelfde manier 

Don’t use them om te scoren, zoals button layer of card layer

@scope:
It doesn’t come with any specificity like layers.

@scope(//name//) {
}

Je kan het meermaals gebruiken, maar hoe lager je het zet dan overschrijft hij de vorige. 
:scope pseudoclass kan je gebruiken om erin te nesten of de ‘&’ gebruiken.

@scope(article) to figure {
	img{}
} 
“bekijk alle afbeeldingen binnen een article, maar niet als het binnen een figure is dan niet” Oftewel to the figure and move on. 

GRID
Grid-column-end is handiger om vanaf dat punt te tellen dus dan vanaf  -1.
Je zou overal grid voor kunnen gebruiken

Intrinsic sizes is wat de browser denkt hoe groot het zou moeten worden.

Grid-auto-flow, hier worden rijen en columns mee gemaakt

grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); om een soort van intrinsic size te krijgen, maar dan met grid

grid-template-columns: repeat(auto-fill, minmax(min(450px, 100%), 1fr)); Je kan er een min in zetten om het zo ook responsive te houden zodra het kleiner wordt dan 450px

Auto-fill or auto-fit
Auto-fill past zich aan de columns en voegt dan leeg ruimte toe om het op te vullen — gebruik om de template evengroot te houden bij bijvoorbeeld cards bij het filteren.
Auto-fit zorgt voor dat hij de hele ruimte opneemt als er niet genoeg elementen zijn


Media queries and why to use pixels instead of rems: 
https://www.joshwcomeau.com/css/surprising-truth-about-pixels-and-accessibility/ 


SUBGRID
Subgrid neemt de grid template over van de parent
Gird-template-columns: subgrid;
De gap neemt hij ook over van de parent, maar kan je overschrijven door het gewoon opnieuw te declareren 
- YOU must span to use grid
grid-column: span 2; —> op de diegene waar je de subgrid op hebt staan.

https://stripe.dev/ —> zij hebben subgrids in subgrids in subgrids.

Als je voor rijen wilt gebruiken en je weet niet hoeveel rows er zijn gebruik dan 99
grid-row: span 99;
En zet hierbij de gap ook daarbij en niet op de parent, want gap zorgt ervoor dat er op elke 99 element een gap komt te staan ondanks dat er niks is.
Of zo —> en dan kan het wel op de parent —>  gap: 0 1rem;


Object-fit: cover; cropt de afbeelding naar de size en squished niet de size van de afbeeldingen.
 - Contain keep de entire image and leave space
- Scale-down is same ass the contain, but only scales down

Gap decorations is coming
chrome://flags/ — experimental en dan kan je nieuwe features testen en zien.

Container queries:
Container-type:; inline-size en size —> deze zet je op de elementen
Dan zet je de @container gaat dan op de parent. 

Limitations: 
Hij kan niet naar zijn eigen grootte kijken, maar juist naar eentje erbuiten, naar de parent van het element.
Intrinsicly sized elements fall apart, dus je kan { flex: 1;} dus je kan daardoor de grootte zien waarin hij groeit.


    border-radius: 8px;
    corner-shape: scoop, bevel, notch, squircle, superellipse(-.6); — voor in de hoekjes om daar, je kan ook meerder doen en je kan het animereren

clamp(De kleinste, ideal value + 1rem, grootste ) 
‘+ 1rem’ dan heeft inzoomen ook impact.

https://utopia.fyi/ 

Masonry — display: grid-lanes; —> voor een soort Pinterest layout 

Dialog
In de html, command="show-modal” commandFor="my-dialog” bij de button —> wat je bij commandFor invult is een id bij het element wat geopend moet worden 


:focus-visible
Op klik is het er niet, maar als je er naar tabt dan is het er wel. Maar bij inputs blijft het wel, het is verder bij buttons Enzo het geval. 

Valid/invalid
Het is bijna hetzelfde als de user-valid alleen wat beter voor het gebruik voor de browser
:valid:not(:placeholder-show):not(:focus) {
}

 - Pattern attribute


Transition-behavior
: allow-discrete; —> is the only one able, voor values om een betere overgang te krijgen

Hiermee kan je display none naar display block animeren.
Transition: display 2s, opacity 2s, overlay;
Transition-behavior: allow-discrete;

&[open] {
	
	@starting-style {
.. it starts here 
		}
}

De order is hier heel belangrijk!!! Starting style moet helemaal onderaan.


    transition: display 2s, opacity 2s, translate 2s;
    transition-behavior: allow-discrete;
    /* from open to this  */
    translate: 0 100%;
    opacity: 0;
    

    &[open]{
      opacity:1;
      translate: 0 0;

      @starting-style {
        opacity: 0;
        translate: 0 -100%;
      }
    }

Popover
&:popover-open {} in plaats van [open]


Scroll-driven-animations
Animation-timeline: view();
Animation-timeline: scroll();

Animation: both; — both betekent als je op 0% bent blijf op 0%

## The web you want - 17 april 2026 

The web you want 

Marleen stikker - open social web
1994 Eerste publieke sociale media platform

De grote baden bepalen wat en hoe onze toekomst eruit gaan zien (bazen van facebook etc) 

What’s at stake: 
- Dat apparaten meekijken en meeluisteren
- leefbare planeet 
- Strategische autonomie 
- Democratische rechtsorde 
- Mentale gezondheid 

We weten ook hoe het werkt, dat we verslaafd raken aan bepaalde patronen, die problemen zijn door ons gedesigned 

Hoe? 
Reguleren is the key, 
tegen misleidende algoritmes 

Het zijn de ethieken van musk en niet een neutrale value 

Hidde de Vries  - a web that serves us all

Ze voorspellen dat in 2030 dat we het dubbele aan hectare voor de servers etc hebben dan nu 

Web sustainability guidelines - 

Website size is a choice, je zou je hero image weg kunnen laten maar is technisch gezien makkelijker 

We need to be Ethical en morally aware 
Dark patterns on the web

Accessibility 

Web needs to be fun not like all perfume sites 

Sanne Peters - a kinder and gentler web 

The web is everywhere and it’s forced on you

It should be easy safe and pleasant 

Expand your worldview, learn about other peoples lives xperiences 
- talk to people
- Lees boeken
- Bekijk een film 
- Gather a network and people who can help you or motivate you
- Go help others and achieve their great ideas

Justus 
Studio gibly films
The is specifiek 
A is variabel 


Niels 
Crazy dingen met flamethrowers en lasers 

## Hans de Zwart - 21 mei 2026
**Privacy **
- Eerst op een rij staan of je iets te verbergen hebt.

Wat is privacy eigenlijk?
3 elementen
- Individueel recht, met rust gelaten worden, jezelf kunnen zijn.
- Sociaal recht, in elke context anders wil kunnen zijn.
- Een democratische noodzaak, autonoom je mening kunnen vormen.

Wat je wel en niet wilt delen verschilt per context. Bijvoorbeeld bij de dokter deel je andere dingen.

Helen Nissenbaum: privacy moet je zien als contextuele integriteit - Er worden geen onverwachte dingen gedeeld met onverwachte partijen.

Het gaat dus ook over controle.. 

Never reveal your identity, want soms weet je niet wat er mee gevraagd/ bedoelt wordt

AVG - eigenlijk common sense over hoe je met elkaar om zou moeten gaan. Geld over alles wat met personen te maken heeft.
IP wordt gezien als persoonsgegevens.

Je moet een reden(grondslag) hebben om het te gebruiken
- Toestemming, die moeten vrij en geïnformeerd zijn en kan worden ingetrokken.
- Noodzakelijk voor het uitvoeren van een overeenkomst 
- Wettelijk verplicht
- Bij een vitaal belang
- Bij een algemeen belang voor het openbaar gezag
- Bij een gerechtvaardigd belang

Daarbij geldt doelbinding, je mag data gebruiken voor dat doel en niks anders. 

Je hebt rechten:
- Je mag je gegevens inzien, corrigeren en aanvullen
- Recht op vergetelheid
- Je mag je data meenemen naar een andere partij
- Door de avg is data over personen niet alleen een asset
- Data over personen is ook een liability
- om aan de wet te voldoen moet je een stratgie toepassen van dataminimalisatie.

**Privacy by design**
- vaak met cryptografie en slimme algoritmische oplossingen - hashes, blind signatures
-

strategieen:
- minimise 
- sperate
- abstract
- hide

- inform
- control
- demonstrate
- enforce

**Privacy op het web**
iets over addblockers


## Bezoek aan Q42 - 29 mei 2026

Bouwt digitale producten die het leven van mensen slimmer, beter en leuker maken 
Voor bedrijven zoals: 
- HEMA 
- De mol
- Efteling
- KLM 
- Rijksmuseum
- Philips hue backend 
- Hitster 
Daarvoor diverse spints dat is per bedrijf anders 

“Happy place for nerds” 

Flora design system- a sustainable system for greenchoice 
1. Briefing een systeem een taal meerdere teams 
Consistency en efficiency 



1. Interdisciplinary werken
Design system en Front end Assesment en dan opdelen in eigen framework voor maturity en vertaald naar een roadmap.
- huidige niveau naar gewenst niveau en dan hoe kunnen zij dit bereiken en hoelang gaat dit duren om die maturity te bereiken
Mental model: zelfde taal spreken
￼![alt](
<img width="3024" height="4032" alt="Q42" src="https://github.com/user-attachments/assets/79ccbaa0-0577-48a1-a631-21494782619e" />
)


1. Grote klanten

Meer stakeholders en afhankelijkheden, beslissingen nemen kost tijd
Wees zelfverzekerd en n geef aan dat ze ons moeten vertrouwen 
Veel houden aan regels en wetten, brand guidelines en bedrijfsprotecollen 

1. Werken met ai
Waar veranderingen zijn liggen ook vaak kansen. Content generatie gaat snel en soepel, als je het als een peuter behandelt voorbeeld doet volgen 

Wanneer?
- programming voor debuggen
- Rubberducking gebruikt het als sparringpartner om tot nieuwe ideeen en inzichten te komen 
- Als het herhaaldelijk werk is, niet steeds de nieuwe features te herhalen
- Als controle op abstracte onderwerpen, security performance onderliggende functionaliteiten van tools en frameworks
- Boring stuff, documentatie change logs commit message plannen uitschrijven 
Claude 
Opus4.7

Niet: 
- als het creativiteit vereist, een nieuwe feature of een component zeek specifiek aan situaties of portalen 
- Als je zelf niet weet wat er gebeurd, laat het niet een hele feature bouwen zonder dat je weet wat er gaande is 
- Fun stuff, je kiest een beroep voor een reden wordt niet lui

1. A tot y - accessibility 

Hoog in prioriteit?
- make the bound as small as possible, 

- Don’t reinvent the wheel 
Embla carrousel goed voor carousellen 
Altijd een goede solide basis hebben
- remove every excuse 
Doe een audit en voorkom hoge boetes, dus eigenlijk een stok achter de deur 

## Bezoek aan Voorhoede - 4 juni 2026

Mix blend modesss wel cool 

Video’s/gif doorsturen naar een klant werkt vaak beter dan een afbeelding zelf.

Veel uitleggen maar niet te veel uitleggen. 

Apart html element <ruby> voor Japanse tekens 


Nl design system 
Manier om een design system mee te bouwen 

Offline first 
PWA progressive web app, het nabootsen van app gedrag op het web 
- Offline zie je gecachede content en als je dan online bent dan kan je het synchroniseren 
1. Kernprincipes:
- geen verbinding 
- Lokaal opslaan later synced
2. Gebruikersvoorwaarden
- altijd toegang vliegtuig/buitengebied 
- Snellere interface geen wachttijd 
- Besparing op data 
3. Uitdagingen en oplossingen 
- conflictbeheer -> wie heeft autoriteit
- Slimmer caching en data pruning 
- Duidelijke sync status- feedback 
4. Wanneer kiezen?
- slechte connectiviteit verwacht
- Kritieke data toegang 
- Productiviteit en field tools 

Proces tussen je web en de connectie plaatsen 

3 webtechnologien: 
- servers workers en caching 
Intelligente tussenlaag voor netwerkverzoeken
- Local storage en databases 
IndexDB voor complexe structure 
- Optional synchronisatieframeworks 
API waar je iets naartoe stuurt 

Slaat op in database maar zodra je dan weer verbinding hebt dan wordt alles gesynchroniseerd 

Implementatie best practice
1. Progressive enhancement 
- Dit kan ook zonder internet 
2. Cache validatie 
3. Background sync
4. Error handling
5. Performance optimization 
- lazy loading 


DLR liftinspedties 

## The web you want dag 2

### Cyd Stumpel 
- Prefers enhanced motion

Open standards op de web. 

Een downside is dat het snel gekopieerd wordt door andere.

The web is a tool. Progressive enhancements. How we implement them.
Example: escalator, if it stops dan kan je alsnog lopen.

Graceful degredation. 

Different strategies

core task, wat is mijn doel om dit te gebruiken.
HTML first - een naam toevoegen bij details name=" " zorgt ervoor dat er maar een tegelijkertijd open gaat.

interpolate: allow-keywords; - kan je van size 0 naar size auto animeren
content-visibility 0.4 allow-descrete

### Sarah
**whimsically**
she misses the old web:
- web rings
- blog rolls
- guestbooks 

Veel mensen bouwen hun eigen sites. sleek and professional
melonland server

Prefers reduced motion ook bij de trails can de muis.

Hoe kan je een persoonlijke fun website accesible maken en is dit per se nodig? 

Ze liet een aantal websites zien gebaseerd op geluid.
Alt text is also part of the art. 
Je eigen alt text selfie

## Johannes Odland
Everthing is breaking and nothing is repaired.

Something that is build to last.
Een camera van vroeger die toen al een hoge resolutie heeft.

## Jeremy Keith
All the way back. To the first website
216 websave colors, #11ff00 was 3 sets of duplicated colors
hwb()/lab()

waarom is een font niet 1-9 en wel 100-900
Je kan verschillende font-weight options hebben.

png is meer performance 
flash movie om vector bestanden te krijgen
