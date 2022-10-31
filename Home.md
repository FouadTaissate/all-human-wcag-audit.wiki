Welcome to the all-human-wcag-audit wiki!

Voor dit project ga ik de website kruidvat.nl testen op toegankelijkheid voor mensen met een beperking.

Hieronder zie je de lighthouse score van de website van kruidvat:

![image](https://user-images.githubusercontent.com/112860051/198895193-df04d656-986d-49ee-9299-222ff4c71e1c.png)



**Best practices**

[user-scalable="no"] is used in the <meta name="viewport"> element or the [maximum-scale] attribute is less than 5.

[user-scalable="no"] wordt gebruikt in de <meta name="viewport"> element of de [maximum-scale] attribuut is minder dan 5.

**Contrast**

Background and foreground colors do not have a sufficient contrast ratio.

Achter- en voorgrond kleuren hebben een te lage contrast ratio.
Een voorbeeld hiervan is dit:

![image](https://user-images.githubusercontent.com/112860051/199031860-adcfecb5-9cb8-408f-a13d-0091055f0094.png)

Zoals je ziet is het woord 'mondverzorging' moeilijk te lezen zodra het door het plaatje heen gaat.

**Names and Labels**

Links do not have a discernible name.

Links hebben geen waarneembare naam.

**Navigation**

Heading elements are not in a sequentially-descending order.

Kopelementen staan ​​niet in een sequentieel aflopende volgorde.

### Keyboard navigatie test
Het is aangegeven met een zwart met wit randje waar je op het moment bent en het is moeilijk te navigeren van links naar rechts. Je raakt heel makkelijk kwijt waar je op het moment op de website zit en op sommige plekken zit het randje dwars door iets anders heen of wordt het afgekapt. Onder in de website heeft het een veel lichter achtergrondkleur, dus daar is het wel goed zichtbaar.

### Screen reader test
Er waren meerdere keren dat ik alleen koppeling of knop te horen kreeg zonder te weten waar mij dat heen zou leiden. Dit maakt het lastig om de site te navigeren. De foto's die steeds verplaatsen met knoppen is het lastig langs te komen met een screen-reader. Hij komt een soort van vast te zitten, je komt er uiteindelijk wel langs maar het is wel onnodig veel moeite. Als je met je muis over de menu houdt en het menu verschijnt, dan gaat het ook over dat inhoud heen.

### Interactive elements
Op de meeste knoppen kan je zien dat je er met je muis eroverheen hovert. Alleen in het kopje "meer" kan je niet erg duidelijk zien wat je selecteert.

### Headings and landmarks
Er wordt gebruik gemaakt van `<main>` en `<nav>` elementen.
Er wordt gebruik gemaakt van `<h6>` tot en met `<h2>` maar niet van `<h1>`. Niet alle headers worden op goede volgorde gebruikt, er worden nummers overgeslagen.

