The specification's type specifies the type of the document, e.g. in informationmodel or norm.

| *Value*  | *Meaning* | *Must also include* | Description |
| :---     | :---      | :---                | :---        |
| NO       | Norm | None | Een norm is bij een officieel standaardisatie instituut ondergebracht en bevat bindende afspraken. Naast het gebruik van normen is NEN 3610 de enige norm waar Geonovum een inhoudelijke verantwoordelijkheid heeft. Het formele beheer en beslissingen worden genomen in de NEN normcommissie 351 240 waar Geonovum  de voorzitter van is.|
| ST       | Standaard | None | Een document met (bindende) afspraken.|
| IM       | Informatiemodel | None | Een standaard waarbij door de term informatiemodel te hanteren wordt aangegeven dat het een abstractie (het model) vormt van de werkelijkheid zoals beschreven binnen een bepaalde sector/domein.  Informatiemodellen zijn een semantische invulling van normen voor sectoren zoals ruimtelijke ordening, kabels en leidingen,  water, etc..|
| PR       | Praktijkrichtlijn | None | Praktijkrichtlijnen zijn producten die informatie geven, vaak met een technisch karakter, die nodig is voor het toepassen van standaarden. Een praktijkrichtlijn hoort altijd bij een standaard/norm.|
| BP       | Best Practice | None | Best Practices zijn vergelijkbaar met prakrijkrichtlijnen. (Niet) normatieve Informatie over het toepassen van standaarden in de prakrijk. Een Best Practice hoort altijd bij een standaard |
| HR       | Handreiking | None | Op zichzelf staande documentatie dat als doel heeft een hulpmiddel te zijn, niet verplichtend maar ondersteunend.|
| WA       | Werkafspraak | None | Legt uit hoe wetgeving moet worden toegepast bij onduidelijkheden, discrepanties of fouten in de standaarden.
| AL       | Algemeen | None | Op zichzelf staande algemene documentatie over standaarden. De documentatie betreft niet een specifieke standaard of onderdeel daarvan, het is ook geen beheerdocumentatie van een specifieke standaard.
| BD       | Beheerdocumentatie | None | Documentatie met betrekking tot het beheerproces van de standaard. Deze documentatie betreft niet een standaard of onderdeel daarvan, zoals een handreiking of werkafspraak.

## Example
```javascript
var respecConfig = {
  specType: "IM",
}
```