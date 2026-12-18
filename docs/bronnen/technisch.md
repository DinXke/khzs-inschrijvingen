# Technische documentatie

**KHZS Leden** is een WordPress-plugin (`wordpress/khzs-leden/` in de repo `DinXke/khzs-leden`). Ze draait op de website van de club, op **https://www.khzs.be/leden/**, en bestaat uit een gedeelde kern en drie modules:

| Module | Wat |
|---|---|
| **Inschrijvingen** | Wedstrijden: Lenex-import en -export, inschrijven, nakijken, finaliseren, Excel, uitslagen, de websitekalender (The Events Calendar) |
| **Trainers** | Trainingsrooster met ploegen, seizoenen en verlof; eigen schema, afmelden en vervangen; *Was je aanwezig?*; kalender; uren, tarieven en verloning; aanwezigheid van zwemmers met statistiek |
| **Communicatie** | Berichten: secties, kanalen per ploeg en per wedstrijd, threads, vastgepinde berichten, aankondigingen en vragen naar hulp |

De werking in detail staat in `wordpress/README.md`; de beslissingen, de stand van zaken en de open punten in `wordpress/OVERDRACHT.md`.

## Architectuur

| Onderdeel | Keuze |
|---|---|
| Platform | WordPress 6.2+ en PHP 8.0+ met de extensies `zip`, `simplexml`, `dom` en `openssl` |
| Bibliotheken | **geen**: geen Composer en geen andere plugins nodig. De Excel-schrijver (`includes/xlsx.php`) en Web Push zijn zelf geschreven |
| Gegevens | eigen tabellen met het voorvoegsel `khzs_` (bv. `wp_khzs_zwemmers`, `wp_khzs_tr_…`, `wp_khzs_com_…`), opties en user meta met `khzs_`, opgeladen bestanden in een privémap |
| Accounts | de gewone WordPress-gebruikers; aanmelden en *wachtwoord vergeten* lopen via WordPress |
| Weergave | eigen adres `/leden/` met eigen opmaak, los van het thema, zodat de app een PWA blijft (manifest + service worker). `/inschrijvingen/` en `/club/` verwijzen door |
| Push | Web Push met VAPID (RFC 8292) en aes128gcm-versleuteling (RFC 8291), enkel met OpenSSL (`includes/push.php`). De sleutel staat in de optie `khzs_vapid_pem` |
| Geplande taken | WP-Cron: backup 02:30, opkuis 03:00, deadline-herinneringen 08:00, *Was je aanwezig?* elk kwartier |
| Eigen domein | optioneel, bv. `leden.khzs.be`, via een Cloudflare Worker (`wordpress/leden-domein/`) |

> Op een rustige site loopt WP-Cron enkel als er bezoekers zijn. Stel daarom best een echte cron in die `wp-cron.php` regelmatig oproept, anders komen herinneringen en de vraag *Was je aanwezig?* te laat.

### Opbouw van de code

| Map of bestand | Inhoud |
|---|---|
| `khzs-leden.php` | opstart, versie (`VERSIE`, `DB_VERSIE`), laadt de kern en de actieve modules, geplande taken |
| `includes/` | de kern: rollen (`kern.php`, `rollen.php`), ploegen, database, routes en menu (`app.php`), push, backup, AVG, PWA, instellingen (`admin.php`), updates (`update.php`), demo |
| `modules/<id>/` | per module: `db.php` (tabellen, altijd geladen zodat de gegevens bewaard blijven), `module.php` (routes, menu, taken; enkel als de module aanstaat), eigen code en `views/` |
| `views/`, `assets/` | sjablonen van de kern, `app.css` en de iconen |

Een module haakt in via de filters `khzs_routes`, `khzs_menu`, `khzs_tabellen`, `khzs_voorkeuren` en `khzs_taken`, en heeft een regel in `modules()` in `includes/kern.php`. Een module met eigen tabellen heeft een eigen versie (`TR_DB_VERSIE`, `COM_DB_VERSIE`). Welke modules aanstaan, kies je in *Instellingen → KHZS Leden*.

## Naam en iconen

- De app heet **KHZS Leden** (titel, app op de gsm, mails). Interne namen bleven: namespace `KHZS`, tabellen en opties met `khzs_`.
- App-iconen: het HZS-logo met *Leden* eronder. Opnieuw maken met `python3 tools/logo/maak_iconen.py`; de iconen van de demo (met een lint "DEMO") met `tools/logo/maak_demo_iconen.py`.
- **Webshop**: de knop naar de clubwinkel komt uit de instelling *Webshop* (optie `khzs_webshop`; leeg = geen knop).

## Rollen en ploegen

- **Rollen**, van hoog naar laag: beheerder, sportsecretaris, trainer (competitie), trainer zwemschool, bestuurder, ouder, zwemmer. Een account heeft er nul of meer; de rechten tellen samen. Ze staan in de user meta `khzs_rollen`, de hoogste rol (*hoofdrol*, enkel voor weergave) in `khzs_rol`. Elke WordPress-beheerder is ook beheerder in de app.
- **Penningmeester** is geen rol maar een vlag (`khzs_penningmeester`) die een beheerder zet. De penningmeester ziet *Verloning*.
- **Rolaanvragen** (tabel `khzs_rolaanvragen`): zwemmer en ouder krijg je meteen. Een aanvraag voor trainer, bestuurder of sportsecretaris keurt het bestuur, het sportsecretariaat of de beheerder goed of af, of ze geven een andere rol. Beheerder kan je niet aanvragen.
- **Trainer zwemschool** (sleutel `trainer_zwemschool`): wie enkel die rol heeft, ziet geen wedstrijden en start bij *Trainingen* (`zonder_wedstrijden()` in `includes/kern.php`). Wedstrijdrechten lopen via `STAF` (zonder zwemschool), de module Trainers via `TR_STAF` (beide soorten).
- **Ploegen** (`khzs_ploegen`, `khzs_ploeg_trainers`, `khzs_ploegleden`) horen bij de competitie of bij de zwemschool (kolom `soort`). De zwemmer of ouder vraagt een ploeg aan; een trainer van die ploeg of het bestuur keurt goed. Trainers van de competitie, bestuur en beheer zien alle ploegen, een trainer van de zwemschool de ploegen van de zwemschool en de eigen ploegen, leden enkel die van hun zwemmers.
- **Stappenplan** (`/leden/welkom/`): na de registratie *Zwem je zelf?*, *Heb je kinderen die zwemmen?* en *Help je mee bij de club?*. Een nieuw account start zonder rol; zwemmer of ouder volgt uit de antwoorden.
- **Zwemmer bij meerdere accounts**: met een koppelcode van 8 tekens, 7 dagen geldig, hoogstens 10 foute pogingen per uur.
- **Pushmeldingen**: enkel Web Push. Elke soort melding heeft een eigen schakelaar bij *Meldingen* (user meta `khzs_push_*`).

## Lenex

- Import: `.lxf` (zip) en `.lef` (XML), Lenex 2.x en 3.0 (`modules/inschrijvingen/lenex.php`). Het XML wordt ingelezen zonder netwerktoegang (`LIBXML_NONET`).
- Limietlijsten worden gelezen onder `MEET` en onder `LENEX` (SPLASH).
- Niet inschrijfbaar: finales, halve finales en swim-offs (`preveventid` of `round`), aflossingen en onbekende slagen.
- Export: Lenex 3.0 met `CLUB → ATHLETES → ENTRIES` (`eventid`, `entrytime`, `entrycourse`).
- Tijden worden bewaard als gehele honderdsten, bedragen in cent.

## Releases, updates en backup

De plugin haalt nieuwe versies zelf op uit de **GitHub-releases** van de repo (`includes/update.php`). Enkel de eerste installatie upload je met de hand (*Plugins → Nieuwe plugin → Plugin uploaden*, met de zip van `wordpress/bouw.sh`).

Een nieuwe versie uitbrengen:

1. Verhoog de versie in `wordpress/khzs-leden/khzs-leden.php`, op de regel `Version:` én bij `const VERSIE`.
2. Laat de tests slagen en merge naar `main` (enkel na akkoord: de demo neemt `main` meteen over).
3. `git tag plugin-vX.Y.Z && git push origin plugin-vX.Y.Z`

De GitHub Action `.github/workflows/plugin-release.yml` controleert dat de tag en beide versies gelijk zijn, bouwt `khzs-leden.zip` en maakt de release. De plugin vraagt hoogstens om de 6 uur de laatste release met een tag `plugin-v…` en de bijlage `khzs-leden.zip` op; concepten en pre-releases tellen niet. WordPress toont de update zoals bij elke andere plugin. Zet in de pluginlijst **Automatische updates inschakelen** aan, dan installeert WordPress ze vanzelf.

**Backup**: elke nacht om 02:30 een zip met de gegevens van de app en de opgeladen bestanden, 30 dagen bewaard in de privémap. Beheer via het menu *Backup* in de app (enkel de rol Beheerder). De backup bevat de WordPress-accounts zelf niet: neem daarvoor ook een backup van de hele site.

## Privacy (AVG)

- **Privacyverklaring** op `/leden/privacy/` (sjabloon `views/privacy.php`), zonder aanmelden te lezen en gelinkt vanaf *Aanmelden*, *Profiel aanmaken* en *Uitleg*. **Het is een sjabloon: laat het juridisch nakijken door de club.**
- **Gegevens van de club** in wp-admin, *Instellingen → KHZS Leden → Privacyverklaring (AVG)*:

  | Veld | Inhoud |
  |---|---|
  | Verwerkingsverantwoordelijke | juridische naam van de club (leeg = de clubnaam) |
  | Adres van de club | maatschappelijke zetel |
  | Ondernemingsnummer | optioneel |
  | Contact voor privacyvragen | e-mailadres voor vragen en verzoeken |
  | Versie van de privacyverklaring | standaard `2026-11-14`; verander ze na een inhoudelijke wijziging, dan krijgen de leden een melding |
  | Aanvullende tekst | optioneel, onderaan de verklaring |

- **Akkoord**: een vinkje bij de registratie (user meta `khzs_privacy_akkoord` en `khzs_privacy_versie`). Wie de huidige versie nog niet aanvaardde, ziet bovenaan een melding.
- **Toestemming van een ouder of voogd** voor een zwemmer jonger dan 18 jaar, bij het toevoegen (`toestemming_op` en `toestemming_door` bij de zwemmer). Voor bestaande minderjarige zwemmers vraagt de zwemmerpagina die toestemming achteraf.
- **Mijn gegevens** (`/leden/privacy/mijn-gegevens/`, link bij *Meldingen*): alles downloaden als JSON, en het account verwijderen (wachtwoord en het woord VERWIJDER). Gedeelde zwemmers blijven bij het andere account, de andere verdwijnen mee. Wie trainingen gaf of een vergoeding kreeg, wordt *afgesloten* in plaats van verwijderd (bewaarplicht van de boekhouding, 10 jaar). Beheerders van de website verwijderen hun account niet zelf. Ook *Extra → Persoonsgegevens exporteren* van WordPress neemt de gegevens van de app mee.
- **Opkuis** (WP-Cron `khzs_opkuis`, elke dag om 03:00): meldingen, behandelde rolaanvragen, afgekeurde ploegaanvragen en het logboek van herinneringen na 365 dagen; pushabonnementen van accounts die 365 dagen niet aanmeldden; berichten (behalve vastgepinde) en aankondigingen na 2 jaar; verlopen koppelcodes; afgesloten accounts na hun bewaartermijn. Termijnen in `includes/avg.php`.
- **Cookies**: enkel strikt noodzakelijke (aanmelden van WordPress, `khzs_f` voor een melding na afmelden), plus de lokale opslag voor het thema en *Niet nu* bij de installatiemelding. Geen trackers, dus geen cookiebanner voor de app. De rest van de website (thema, andere plugins) valt daarbuiten.
- **Logboeken** met IP-adressen houdt de hosting van de website bij.

## Documentatie bijwerken

    pip install -r docs/requirements.txt          # playwright en markdown
    python -m playwright install chromium
    python docs/demo_screenshots.py               # screenshots van een lokale demo
    python docs/build.py                          # PDF's in docs/pdf/ (Windows: zet PYTHONUTF8=1)

- De teksten staan in `docs/bronnen/*.md`. `docs/build.py` maakt er per rol een handleiding, de onepagers, deze technische documentatie en de bundel `KHZS-Leden-documentatie.pdf` van.
- `docs/demo_screenshots.py` maakt de screenshots (`docs/screenshots/wp-*.png`) van een **lokale** demo-installatie (`wordpress/demo/`, Docker, standaard `http://localhost:8095/leden-demo`; een ander adres met `KHZS_DEMO_URL`). Een deel van de screenshots van de inschrijvingen is ouder, maar de schermen zijn gelijk.
- Met `wordpress/bouw.sh --met-uitleg` komen de PDF's en de instructiefilmpjes mee in de zip; de app toont ze dan onder *Uitleg*. De filmpjes zijn verouderd (registratie in één scherm, nog geen rollen, ploegen of modules) en moeten opnieuw opgenomen worden op de demo.

## Tests

`wordpress/tests/test_e2e.py` (152 scenario's) doet echte HTTP-verzoeken naar een testsite met de plugin, MariaDB en The Events Calendar:

    wordpress/tests/testsite.sh                              # testsite op http://localhost:8080
    KHZS_URL=http://localhost:8080 python3 wordpress/tests/test_e2e.py

- `testsite.sh` vraagt `php`, `composer` en `mariadb-server`; op Windows draai je het in een Docker-container (Debian, PHP 8.x) met LF-regeleindes.
- De testsite gebruikt de mu-plugin `tests/khzs-test-helper.php` (onder meer de header `X-Vandaag` om een andere datum na te bootsen). **Zet die helper nooit op een echte site.**
- Zonder The Events Calendar (`KHZS_TEC=0`) vallen de kalendertests weg; zonder Node de tests voor het eigen domein.

## Demo

Een demo met alle modules staat op **https://khzs.be/leden-demo/**. Ze draait op een aparte WordPress-installatie, los van de site van de club (`wordpress/demo/`), volgt `main` automatisch en zet zichzelf elke nacht en na elke update terug naar de begintoestand. Er gaan geen pushmeldingen of mails uit, en registreren of een backup terugzetten kan er niet.

| Gebruiker | Rol | Wachtwoord |
|---|---|---|
| `demo` | alle rollen: beheerder, trainer, penningmeester, ouder van drie kinderen en zelf zwemmer | `demo` |
| `ouder` | ouder van twee kinderen | `ouder` |
| `zwemmer` | zwemster met een eigen account | `zwemmer` |
| `trainer` | trainer van Competitie 2 | `trainer` |
| `bestuur` | bestuurder | `bestuur` |
| `katrien`, `lotte`, `nina`, `koen` … | sportsecretaris, trainers van de competitie en de zwemschool, ouders | `demo` |

Alle personen in de demo zijn verzonnen. De ploegen en trainingsuren komen van www.khzs.be; de datums hangen af van vandaag, zodat de demo actueel blijft.
