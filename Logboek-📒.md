### Week 1
#### Woensdag 
Ik heb gekozen om de vuurwerkshow te maken. Ik wil hierbij dat de gebruiker de soorten vuurwerk kan instellen met behulp van checkboxes en radiobuttons. Vandaag ben ik begonnen met de vuurwerkshow. Ik begon met het programmeren van de pijl. Ik heb hierbij geëxperimenteerd met clip-path om zo de vormen van de pijl te krijgen. Ik ben hier uiteindelijk vanaf gestapt omdat ik niet het gewenste resultaat kon krijgen van de vorm van de pijl. Daarna heb ik geprobeerd om de pijl te maken met pseudo-classes. Dit kwam er een stuk beter uit.

#### Donderdag
Vandaag ben ik begonnen met de animatie van de pijl. Ik heb hierbij geëxperimenteerd met keyframes om de pijl op te laten stijgen. Dit ging best wel goed waarna ik een oké animatie had voor de vuurpijl, maar hier zit nog wel verbetering in.

### Week 2 
#### Woensdag 
Vandaag ben ik begonnen met de explosie voor de vuurpijlen. Ik heb hierbij gezocht naar voorbeelden, want ik wist nog niet zo goed hoe ik dit het beste kon uitwerken. 

#### Donderdag 
Vandaag hadden we een college van Sanne over details in ontwerpen. Daarna heb ik doorgewerkt aan mijn eindopdracht. Ik ben verder gegaan met de darkmode van de website, om ervoor de zorgen dat het vuurwerk alleen in dark-mode te zien is.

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

Dit werkte niet zoals verwacht. 


#### Donderdag
Vandaag heb ik met behulp van Sanne de verschillende kleuren pijlen voor elkaar gekregen. Daarna ben ik verder gegaan met alle onnodige ID's, classes en `position: absolute` te verwijderen. Ik heb het voor elkaar gekregen om alleen de CSS selectoren te te gebruiken in plaats van ID's en classes. Verder heb ik nu alleen nog maar `position: absolute` op de pijlen, voor het grid heb ik `display: grid` gebruikt. 

Daarna heb ik aanpassingen gedaan aan de pijl en de animatie. De animatie zorgt er nu voor dat de pijl twee rondjes maakt. 

### Week 4
#### Woensdag
Vandaag ben ik begonnen met het aanpassen van de aansteek knop. Ik wil hiervan een aansteker maker die de vuurpijl aansteekt. Hiervoor heb ik gedeeltelijk een clip-path toegevoegd. Voor het begin van dit vak had ik nog nooit met clip-path gewerkt, dus dat is wel een eye-opener. 

Verder heb ik vandaag een realistischere vuurpijl gemaakt met clip-path. Ook heb ik gemixte explosie kleuren toegevoegd. Dit heb ik gedaan met `nth-of-type(3n+1)`. Ik wist niet dat dit een optie was in CSS, dus het was de eerste keer dat ik dit gebruikte.

### Bronnen 
- https://developer.mozilla.org/en-US/docs/Web/CSS/clip-path
- Clip path generator: https://bennettfeely.com/clippy/