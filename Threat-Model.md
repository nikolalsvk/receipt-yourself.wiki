# Receipt Yourself Threat Model

## Threat Model Information

Information related to the threat model and application.
<table>
  <tr>
    <th colspan="2">Threat Model Information</th>
  </tr>
  <tr>
    <td>Application name</td>
    <td>Receipt Yourself</td>
  </tr>
  <tr>
    <td>Application version</td>
    <td>1.0</td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Receipt Yourself je web aplikacija namenjena manjim kompanijama za manipulaciju ulaznih i izlaznih faktura. Ovo se radi preko izvoda koji se prima od banke i na osnovu stavki izvoda se zatvaraju fakture. Glavna grupa korisnika sistema - Poslodavci unutar kompanije.<br>  Poslodavci će moći da:<br>    - se uloguju,<br>    - eksportuju razne dokumente,<br>    - importuju ulazne fakture i izvode.<br>
Aplikaciju ce koristiti vise manjih kompanija (preduzeca), sa dosta poslodavaca unutar njih.
    </td>
  </tr>
  <tr>
    <td>Document Owner</td>
    <td>Nikola Đuza</td>
  </tr>
  <tr>
    <td>Participants</td>
    <td>Vladimir Besermenji, Aleksandar Bošnjak</td>
  </tr>
  <tr>
    <td>Reviewer</td>
    <td>Nikola Luburic</td>
  </tr>
</table>

## External Dependencies

<table>
  <tr>
    <th>ID</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Aplikacija će raditi na Linux serveru na <a href="https://www.heroku.com/">Heroku</a> platformi.</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Baza podataka će biti PostgreSQL i konekciju sa aplikacijom će vršiti sama Heroku platforma.</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Komunikacija sa aplikacijom će se vršiti preko HTTPS-a.</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Komunikacija Rails aplikacija sa Angular aplikacijom će se vršiti unutar jednog servera.</td>
  </tr>
  <tr>
    <td>5</td>
    <td>Komunikacija Rails aplikacija sa <a href="https://github.com/aleksandarbos/receipt-yourself-external">aplikacijom poslovnog partnera i banke</a> će se vršiti putem HTTPS-a</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Genrisanje izveštaja će se vršit putem <a href="https://github.com/Besermenji/Report-Generator">Sinatra apliacije</a> za generisanje izveštaja. Komunikaija sa aplikacijom se odvija putem HTTPS-a</td>
  </tr>
</table>

## Entry Points

<table class="tg">
  <tr>
    <th>ID</th>
    <th>Name</th>
    <th>Description</th>
    <th>Trust Levels</th>
  </tr>
  <tr>
    <td>1</td>
    <td>HTTPS port</td>
    <td>Sve stranice će biti dostupne preko HTTPS-a</td>
    <td>(1) Anonimni korisnik<br>(2) Korisnik sa validnim kredencijalima<br>(3) Korisnik sa invalidnim kredencijalima</td>
  </tr>
  <tr>
    <td>1.1</td>
    <td>Landing page aplikacije</td>
    <td>Kad se pristupi aplikaciji, prvo što se vidi je glavna strana.</td>
    <td>(1) Anonimni korisnik<br>(2) Korisnik sa validnim kredencijalima<br>(3) Korisnik sa invalidnim kredencijalima</td>
  </tr>
  <tr>
    <td>1.2</td>
    <td>Login stranica</td>
    <td>Pre nego što korisnik može bilo šta da uradi, mora prvo da se uloguje u aplikaciju.</td>
    <td>(1) Anonimni korisnik<br>(2) Korisnik sa validnim kredencijalima<br>(3) Korisnik sa invalidnim kredencijalima</td>
  </tr>
  <tr>
    <td>1.2.1</td>
    <td>Logika logovanja</td>
    <td>Logika uzima kredencijale i šalje ih backendu gde se proveravaju sa postojećim kredencijalima u bazi.</td>
    <td>(2) Korisnik sa validnim kredencijalima<br>(3) Korisnik sa invalidnim kredencijalima</td>
  </tr>
  <tr>
    <td>1.3</td>
    <td>Import dokumenata</td>
    <td>Korisnik će moći da importuje JSON fajlove u aplikaciju za dalju analizu.</td>
    <td>(2) Korisnik sa validnim kredencijalima</td>
  </tr>
  <tr>
    <td>1.3.1</td>
    <td>Import ulaznih faktura</td>
    <td>Korisnik bira iz fajl sistema fakturu koju želi da importuje u aplikaciju</td>
    <td>(2) Korisnik sa validnim kredencijalima</td>
  </tr>
  <tr>
    <td>1.3.2</td>
    <td>Import izvoda</td>
    <td>Korisnik importuje izvod koji je primio od banke</td>
    <td>(2) Korisnik sa validnim kredencijalima</td>
  </tr>
</table>
## Assets
<table>
  <tr>
    <th>ID</th>
    <th>Name</th>
    <th>Description</th>
    <th>Trust Levels</th>
  </tr>
  <tr>
    <td>1.</td>
    <td>Korisnici</td>
    <td>Informacije o korisnicima</td>
    <td></td>
  </tr>
  <tr>
    <td>1.1</td>
    <td>Korisnički kredencijali</td>
    <td>Kredencijali za logovanje na sistem</td>
    <td></td>
  </tr>
  <tr>
    <td>1.2</td>
    <td>Pravila kompanije, planovi i procedure</td>
    <td>Osnovna pravila planovi i procedure koje propisuje preduzeće. Na osnovu njih mogu se utvrditi uloge u firmi i kritični poslovni procesi.</td>
    <td></td>
  </tr>
  <tr>
    <td>1.3</td>
    <td>Lični podaci korisnika</td>
    <td>Osnovne informacije o korisniku</td>
    <td></td>
  </tr>
  <tr>
    <td>1.4</td>
    <td>Informacije o finansijskom poslovanju firme</td>
    <td>Transakcije povezane sa preduzećem. Bankovni računi preduzeća, poslovnih partnera, kao i preostali osetljivi podaci finansijske kartice preduzeća.</td>
    <td></td>
  </tr>
  <tr>
    <td>1.5</td>
    <td>Podaci o poslovnim partnerima</td>
    <td>Detalji vezani za kupovinu/nabavku sa poslovnim partnerom <i>(iznos, količina, dostupnost na tržištu).</i></td>
    <td></td>
  </tr>
  <tr>
    <td>2.</td>
    <td>Aplikacija</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>2.1</td>
    <td>Login sesija</td>
    <td>Sesija koju dobija korisnik prilikom loginovanja</td>
    <td></td>
  </tr>
  <tr>
    <td>2.1.1</td>
    <td>Authentication token</td>
    <td>Token koji mu se dodeljuje i pripaja sesiji</td>
    <td></td>
  </tr>
  <tr>
    <td>2.2</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

## Trust Levels

<table>
  <tr>
    <th>ID</th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Anonimni Web korisnik</td>
    <td>Korisnik koji se konektovao na aplikaciju ali nije uneo kredencijale</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Korisnik sa validnim kredencijalima</td>
    <td>Korisnik koji je uneo postojeće kredencijale</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Korisnik sa invalidnim kredencijalima</td>
    <td>Korisnik koji pokušava da se uloguje sa invalidnim kredencijalima</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Administrator sajta</td>
    <td>Korisnik koji ima administratorska prava</td>
  </tr>
</table>

## External Entities Dependencies Rating

<table>
  <tr>
    <th>Rank</th>
    <th>Name</th>
    <th>Description</th>
    <th>Case of Failure</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Veza sa poslodavcem (korisnikom sa validnim kredencijalima)</td>
    <td>Importovanje dokumenata potrebnih za poslovnu logiku</td>
    <td>Aplikacija bi postala skoro beskorisna, nemogucnost importovanja dokumenata bi svela
funkcionalnost aplikacije na minimum.</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Veza sa bankom</td>
    <td>Import dnevnog izvoda iz banke</td>
    <td>Da se narusi veza sa bankom, korisnici ne bi mogli da izvrsavaju zakljucivanje faktura.</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Veza sa anonimnim korisnikom</td>
    <td>Mogucnost napada na Login formu</td>
    <td>Veliki broj anonimnih korisnika mogu napasti Login formu i time dovesti do DOS-a ili DDOS-a. Ovo bi ucinilo aplikaciju neupotrebljivom neko vreme dok se ne resi overload.</td>
  </tr>
</table>

## Threat identification and ranking

<table>
  <tr>
    <th>Threat rank</th>
    <th>Threat identification</th>
    <th>Possible attacker</th>
    <th>Possible damage</th>
    <th>Solution</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Modifikovane porudžbine eksternih klijenata</td>
    <td>Maliciozan učesnik u komunikaciji između sistema i eksternih entiteta.</td>
    <td>Porudžbine eksternih entiteta mogu da budu presretnute i modifikovane, i na taj način mogu da naruše celokupan proces poslovanja kao i odnose između preduzeća i samu reputaciju preduzeća.</td>
    <td>Potpisivanje porudžbina od strane eksternih entiteta, i provera. HTTPS komunikacija.</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Brisanje svih podataka iz baze podataka</td>
    <td>Neovlašćeno eksterno lice, ili nestručan zaposleni</td>
    <td>Sve informacije o dosadašnjem poslovanju firme bi se izgubile, firma ne bi mogla da potvrdi svoj legalan rad poreskoj inspekciji, i sledilo bi zatvaranje preduzeća.</td>
    <td>Vremenski periodično formiranje backup-ova baze podataka kako bi sačuvali bar jedan glavni noseći deo informacija o poslovanju preduzeća.</td>
  </tr>
</table>

## Data Flow Diagrams
[Izveštaj Microsoft Threat Modeling Tool-a](https://raw.githubusercontent.com/nikolalsvk/receipt-yourself/master/security/report_v1.4.htm)
![Data Flow Diagram](https://cloud.githubusercontent.com/assets/15141614/15432888/5012bfa4-1eb0-11e6-804b-2df7fa18c103.png)

## Threat identification and analyze
![security_diagrams](https://cloud.githubusercontent.com/assets/15141614/15816198/0544074c-2bd2-11e6-9af6-cabfb87aa995.png)
![sql_injection](https://cloud.githubusercontent.com/assets/15141614/16589209/6355a91e-42d2-11e6-9d9d-f2478da7b2d8.png)
![untitled diagram](https://cloud.githubusercontent.com/assets/15141614/16622973/5c63fc62-439c-11e6-9ab0-e8b840f9b121.png)
![unauthorized_resource_access](https://cloud.githubusercontent.com/assets/15141614/16654997/a27fcf16-4458-11e6-90cb-ecc4b4c3638f.png)