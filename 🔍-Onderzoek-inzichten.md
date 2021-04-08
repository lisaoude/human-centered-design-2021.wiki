[🏠 Home](https://github.com/lisaoude/human-centered-design-2021/wiki)  

</br>  

#### Vorige
[🧪 Wat gaan we testen?](https://github.com/lisaoude/human-centered-design-2021/wiki/%F0%9F%A7%AA-Wat-gaan-we-testen%3F)  

---

## 🖥️ Hoe kun je remote testen?
### Algemeen
- Online link naar een test klaar hebben staan
- Duidelijke vragen opstellen
- Test plan opstellen
- Vragen om het scherm te delen zodat we kunnen meekijken (lukt dit Roger zelf?)
- Eventueel webcam aanzetten 

---

### Bron 1:
Werken in het buitenland: interviews op afstand. (2019, 6 november). Geraadpleegd op 7 april 2021, van https://www.globaljobbing.nl/werken-buitenland-interviews-op-afstand/

In dit artikel wordt gesproken over tips voor het afnemen van interviews wanneer de ander zich in het buitenland bevindt. Deze tips zijn ook goed toe te passen op testen op afstand. Er worden in dit artikel een aantal praktische zaken behandeld, zoals een rustige omgeving voor zowel de interviewer als de participant. Ook wordt hier genoemd dat het fijn is om een rustiger achtergrond te hebben wanneer je gaat videobellen. Op deze manier kan de participant niet afgeleid worden.

Binnen onze situatie, waarbij er wordt getest met een persoon met slecht zicht, is het daarnaast ook van groot belang dat er één of een aantal personen worden aangewezen welke Roger te woord zal staan. Op deze manier is het voor Roger duidelijk naar wie hij kan luisteren tijdens de testen en geeft dit geen verdere verwarring. 

---

### Bron 2:
Walinga, S. (2020, 19 maart). Zo doe je telefonische interviews als een pro - Sjoerd Walinga. Geraadpleegd op 7 april 2021, van https://medium.com/@sjoerdwalinga/zo-doe-je-telefonische-interviews-als-een-pro-d4d2813c2cf4

In dit artikel wordt benoemd dat het handig om te checken of dingen als screensharing werken. Ook wordt er benoemd dat het handig is om het gesprek op te nemen. Vervolgens wordt er beschreven dat het handig is om jezelf even voor te stellen en het doel van het interview te benoemen (let op: geen vaktermen!).

Binnen onze situatie is het van belang dat Roger zijn scherm met ons kan delen, inclusief geluid, zodat wij kunnen zien wat de screenreader doet als hij de website uitleest en we kunnen horen wat deze zegt. Ook het gesprek opnemen is voor ons ontzettend handig, zo kunnen we naderhand terugkijken hoe het is verlopen en kunnen we onze aandacht vestigen op Roger in plaats van tegelijkertijd uitvoerig notuleren. 
Roger weet in grote lijnen waar het onderzoek voor is, maar het is wel fijn om dit even te benoemen. Ook is het handig om de testen kort toe te lichten.

---

## ⌨️ Keyboard accessibility
Slechtziende mensen zullen naast het gebruik van een screen reader ook vaak gebruik maken van hun toetsenbord om binnen een website te kunnen navigeren. 

### Bron 1:
WebAIM: Keyboard Accessibility. (2020, 10 november). Geraadpleegd op 7 april 2021, van https://webaim.org/techniques/keyboard/

Op de bovenstaande website worden de meest voorkomende online interacties met het toetsenbord besproken.

- Navigeren naar interactieve elementen
  - Tab
  - Tab + shift (terug)
    - Focus state duidelijk weergeven
    - Navigatie logisch opzetten 

- Link
  - Enter (link activeren)

- Button 
  - Enter (button activeren)
  - Spatiebalk (button activeren)
    - Elementen met ARIA role=‘’button’’ moeten geactiveerd kunnen worden met beide bovenstaande toetsen

- Checkbox
  - Spatiebalk (check/uncheck)

- Radio button
  - Pijltjes (optie selecteren)
  - Tab (naar volgende element navigeren)

- Select (dropdown menu)
  - Pijltjes omhoog & omlaag (navigeren binnen menu opties)
  - Spatiebalk (openen menu)

- Slider
  - Pijltjes (stijging of daling van waarde op de slider)
  - Home/End (naar begin of einde springen)
    - Voor dubbele sliders (ipv 1 cijfer kiezen, een bereik kiezen (bijv. Tussen 5 - 7)) Tab & Tab + shift moeten schakelen tussen elk uiteinde

- Menu bar 
  - Pijltjes omhoog & omlaag (vorige/volgende menu optie)
  - Pijltjes links & rechts (uitklappen of inklappen van submenu)
  - Enter (uitklappen van menu of optie selecteren)

- Scroll
  - Pijltjes omhoog & omlaag (scroll verticaal)
  - Pijltjes links & rechts (scroll horizontaal)
  - Spatiebalk (scroll 1x schermgrootte verticaal)
  - Shift + Spatiebalk (zelfde als hierboven, maar dan terug)

--- 

## 📈 Hoe maak je een semantisch correcte tabel in HTML
Een semantisch correcte tabel is belangrijk voor het gebruik van screen readers. Een semantisch correcte tabel ziet er als volgt uit:

```
<table>
    <caption>Things to eat</caption>
    <thead>
        <tr>
            <th>Product</th>
            <th>Price</th>
            <th>Vegan</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>Peach</th>
            <td>1.99 €</td>
            <td>yes</td>
        </tr>
        <tr>
            <th>Cucumber</th>
            <td>0.99 €</td>
            <td>yes</td>
        </tr>
        <tr>
            <th>Cheeseburger</th>
            <td>7.99 €</td>
            <td>no</td>
        </tr>
        <tr>
            <th>Eggplant</th>
            <td>1.35 €</td>
            <td>yes</td>
        </tr>
    </tbody>
</table>
```

De ```<caption>``` tag is belangrijk voor de screen readers. Hierdoor zegt een screen reader het volgende: "Things to eat 3 columns, 5 rows". Verder is het belangrijk om je tabel netjes op te delen in een ```<thead>```, ```<tbody>``` en eventueel ```<tfoot>```.
Een grafiek dat via een image in html is geplaatst kan je het best toelichten met de alt-tekst. Hierdoor kan een screen reader alsnog toelichten wat er staat. Dit vraagt alleen wel om een uitgebreide toelichting van de afbeelding.

N. (z.d.). Tables - Accessibility Introduction. Geraadpleegd op 7 april 2021, van https://a11y-101.com/development/tables

How screen readers navigate data tables - Tink - Léonie Watson. (2020, 28 september). Geraadpleegd op 7 april 2021, van https://tink.uk/how-screen-readers-navigate-data-tables/

---

#### Volgende
[📝 Testplan](https://github.com/lisaoude/human-centered-design-2021/wiki/%F0%9F%93%9D-Testplan)
