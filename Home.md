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



