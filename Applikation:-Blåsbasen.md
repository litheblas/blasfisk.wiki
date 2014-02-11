# Auth-backend
Blåsbasen har ett eget backend till Djangos autentisering. Detta backend (om)definierar några metoder som kontrollerar rättigheter eftersom vi inom sektioner och sektionsposter kan sätta just olika rättigheter som medlemmarna ska få.

# Modeller
## Person
`Person` lagrar personer (som i människor) och är den datatyp som nästan allt i Blåsbasen kopplas till. De flesta fälten i denna modell borde kunna tala för sig själva. De möjliga undantagen beskrivs nedan.
### Fält: posts
Kopplar till `Post` genom `Assignment` för att kunna lagra info om bland annat start- och slutdatum för medlemskap eller åtaganden.