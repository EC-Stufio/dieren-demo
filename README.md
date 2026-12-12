# Dierenwinkel-app demo

Een klikbare demo van een app voor een dierenwinkel of een webshop met dierenvoeding, gemaakt door Stufio: `index.html` met de foto's in de map `fotos`.

Het idee: de hele winkel in een eigen app, en omdat klanten steeds hetzelfde opnieuw kopen, herinnert de app ze vlak voordat het voer of het vlooienmiddel op is. Opnieuw bestellen gaat met één tik, ook vanuit de melding.

De app opent in de winkel (tabblad Winkel), met bovenaan één kaart met wat het eerst nodig is. Alle herinneringen staan op het tweede tabblad, Vandaag; daarna komen Mijn dieren en Account.

Een bezoeker kan naam en kleur zelf aanpassen: op een pc links naast de telefoon, op een telefoon met de knop Pas aan of onder Account. Het adres past zich dan aan, zodat de link hetzelfde laat zien. Je kunt het ook zelf in het adres zetten:

- `?dierenhuis` is een korte link voor een bedrijf uit de lijst `BEDRIJVEN` in `index.html`; een woord dat daar niet in staat wordt zelf de naam (`?pluis` wordt Pluis)
- `?bedrijf=Naam` zet de naam van het bedrijf in de app
- `&kleur=0a6e8a` zet de huiskleur (zes tekens, zonder #)

Een paar tellen na het openen komt de eerste melding vanzelf. Meer meldingen: op een pc met de knop Toon een melding, op een telefoon met het belletje op Vandaag of de knop onder Account.

Klant Sanne, haar hond Max en kat Luna, de producten en de prijzen zijn verzonnen. De verpakkingen tekent de pagina zelf, zonder merken. De twee foto's komen van Wikimedia Commons; de makers en licenties staan onderaan elk scherm in de app en bij het fotoblok in `index.html`.

## Een bedrijf toevoegen

Zet één regel in de lijst `BEDRIJVEN` in `index.html`:

```js
dierenhuis: { naam: 'Dierenhuis Voorbeeld', kleur: '#0a6e8a' },
```

- het woord vooraan wordt de korte link: `.../?dierenhuis`
- `kleur` mag weg
- een eigen icoon zet je onder hetzelfde woord in `LOGO`; gebruik het alleen als voorbeeld in de link voor dat bedrijf zelf
- bij een bedrijf uit de lijst zegt de demo er vanzelf bij dat de naam (en het logo) alleen als voorbeeld in de app staan

Zonder regel in de lijst werkt het ook: `?bedrijf=Naam&kleur=0a6e8a`.
