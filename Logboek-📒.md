### Week 1
#### Woensdag 
Ik heb gekozen om de vuurwerkshow te maken. Ik wil hierbij dat de gebruiker de soorten vuurwerk kan instellen met behulp van checkboxes en radiobuttons. Ik ga dus als eerst aan de slag met het triggeren van inputs, waardoor de stijl van de pagina verandert. Deze methode lijkt me vrij krachtig. Een uitdaging wordt waarschijnlijk het gebruik van CSS selectoren in plaats van classes en ID's. Ik ben vanaf het begin gewend om dit te gebruiken.

Vandaag ben ik begonnen met de vuurwerkshow. Ik begon met het programmeren van de pijl. Ik heb hierbij geëxperimenteerd met clip-path om zo de vormen van de pijl te krijgen. Ik ben hier uiteindelijk vanaf gestapt omdat ik niet het gewenste resultaat kon krijgen van de vorm van de pijl. Dit kwam omdat het gebruik van pseudo-classes niet goed gaat in combinatie met een clip-path op de parent. Daarna heb ik geprobeerd om de pijl te maken met pseudo-classes. Dit kwam er een stuk beter uit.

#### Donderdag
Vandaag ben ik begonnen met de animatie van de pijl. Ik heb hierbij geëxperimenteerd met keyframes om de pijl op te laten stijgen. Dit ging best wel goed waarna ik een oké animatie had voor de vuurpijl, maar hier zit nog wel verbetering in. Ik heb hier in het begin gebruik gemaakt van margin om de pijl omhoog en omlaag te laten gaan. Daarna heb ik geëxperimenteerd met de horizontale bewegingen van de pijl en met het draaien van de pijl.

### Week 2 
#### Woensdag 
Vandaag ben ik begonnen met de explosie voor de vuurpijlen. Ik heb hierbij gezocht naar voorbeelden, want ik wist nog niet zo goed hoe ik dit het beste kon uitwerken. Ik kreeg inspiratie waardoor ik `li` elementen heb gebruikt voor de explosie. Hierbij is elk element een andere lijn van de explosie. Daardoor komt de explosie uit in een rondje, omdat elk element verschillend geroteerd wordt. 

Vandaag heb ik ook voor het eerst gewerkt met custom properties. Ik wist aan het begin van dit proces pas dat dit mogelijk is met CSS, dus ik ga proberen hier veel gebruik van te maken, want dit is handig en effectief. Ik heb er al een klein begin mee gemaakt: 

```css
:root {
    --font: 'Roboto', sans-serif;
    --background-light: rgba(255, 255, 255, .2);
    --background-dark: rgba(2,0,36,1);
    --darkmode-text: white;
    --firework-wood: #D4BAA1;
}
```

#### Donderdag 
Vandaag hadden we een college van Sanne over details in ontwerpen. Daarna heb ik doorgewerkt aan mijn eindopdracht. Ik ben verder gegaan met de darkmode van de website, om ervoor de zorgen dat het vuurwerk alleen in dark-mode te zien is. Dit heb ik gedaan door een radiobutton te verstoppen en deze te triggeren met een label. Het was de eerste keer dat ik met deze manier gewerkt heb, dus het was een beetje onderzoeken hoe dit precies in zijn werk ging met de selectoren.

### Week 3
#### Woensdag
Vandaag ben ik begonnen met het refactoren van mijn code. Ik heb veel classes, id's en `position: 'absolute'` gebruikt en het is beter om dit op te schonen en wat netter te coderen. Daarna heb ik mijn Readme en Wiki bijgewerkt. Daarna ben ik verder gegaan met de explosie die ik van kleur wil veranderen. Ik heb hier geprobeerd om met `radiobuttons` de custom properties aan de passen op deze manier:

```css
#blue:checked ~ * {
    --expl: blue;
}

#red:checked ~ * {
    --expl: red;
}

#yellow:checked ~ * {
    --expl: yellow;
}
```

Dit werkte niet zoals verwacht. Achteraf werkte dit niet omdat de radiobutton niet bovenaan de pagina stond, waardoor de custom property voor de explosies niet werd verandert. Hier kwam ik achter na hulp van Sanne. 


#### Donderdag
Vandaag heb ik met behulp van Sanne de verschillende kleuren pijlen voor elkaar gekregen. Daarna ben ik verder gegaan met alle onnodige ID's, classes en `position: absolute` te verwijderen. Ik heb het voor elkaar gekregen om alleen de CSS selectoren te te gebruiken in plaats van ID's en classes. Verder heb ik nu alleen nog maar `position: absolute` op de pijlen, voor het grid heb ik `display: grid` gebruikt. Ik ben heel blij dat dit gelukt is, omdat ik nog nooit een project heb gemaakt waarbij ik geen onnodige classes en ID's heb gebruikt. 

Daarna heb ik aanpassingen gedaan aan de pijl en de animatie. De animatie zorgt er nu voor dat de pijl twee rondjes draait voordat deze explodeert. 

### Week 4
#### Woensdag
Vandaag ben ik begonnen met het aanpassen van de aansteek knop. Ik wil hiervan een aansteker maker die de vuurpijl aansteekt. Hiervoor heb ik gedeeltelijk een clip-path toegevoegd. Voor het begin van dit vak had ik nog nooit met clip-path gewerkt, dus dat is wel een eye-opener. Ik heb met verschillende span elementen in een label de elementen van de aansteker gemaakt. Ik heb hier ook een gradient opgezet voor de achtergrond. Hierdoor krijgt de aansteker een iets realistischere uitstraling. Ik wist niet dat gradients zo veel mogelijkheden had, dus hier ga ik in de toekomst zeker meer mee doen. 

Ik heb ook toegevoegd dat als de gebruiker zijn of haar `prefers-color-scheme` op dark heeft dat het vuurwerk al te zien is. Eerst moest de gebruiker toggelen door middle van een button, waardoor het scherm licht of donker werd.

Verder heb ik vandaag een realistischere vuurpijl gemaakt met clip-path. Ook heb ik gemixte explosie kleuren toegevoegd. Dit heb ik gedaan met `nth-of-type(3n+1)`. Ik wist niet dat dit een optie was in CSS, dus het was de eerste keer dat ik dit gebruikte. Ook is de pagina nu grotendeels responsive. Dit heb ik te danken aan dat ik vorige week de code gerefactored heb, waardoor het project nu gebruik maakt van een grid. 

#### Donderdag + terugblik
Vandaag heb ik het eindgesprek.

Ik ben helaas vergeten om screenshots te maken van mijn proces. Ik kan dus niet laten zien hoe mijn design is verandert ten opzichte van het begin van het project. 

Tijdens dit vak heb ik veel nieuwe technieken van CSS ingezien, bijvoorbeeld clip-path, custom properties, gradients, CSS selectoren, prefers-color-scheme en :checked elementen. Vooral custom properties en gradients zijn twee technieken waar ik in de toekomst meer over wil leren en meer wil gebruiken. 

### Bronnen 
- https://developer.mozilla.org/en-US/docs/Web/CSS/clip-path
- Clip path generator: https://bennettfeely.com/clippy/