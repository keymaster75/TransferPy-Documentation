# TransferPy — dokumentacija

TransferPy je radni alat za pripremu i proveru podataka, obračuna i obrazloženja
u studijama transfernih cena. Klijenta i godišnju studiju povezuje sa transakcijama,
izvorima, stručnim pregledom i radnim izvozom.

**Dokumentacija ažurirana: 8. decembar 2026.**

- **0.1.3:** javni Windows installer objavljen je 8. decembra 2026; lokalni build
  i proba upakovane aplikacije su uspešni. Dugme i `docs/latest.json` koriste ovo izdanje.
- **0.1.1:** prethodno izdanje ostaje dostupno u istoriji Releases-a.
- Kućna proba nadogradnje 0.1.3 ostaje zasebna potvrda; uspešan build je ne zamenjuje.

## Dokumentacija i sadržaj

[GitHub Pages dokumentacija](https://keymaster75.github.io/TransferPy-Documentation/)
koristi statični HTML/CSS iz foldera `docs`; frontend build nije potreban.

- [Početna stranica](docs/index.html): namena, funkcije, tok rada i desktop instalacija.
- CUP i višestavčni CUP, TNMM i ponderisani višegodišnji podaci uporedivih društava.
- Pretraga klijenata i društava, unos finansija iz Excela, godišnji izvori,
  opcioni neto dobitak i zaposleni, finansijski grafikoni i Excel radni papiri.
- Povezana lica iz postojećih klijenata i zasebna potvrda povezanosti za godinu studije.
- Narativ, izvori, prilozi, radni Word/PDF i ZIP izvoz.
- Zaključavanje i arhive studije, strukturisani snimak i uvoz nove DEMO kopije.
- Desktop licence, SQLite backup/provera i izdvojeni oporavak.
- [Prenos studije](https://keymaster75.github.io/TransferPy-Documentation/#prenos)
  i [novosti 0.1.3](https://keymaster75.github.io/TransferPy-Documentation/#izmene).

Ekspert potvrđuje izbor metode, uporedivost i zaključak. Opciona preporuka koristi
privremena pravila. Izvoz radnog dokumenta ne potvrđuje niti zaključava studiju.

## Tri različita ZIP paketa

| Paket | Namena |
| --- | --- |
| Radni Word/PDF ZIP | Dokumenti i izabrani prilozi za pregled; ne može se uvesti kao studija. |
| Strukturisani snimak studije | Prenos jedne studije u novu DEMO kopiju; nije sinhronizacija instalacija. |
| SQLite rezervna kopija | Cela lokalna baza sa korisnicima, istorijom i prilozima; zaseban postupak provere/oporavka. |

Za prenos angažmana sa jednog računara na drugi ADMIN preuzima strukturisani
snimak iz aktivne studije. Na odredišnoj izdvojenoj DEMO instanci prvo se proverava
paket, zatim potvrđuje nova kopija. Lokalni stručni pregled ponavlja se; izvorne
potvrde ostaju sačuvane kao poreklo.

## Objava novog installera i ažuriranja

Aktuelni [Release v0.1.3](https://github.com/keymaster75/TransferPy-Documentation/releases/tag/v0.1.3)
sadrži [Windows installer](https://github.com/keymaster75/TransferPy-Documentation/releases/download/v0.1.3/TransferPy-Setup-0.1.3-candidate.exe)
veličine 37,377,766 bajtova. SHA-256 koji GitHub beleži za asset
odgovara originalu iz potvrđenog lokalnog build loga. Manifest i dugme su usklađeni.

Za naredna izdanja objaviti samo stvarni Windows setup iz uspešnog build-a.
Podaci aktuelnog izdanja:

- Release oznaka u ovom javnom repozitorijumu: `v0.1.3`.
- Datoteka: `TransferPy-Setup-0.1.3-candidate.exe`.
- SHA-256 iz potvrđenog lokalnog build loga:
  `c111c12a8c755abf301904e8bf7748a9ac3df59b6aeb45ac3e785d031fb9dd76`.

Redosled objave:

1. Dodati EXE u GitHub Release i proveriti da je javno preuzimanje dostupno.
2. Uporediti SHA-256 stvarno objavljenog/preuzetog EXE-a sa lokalnim originalom.
3. Ažurirati `docs/latest.json`: verziju, stvarni URL, SHA-256, vreme objave i beleške.
4. Uskladiti dugme za preuzimanje i status izdanja u `docs/index.html` i ovom README-u.
5. Proveriti objavljeni Pages i ručnu proveru ažuriranja u desktop aplikaciji.

Tag izvornog koda u privatnom repozitorijumu sam po sebi ne objavljuje EXE
u ovom repozitorijumu. Ne upisivati nepostojeći download URL u aktivni manifest.
Provera ažuriranja je ručna; korisnik pokreće preuzimanje i instalaciju.

## Održavanje i PHPStorm

- Stranica: `docs/index.html`; stilovi: `docs/css/style.css`.
- Posle preuzimanja izmena u PHPStorm-u otvoriti HTML u pregledaču radi lokalnog pregleda.
- GitHub Pages: **Settings → Pages → Deploy from a branch → main → /docs**.
- Objavu proveriti na javnoj adresi; uspešan Git push nije sam po sebi potvrda objave Pages-a.
- Javni primeri ne smeju sadržati stvarne klijente, studije ili poverljive poslovne podatke.
- Privatni ključevi, izdate licence, konfiguracije i baze ne pripadaju ovom repozitorijumu.

## Kontakt

Aleksandar Aleksić — [aleksica@gmail.com](mailto:aleksica@gmail.com)
