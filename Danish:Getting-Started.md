De tre hovedopgaver på en given wiki hjemmeside er at oprette nye artikler, redigere eksisterende artikler, og organisere artikler med kategorier.

[h3]Oprette en artikel[/h3]

At oprette en artikel i en wiki er så simpelt som at finde noget der ikke eksisterer. En wiki formoder at man vil oprette en artikel om et givent emne når nogen søger efter en artikel og der ikke bliver fundet nogen resultater eller klikker på et link til en artikel der ikke eksisterer.

For at tilføje en artikel skal du bruge [strong]Create or Find a Page[/strong] søgeværktøjet i sidebaren for at se om en artikel med den samme titel eksisterer. Hvis den ikke eksisterer kan du oprette den ved at klikke på [strong]Edit[/strong] linket. Når du klikker edit, oprettes artiklen øjebklikkeligt og gøres tilgængelig for andre.

[h3]Tekst formatering[/h3]

Teksten i dine artikler formateres automatisk. Enhver tekst separeret med to linjeskift vil blive indpakket i paragraf tags. For at tilføje din egen formatering, se venligst [[Danish:pMCode Reference]].


[h3]Tilføje links[/h3]

For at tilføje et link til en artikel, skal du bruge dobbelte firkantede klammer, som her:

[code]A mug of &#91;&#91;hot chocolate&#93;&#93; goes great with this sandwich.[/code]

Hvilket ville vise dette:

[em]A mug of [url=#]hot chocolate[/url] goes great with this sandwich.[/em]

Når du klikker på [strong]hot chocolate[/strong] linket, opdager wikien at artiklen ikke eksisterer og giver dig muligheden for at oprette den ved at klikke på edit linket. Hvis hot chocolate artiklen allerede eksisterede ville denne metode automatisk linke til den.

Du kan gøre meget mere med [strong]Wiki Syntaks[/strong], se venligst [[Danish:Wiki Syntax]] sektionen for nærmere detaljer.


[h3]Redigere en Artikel[/h3]

Klik på [strong]edit linket[/strong] for at redigere en artikel. Dette sætter artiklen i "redigerings-mode", hvilket lader dig redigere indholdet direkte her på hjemmesiden. I redigerings-mode er simpel tekst formatering så som [strong]fed[/strong], [em]kursiv[/em], og [u]understreget[/u] håndteret af pMcode, en let-at-huske metode til at stile tekst. Se [[Danish:pMCode Reference]]. Når du er færdig med at redigere, skal du blot klikke [strong]update[/strong] og dine opdateringer publiseres øjeblikkeligt.


[h3]Organisere artikler med kategorier[/h3]

At tildele en artikel en kategori er let opnået med [strong]wiki syntaks[/strong]. For eksempel, for at tildele en artikel kategorien [strong]sandwiches[/strong] skal du klikke på [strong]edit linket[/strong] for at starte artiklens redigerings-mode og tilføje følgende et vilkårigt sted i artiklen:

[code]&#91;&#91;Category:Sandwiches&#93;&#93;[/code]

Dette vil automatisk tildele artiklen til [strong]Sandwiches[/strong] kategorien. Hvis kategorien ikke eksisterer vil wikien automatisk oprette den. For at oprette flere kategorier skal du blot tilføje en ekstra kategori, som her:

[code]&#91;&#91;Category:Sandwiches&#93;&#93;
&#91;&#91;Category:Peanut Butter&#93;&#93;[/code]

Dette vil tildele artiklen til [strong]Sandwiches[/strong] og [strong]Peanut Butter[/strong] kategorierne. Sidst men ikke mindst kan du tilføje underkategorier. For eksempel, lad os antage at du vil oprette en morgenmads underkategori til hoved (også kaldet "forælder") [strong]Sandwiches[/strong] kategori. Følgende ville gøre netop dette:

[code]&#91;&#91;Category:Sandwiches::Morgenmad&#93;&#93;[/code]

Nu er artiklen tildelt til [strong]Sandwiches[/strong] forælder kategorien og [strong]Morgenmad[/strong] underkategorien.

Forsøg venligst at følge det nuværende kategorilayout [[Special:Categories]], og opret ikke en medmindre det virkelig er nødvendigt (ie, du forventer mere end en eller to sider tilføjes til den).

Du kan

Du kan gøre meget mere med [strong]Wiki Syntaks[/strong], se venligst [[Danish:Wiki Syntax]] sektionen for nærmere detaljer.