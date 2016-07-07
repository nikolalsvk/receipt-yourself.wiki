# OWASP Top 10 Analyze

## 10. Unvalidated Redirects and Forwards

## 9. Using Components With Known Vulnerabilities

## 8. Cross-Site Request Forgery

## 7. Missing Function Level Access Control

## 6. Sensitive Data Exposure

## 5. Security Misconfiguration

## 4. Insecure Direct Object References
Rails po `default`u koristi RESTFul URI strukturu za pristup resursima, definisanu u datoteci `conf/routes.rb`. Zbog konfiguracije pristupa resursa(definisanjem ruta u prethodno navedenoj datoteci) onemogućen je direktan pristup resursima koji nisu opisani rutama. Dakle onemogućen je direktni pristup datotekama npr: `http://localhost:3000/config/routes.rb` ili navigacija putem file system-a `http://localhost:3000/../some_file.dat`.

Konkretno svi korisnici ovog sistema pripadaju istoj grupi korisnika(sa istim pravima pristupa i modifikacije). Međutim ukoliko bi se u sistem uvelo više uloga putem RBAC-a, pored zaštite na UI(da korisnik u zavisnosti od tipa uloge tj. prava u sistemu, vidi samo za njega relevantne stvari). Zaštita na UI treba da se pravi tako da oni delovi UI koji ne pripadaju korisniku u zavisnosti od njegovih privilegija, budu direktno izbačeni iz DOM stabla. Taj efekat se dobija korišćenjem `<div ng-if="expression">admin rights...</div>`, ukoliko bi koristili umesto `ng-if`, `ng-show` na taj način bi se lako mogao prikazati i taj UI sadržaj, i samim tim omogućiti korisniku da izvršava nedozvoljene operacije nad sistemom. Kao dodatna sigurnost, neophodno je uraditi double-check tako što će u kontrolere biti ubačen dodatni mehanizam zaštite koji će određivati da li će se kontroler izvršavati u zavisnosti od tipa korisnika na sesiji, ili neće. [CanCanCan](https://github.com/CanCanCommunity/cancancan)
je primer biblioteke koja štiti kontrolere od neovlašćenog pristupa.

## 3. Cross-Site Scripting

## 2. Broken Authentication and Session Management

## 1. Injection