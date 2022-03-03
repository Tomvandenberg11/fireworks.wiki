## Weekly Nerd 1: Oud studente Sid 

- Freelancer 
- Awwwards beoordelaar 
- Voorheen werkend bij WeTransfer 
- Voorheen werkend bij Matice

Designing as developer
Accessibility
Responsive design 

**Gebruikersonderzoek**
In de praktijk minder belangrijk

**Formulieren**
Bijvoorbeeld warnings en bevestigingen

**Interactie**
Designers ontwerpen meestal geen interacties

Viewmaster website gemaakt. Van de tijdlijn van hun werk. Kleine designs aanpassingen. Websites met Three.js en Wordpress. Gebruik van de plug-in custom fields 



## Weekly Nerd 2: Álvaro Montoro
- Used to be cartoonist for the local newspaper.
- UI manager bij Visa
- Werkend met react voor grote Amerikaanse banken

‘CSS is awesome’ -> used by many languages instead of itself 
CSS for styling, but also for accessibility (color contrast, reduce motion, responsiveness, video subtitles, transformations, ….)

CSS is for coding (automata, small patterns, complex apps, pseudo-random, multimedia)

Clip path and blender mode is not for styling, but for drawing 

> In a world of JavaScript frameworks and over-engineered websites, embrace the simplicity and freshness using plain HTML and CSS

[De Codepen van Alvaro](https://codepen.io/alvaromontoro)

#### Handige CSS props
- Counter
- Counter incremenet
- Counter-reset


## Talk: Bram van Dammen @bramus
- Front end developer
- Eigen bedrijf
- VRT
- Blog [bram.us](bram.us)

The cascade is the algorithm that determines the winner from a group of competitors 

De cascade bepaalt via verschillende stappen:

#### Origin and importance
De origin met een hogere prioriteit heeft een hogere importance.

|       Importance of origins        | 
|:-------------------------------------|
| Transition Declarations                     |
| Important User Agent Declarations                     |
| Important User Declarations                     |
| Important Layers                     |
| Important Author Declarations        |
| Animation Declarations               |
| Normal Author Declarations           |
| Layers          |
| Normal User Declarations |
| Normal User Agent Declarations       |

#### Context 
For normal rules the outer context wins and for important the inner context wins

#### Element attached styles
Alles wat in een style attribute zit is zal winnen

#### Layers 
You get to slice up some styles in several layers. 
The cascade wordt bepaalt bij order of appearance 
``` css
@layer reset {}
@later base {}
@layer components {} 
@layer utilities {} 
```

Utilities wins

Maximaal 1 Anonymous layer

Predefined layer order @layer reset, base, components, utilities. Unaltered styles hebben altijd de hoogste prioriteit

Externe css files kunnen ook in layers gezet worden

#### Specificity 
The declaration met de hoogste specificity wins. 
(A,B,C) id’s, pseudo (bij :is, :not, :has telt de hoogste), normale selectoren. CSS Specificity calculator link, specificity package npm 

#### Order of appearance 
The last one in declaration order wins


## Weekly Nerd 3: Fenna de Wilde 
- oud studente 
- Front end developer
- Bakken & bæk
- Voorheen Build in Amsterdam

Toegankelijkheid is heel belangrijk. Goed voorbeeld is website moooi. 
- altijd focus State
- Focus lock
- Escape voor overlays 
- Cas max width: ch op tekst voor goede leesbaarheid voor alle schermgroottes 
- Preferred reduced motion
- Sliders op tab animeren
- Teksten toevoegen op buttons voor screen reader 

## Talk: Nils Binder
- CSS wizard
- 9elements website: https://9elements.com/
- Nils his blogposts: https://9elements.com/blog/author/nils/

Tijdens de talk van Nils ging hij live coderend laten zien hoe hij een paginadesign van David Carson's magazine ‘Raygun’ bouwde met CSS.

Final CodePen: https://codepen.io/enbee81/pen/dypOZqP?editors=1100

My Personal Website (forgot to show this): https://ichimnetz.com/
