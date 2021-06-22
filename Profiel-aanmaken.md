# Profielen aanmaken

De basis voor een matching applicatie is het aanmaken van het profiel. Zonder de gegevens van de gebruiker valt er natuurlijk weinig te matchen. Bij dogeMeet maken we niet alleen het gebruikersprofiel aan maar tegelijkertijd ook het profiel voor je hond. De bedoeling is wel om te matchen op basis van je hond.

## Job story

- Wanneer ik gebruik maak van de applicatie wil ik een eigen profiel kunnen aanmaken om mijn eigen gegevens terug te kunnen zien. 
- Wanneer ik gebruik maak van de applicatie wil ik naast mijn eigen profiel, een profiel voor mijn hond kunnen aanmaken zodat ik op basis van mijn hond kan matchen met andere honden.

## De feature
De feature begint met het invoeren van gegevens van de gebruiker. Dit blijft beperkt tot de naam, email, wachtwoord en profiel foto aangezien wij niet matchen met onze eigen profiel maar met die van onze hond. Nadat alle gebruikersgegevens zijn ingevoerd gaan we direct verder met het invullen van de gegevens van je hond. Wat is de naam van je hond, wat voor soort ras, hoe oud is je hond, wat voor vibe straalt je hond uit, waar loopt jouw hond het liefst rond en als laatste natuurlijk een foto van je hond. Op basis van deze gegevens kunnen we honden aan elkaar matchen.

## Hoe werkt het?

Voor het aanmaken van een profiel maak ik gebruik van de InsertOne en UpdateOne. De gegevens worden gelijk naar de database geupload. Om de foto's te uploaden maak ik gebruik van de Multer package. 



