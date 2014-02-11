Det är här det händer. I stort sett hela systemets funktionalitet finns i eller är beroende av denna applikation. 

# Personer och användarkonton
Personer (dvs. människor) lagras med modellen `Person`. Där finns fält för namn, LiU-id, adressuppgifter, e-post och annat trivialt. De människor som ska kunna logga in och eventuellt göra saker i systemet tilldelas dessutom ett (1) användarkonto med modellen `User`. Ett användarkonto _måste_ kopplas till en (1) person och den enda uppgift denna datatyp har är att lagra användarnamn, lösenord, till vilken person kontot hör och sedan sköta autentisering utifrån detta.

I stort sett allt som på något sätt ska ha något med en människa att göra är kopplat och ska kopplas till `Person` eftersom vi vill lagra information om _människor_.

# Sektioner, sektionsposter och uppdrag

#Rättigheter och autentisering
Blåsbasen har ett eget backend till Djangos autentisering. Detta backend (om)definierar några metoder som kontrollerar rättigheter utifrån vilka sektioner och sektionsposter som en person tillhör.