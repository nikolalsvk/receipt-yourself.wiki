# Receipt Yourself Threat Model

## Threat Model Information

Information related to the threat model and application.

#### Application name
Receipt Yourself

#### Application version
- 1.0

#### Description
- Receipt Yourself je web aplikacija namenjena manjoj kompaniji za manipulaciju ulaznih i izlaznih faktura.
Ovo se radi preko izvoda koji se prima od banke i na osnovu stavki izvoda se zatvaraju fakture.
Postojaće samo jedna grupa korisnika sistema - Poslodavci unutar kompanije.

- Poslodavci će moći da:
  1. se uloguju,
  2. eksportuju razne dokumente,
  3. importuju ulazne fakture i izvode.

#### Document Owner
- Nikola Đuza

#### Participants
- Vladimir Besermenji,
- Aleksandar Bošnjak

#### Reviewer
- ?


## External Dependencies

1. Aplikacija će raditi na Linux serveru na [Heroku](https://www.heroku.com/) platformi.
2. Baza podataka će biti PostgreSQL i konekciju sa aplikacijom će vršiti sama Heroku platforma.
3. Komunikacija sa aplikacijom će se vršiti preko HTTPS-a

## Entry Points

