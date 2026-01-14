Analiza podprtosti cilja COBIT 2019 BAI06 s storitvijo GitHub
V okviru projekta ePomoč smo analizirali, kako orodje GitHub podpira proces upravljanja IT sprememb skladno z ogrodjem COBIT 2019, specifično za domeno BAI (Build, Acquire and Implement).

1. Podprte prakse upravljanja (Key Management Practices)
GitHub nudi neposredno podporo naslednjim praksam cilja BAI06:

BAI06.01 – Vrednotenje, prednostno razvrščanje in odobritev prošenj za spremembe:

Podpora: Visoka.

Opis: Vsaka zahteva za nadgradnjo sistema z GDPR funkcionalnostmi se zabeleži kot Issue. Z uporabo oznak (Labels) in določanjem prednostnih nalog v GitHub Projects zagotavljamo strukturirano vrednotenje in odobritev sprememb pred začetkom razvoja.

BAI06.02 – Upravljanje nujnih sprememb:

Podpora: Visoka.

Opis: GitHub omogoča uporabo specifičnih vej (Branches) za nujne popravke ("hotfix"). Težave so takoj vidne celotni ekipi, kar omogoča hiter odziv na kritične varnostne ali GDPR napake.

BAI06.03 – Spremljanje in poročanje o stanju sprememb:

Podpora: Popolna.

Opis: Uporaba Kanban tabel v GitHub Projects omogoča vizualno spremljanje vsake posamezne spremembe skozi definirane faze (npr. Analiza, Razvoj, Testiranje, Done). To zagotavlja transparentno poročanje o napredku vsem deležnikom.

BAI06.04 – Zaprtje in dokumentiranje sprememb:

Podpora: Popolna.

Opis: Ob zaprtju (Close) posameznega "Issue-ja" GitHub samodejno arhivira celotno zgodovino komunikacije, komentarje in povezane spremembe v kodi. To služi kot dokumentacija o uspešni implementaciji in zaprtju spremembe.

2. Samodejno podprte metrike cilja BAI06
GitHub s svojo funkcionalnostjo samodejno beleži podatke, ki služijo kot ključne metrike za BAI06:

Revizijska sled (Audit trail): Vsaka sprememba je trajno zabeležena z imenom avtorja, časovnim žigom in opisom. To je ključno za dokazovanje skladnosti z GDPR in revizijo procesov.

Čas obdelave zahtev (Cycle Time): GitHub samodejno beleži čas od odprtja do zaprtja "Issue-ja", kar omogoča merjenje učinkovitosti ekipe pri uvajanju zakonskih sprememb.

Sledljivost (Traceability): Vsak popravek v programski kodi je neposredno povezan z identifikacijsko številko zahtevka (Issue ID), kar zagotavlja popolno sledljivost od poslovne potrebe do tehnične rešitve.

Stopnja uspešnih sprememb: Skozi "Pull Request" proces in avtomatske teste se spremlja število uspešno integriranih sprememb glede na število zavrnjenih zahtevkov.