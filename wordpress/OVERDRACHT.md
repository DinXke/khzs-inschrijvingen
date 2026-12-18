# Overdracht: KHZS Leden (WordPress-plugin)

Dit document is de overdracht voor wie (mens of Claude Code) verder werkt aan KHZS Leden, ook op een andere pc: de stand van zaken, wat nog openstaat, en de beslissingen die je moet kennen voor je iets verandert. Lees daarna `wordpress/README.md` voor de werking, installatie en tests. De geschiedenis per pull request staat in GitHub.

Laatst bijgewerkt: 18/12/2026.

## Stand van zaken

- **WordPress-plugin** `wordpress/khzs-leden/`, versie **2.0.0** (release `plugin-v2.0.0`, 18/12/2026), op www.khzs.be geïnstalleerd. **Vraag akkoord vóór je naar `main` merget**: de demo neemt `main` meteen over, en een release gaat naar de site.
  - kern: accounts (WordPress-gebruikers), meerdere rollen per account met aanvragen, ploegen, stappenplan na registratie, pushmeldingen, PWA, backup, AVG, eigen domein, automatische updates;
  - module **Inschrijvingen** met de **websitekalender** (The Events Calendar);
  - module **Trainers**: rooster, seizoenen, verlof per ploeg, eigen schema, *Was je aanwezig?*, kalender, uren, verloning, aanwezigheid van zwemmers met statistiek;
  - module **Communicatie**: secties, kanalen per ploeg en per wedstrijd, threads, vastpinnen, aankondigingen (ook voor meerdere kanalen) en vragen naar hulp.
- **De Django-app is weg** (december 2026). Ze draaide op `inschrijvingen.khzs.be` (CT 137 op pve01), maar geen enkel lid gebruikte ze; alles zit in de plugin. De code staat nog in de git-geschiedenis (tag `django-laatste`). De plugin kan nog een export van Django terugzetten en oude Django-wachtwoorden omzetten (`includes/backup.php`), maar dat is niet meer nodig.
- **Tests**: 152 end-to-end (`wordpress/tests/test_e2e.py`), alle geslaagd op de 5 `EigenDomeinTest`-tests na als poort 8098 in de testomgeving niet beschikbaar is.
- **Demo** live op https://khzs.be/leden-demo/ (CT 139 `leden-demo` op pve01, Cloudflare Worker + tunnel). Ze volgt `main` en zet zichzelf terug (elke nacht en na elke update). Accounts `demo` (alle rollen), `ouder`, `zwemmer`, `trainer`, `bestuur`, met de gebruikersnaam als wachtwoord.
- **Documentatie** in `docs/` (zie `docs/bronnen/technisch.md`). Een deel van de screenshots komt nog van de Django-app (zelfde schermen); `docs/demo_screenshots.py` maakt ze voortaan van een lokale demo. De instructiefilmpjes zijn verouderd en het script om ze te maken is weg (het draaide op Django).

## Open punten

**Bij de eigenaar**
1. **Plugin op www.khzs.be in gebruik nemen.** Release `plugin-v2.0.0` is geüpload en geactiveerd (18/12/2026), maar `/leden/` gaf nog een 404 en `/inschrijvingen/` werd nog door de oude plugin `khzs-inschrijvingen` 1.0.0 beantwoord.
   - De oude plugin `khzs-inschrijvingen` uitzetten en verwijderen: ze mag **nooit** tegelijk met KHZS Leden actief zijn (zelfde namespace, zelfde accounts).
   - Permalinks opslaan, `/leden/` uitsluiten in WP Super Cache, *zelf registreren* eerst uitzetten, de modules kiezen, *Automatische updates inschakelen* aanzetten.
   - De gegevens van de club invullen voor de privacyverklaring (zie *AVG*). Er zijn geen gegevens over te zetten: de leden gebruikten de Django-app nog niet.
   - Websitekalender: eerst met *Nieuwe evenementen: als concept* proberen, de categorie nakijken, dan *Nu alles synchroniseren*.
   - Daarna CT 137 (`khzs-inschrijvingen`), de tunnel en het DNS-record van `inschrijvingen.khzs.be` opruimen.
2. **Eigen domein** `leden.khzs.be`: niets uitgerold in Cloudflare. Stappen in `wordpress/leden-domein/README.md`.
3. **AVG**: juridische naam (vzw), adres, ondernemingsnummer en contactadres invullen (*Instellingen → KHZS Leden*); de tekst laten nakijken; de bewaartermijn van 10 jaar voor de boekhouding laten bevestigen; afstemmen met een eventuele privacyverklaring op www.khzs.be; verwerkersovereenkomsten (hosting, Cloudflare) en het register van verwerkingen aanvullen. Zet een **nieuwe versie** van de privacyverklaring als je de plugin uitrolt (de aanwezigheden van zwemmers kwamen erbij), zodat de leden ze opnieuw bevestigen.
4. **Demo**: het tunneltoken van `leden-demo` vernieuwen als dat nog niet gebeurd is (het stond ooit in een chat). Het wachtwoord van wp-admin van de demo (gebruiker `beheer`) staat in `/var/log/khzs-demo-firstboot.log` op CT 139.

**Technisch**
- **Echte toestellen**: installeren op Android en iPhone, pushmeldingen (ook met knoppen en `tag`), de knoppen *Ja/Nee* bij *Was je aanwezig?* (iPhone toont geen knoppen en opent dan het scherm).
- **Instructiefilmpjes** (`docs/video/`): tonen nog de registratie in één scherm en geen rollen, ploegen of modules. Opnieuw opnemen op de demo; het oude script draaide op Django en is weg (staat in de git-geschiedenis).
- **Uitleg**: de *Handleiding bestuur* staat nog niet in de lijst van `/uitleg/` (`modules/inschrijvingen/acties.php`).
- **Screenshots**: de schermen van de inschrijvingen in `docs/screenshots/` komen nog van de Django-app; `docs/demo_screenshots.py` uitbreiden zodat alles van de demo komt.

## Verdergaan op een andere pc

```bash
git clone https://github.com/DinXke/khzs-leden && cd khzs-leden
git checkout -b mijn-werk            # nooit rechtstreeks op main werken
# vereist php, composer, mariadb-server; op Windows in een Docker-container met LF-regeleindes
wordpress/tests/testsite.sh && KHZS_URL=http://localhost:8080 python3 wordpress/tests/test_e2e.py
```

Start Claude Code in de map van de repo. Claude leest dan `CLAUDE.md`, dat naar dit document verwijst.

## Werken aan de plugin

```bash
wordpress/tests/testsite.sh                     # lokale WordPress + MariaDB + plugin op http://localhost:8080
KHZS_URL=http://localhost:8080 python3 wordpress/tests/test_e2e.py
wordpress/bouw.sh                               # khzs-leden.zip voor WordPress
```

- **Nieuwe module**: maak `modules/<id>/` met een `db.php` die `schema_<id>()` bevat en een `module.php`. Haak in via de filters `khzs_routes`, `khzs_menu`, `khzs_tabellen`, `khzs_voorkeuren` en `khzs_taken`, en voeg een regel toe aan `modules()` in `includes/kern.php`. Een module met eigen tabellen krijgt een eigen versie (zoals `TR_DB_VERSIE`, `COM_DB_VERSIE`), zodat `DB_VERSIE` van de kern (nu 6) niet hoeft te veranderen. Voeg die versie ook toe aan `demo_module_versies()`, anders krijgt de demo de tabellen niet.
- **Sjablonen**: `toon('module/naam', …)` laadt `modules/<module>/views/naam.php`. Sjablonen die met `include` herbruikt worden in een lus, gebruiken variabelen met een `_`-prefix. `_layout.php` gebruikt `$_pagina` (niet `$p`).
- **Datum in tests**: de header `X-Vandaag` simuleert een andere datum (enkel via de testhulp). In de code loopt alles via `vandaag()`.
- **Bewaren**: tijden als gehele honderdsten, bedragen in cent.
- **Haken voor andere modules**: `khzs_wedstrijd_bewaard`, `khzs_wedstrijd_verwijderd`, `khzs_bijlage_verwijderd`, `khzs_ploeg_verwijderd`, `khzs_zwemmer_verwijderd`, `khzs_zwemmer_pagina`, `khzs_wedstrijd_knoppen`, `khzs_demo_vullen`, `khzs_start`, `khzs_zonder_nonce`; voor de AVG `khzs_mijn_zwemmer`, `khzs_mijn_gegevens`, `khzs_bewaarplicht`, `khzs_opkuis_aantallen`, `khzs_bewaartermijn_voorbij`.
- **Samenvoegen**: verhoogt een andere branch ook `DB_VERSIE` of een moduleversie, neem dan de hoogste en controleer dat het schema alle kolommen heeft.

## Releases

1. Verhoog de versie in `wordpress/khzs-leden/khzs-leden.php`, op de regel `Version:` én bij `const VERSIE`.
2. Merge naar `main` (na akkoord; de demo neemt `main` over).
3. `git tag plugin-vX.Y.Z && git push origin plugin-vX.Y.Z`.

`.github/workflows/plugin-release.yml` controleert dat de tag en beide versies gelijk zijn, bouwt de zip met `bouw.sh` en maakt de release. De plugin (`includes/update.php`) kijkt hoogstens om de 6 uur naar de laatste release met een tag `plugin-v…` en de bijlage `khzs-leden.zip`; concepten en pre-releases tellen niet.

## Beslissingen

### Algemeen
- **Volledige port naar PHP** van de vroegere Django-app, met dezelfde schermen, regels, Lenex-import en -export. **Geen externe bibliotheken**: de Excel-schrijver (`maak_xlsx`) en de Web Push-versleuteling (VAPID, aes128gcm) zijn zelf geschreven.
- **Eigen adres** `/leden/` met eigen opmaak, los van het thema, zodat de app een PWA blijft. `/club/` en `/inschrijvingen/` verwijzen door (301). De installatiemelding op de rest van de website gaat naar `/leden/installeer/`.
- **Naam**: plugin *KHZS Leden* (map `khzs-leden/`). Interne namen bleven: namespace `KHZS`, tabellen en opties met `khzs_`.
- **Logo**: HZS met *Leden* eronder (Rubik Black Italic, `#009FE0` en `#074DA2`). Opnieuw maken met `tools/logo/maak_iconen.py`; demo-iconen met `tools/logo/maak_demo_iconen.py`.
- **Webshop**: knop naar de clubwinkel bij Robsport (`khzs_webshop`; leeg = geen knop).

### Rollen, ploegen en stappenplan
- **Rollen** van hoog naar laag: beheerder, sportsecretaris, trainer (competitie), trainer zwemschool, bestuurder, ouder, zwemmer. De rechten tellen samen; de hoogste rol is de *hoofdrol* (enkel weergave).
- **Bestuurder** beheert leden, rollen en ploegen, maar ziet geen wedstrijden, inschrijvingen, uitslagen of backup. Het sportsecretariaat behoudt *Gebruikers*. Zwemmer en ouder krijg je zonder goedkeuring; beheerder kan je niet aanvragen.
- **Trainer zwemschool** is een aparte rol (sleutel `trainer_zwemschool`), geen soort bij de rol `trainer`: zo bleven `heeft_rol()` en de backups ongewijzigd. Wedstrijdrechten via `STAF` (zonder zwemschool). Wie enkel trainer zwemschool is, ziet geen wedstrijden (`zonder_wedstrijden()`).
- **Ploegen** hebben een `soort` (competitie of zwemschool). De staf keurt een gekozen ploeg goed (trainer van die ploeg, bestuur, secretariaat, beheer). Trainers en bestuur zien alle ploegen, een trainer zwemschool de ploegen van de zwemschool en de eigen ploegen, leden enkel die van hun zwemmers. Alles gebeurt in de app, niet in wp-admin.
- **Stappenplan** (`/welkom/`): een nieuw account start zonder rol; zwemmer of ouder volgt uit de antwoorden. Er bestaat altijd een WordPress-beheerder.
- **WordPress-opslag**: rollen in de user meta `khzs_rollen` (en `khzs_rol` voor de hoofdrol), tabellen `khzs_rolaanvragen`, `khzs_ploegen`, `khzs_ploeg_trainers`, `khzs_ploegleden`. **Penningmeester** is een vlag (`khzs_penningmeester`), geen rol.

### Zwemmer bij meerdere accounts, zelf zwemmer
- Koppelcode van 8 tekens zonder O/0/I/1, 7 dagen geldig, meermaals te gebruiken; na 10 foute pogingen per uur geblokkeerd. Meldingen gaan naar alle accounts, *gelezen* geldt per melding. Wordt het eerste account verwijderd, dan neemt de andere ouder over.
- *+ Mezelf* bij *Mijn zwemmers*, en de stap *Zwem je zelf?* in het stappenplan.

### Module Trainers
- **Planning**: vaste trainers per moment (`tr_vast`, met periode) plus wijzigingen per datum (`tr_wijzigingen`: afwezig, vervanger, extra). Ploegen per training in `tr_moment_ploegen`.
- **Seizoenen** in `tr_seizoenen`, apart van afgelastingen: buiten een seizoen bestaat een training niet. Zonder seizoenen verandert er niets; dagen vóór het eerste seizoen tellen als *in seizoen*, zodat uitbetaalde uren niet verdwijnen.
- **Verlof en afgelast** in `tr_afgelast` (voor één training, een ploeg of alles). Een gedeelde training gaat door zolang één ploeg traint. Betrokken trainers krijgen één melding.
- **Was je aanwezig?**: geplande taak elk kwartier (`khzs_tr_vragen`), webpush met *Ja/Nee*; antwoord via een HMAC-token (60 dagen geldig), zonder aanmelden. Eén herinnering na minstens 12 uur, enkel tussen 8 en 21 uur. **Enkel bevestigde trainingen tellen voor de uren**; *niet bevestigd* staat apart. Trainingen van vóór de invoering tellen zonder bevestiging (`khzs_tr_bevestigen_vanaf`).
- **Uitbetaald** bewaart een momentopname; een latere wijziging toont *gewijzigd na uitbetaling*. Een trainer wijzigt eigen trainingen tot de maand uitbetaald is; voor hun **eigen** trainingen volgen bestuurders de trainersregels. Wijzigingen door anderen komen in `tr_log` en geven de melding *Je planning is aangepast*.
- **Geen loonberekening**: wettelijke plafonds blijven buiten de plugin; de Excel is voor de boekhouding.
- **Aanwezigheid van zwemmers** (`tr_zwemmers`, met `status` leeg/`laat`/`vroeger`/`ziek`): elke trainer van de juiste soort mag aanduiden, niet enkel wie ingepland is. Zwemmers bevestigen zelf niets. Standaard staat iedereen aangevinkt. Statistiek voor staf (`trainers/zwemmers/`) en per zwemmer (`aanwezigheid/<id>/`) voor de zwemmer zelf en de ouders; andere zwemmers zijn nooit zichtbaar. Eigen kleurtokens `--zw-*`, altijd met legende en cijfers.

### Module Communicatie
- **Eén tabel** `com_kanalen` voor kanalen en threads (`ouder_id`), met `toegang` (`iedereen`, `competitie`, `zwemschool`, `ploeg`, `wedstrijd`, `staf`, `erven`) en `functie` (`ploeg`, `wedstrijden`). Standaardopbouw bij het eerste gebruik.
- **Synchroon zonder haken in de inschrijvingen** (`com_sync()`): elke ploeg krijgt een kanaal, elke wedstrijd buiten concept een thread; deelnemers komen in `com_wedstrijdzwemmers` en **blijven** erin, ook na *Ik doe niet mee*. Wedstrijdthreads gaan een jaar na de wedstrijd naar het archief.
- **Trainer zwemschool** ziet niets van de competitie. **Leden posten**: instelbaar per kanaal. **Foto's en pdf's** enkel voor trainers en bestuur (5 MB). Moderatie door wie het kanaal als staf ziet.
- **Meldingen** enkel voor wie bij het kanaal hoort (`com_is_lid()`); meekijkers kunnen volgen (🔔), iedereen kan dempen. `@vermelden` enkel van wie het kanaal ziet (AVG). Polling elke 8 seconden, geen websockets.
- **Aankondigingen**: kolom `kanalen` (ids, leeg = iedereen; `COM_DB_VERSIE` 2). Vraag naar hulp met Ja/Misschien/Nee, aantal personen en Excel voor bestuur en maker.
- **Bewaren** 2 jaar; vastgepinde berichten blijven.

### Websitekalender
- Via de PHP-API van **The Events Calendar**, standaard **uit**; nooit in de demo. Koppeling via post-meta `_khzs_wedstrijd_id`.
- **Handmatige wijzigingen** worden niet overschreven (vingerafdruk `_khzs_vingerafdruk`, conflict in de app). Niet meer publiek: gepubliceerd en toekomstig → *Geannuleerd*; nooit gepubliceerd → prullenbak; voorbij → blijft.
- Enkel publieke informatie; info voor zwemmers en bijlagen enkel als je ze aanzet of als publiek aanduidt.

### AVG
- Privacyverklaring op `/privacy/` (`/leden/privacy/`), sjabloon in duidelijk Vlaams, met **versie**: wie de huidige versie niet aanvaardde, ziet een melding.
- Verplicht vinkje bij registratie; **toestemming van een ouder of voogd** voor zwemmers jonger dan 18 jaar.
- *Mijn gegevens*: download als JSON en account verwijderen (wachtwoord + VERWIJDER). Trainers met uren of vergoedingen worden *afgesloten* in plaats van verwijderd (bewaarplicht boekhouding, `BOEKHOUDING_JAREN` = 10).
- **Opkuis** dagelijks (`khzs_opkuis` om 03:00): meldingen en behandelde aanvragen na 365 dagen, pushabonnementen na 365 dagen zonder aanmelden, verlopen koppelcodes, berichten na 2 jaar.
- **Cookies**: enkel strikt noodzakelijk, dus geen cookiebanner voor de app. De rest van www.khzs.be valt daarbuiten.

**Inventaris van de persoonsgegevens**

| Gegevens | WordPress | Wie ziet het |
|---|---|---|
| Account: naam, e-mail, wachtwoordhash, laatste aanmelding | `wp_users`, user meta `khzs_laatst_aangemeld` | zelf, rolbeheer, beheer |
| Rollen, rolaanvragen (met motivatie en reden), penningmeester | user meta `khzs_rollen`, tabel `khzs_rolaanvragen` | zelf, rolbeheer |
| Akkoord privacyverklaring (datum, versie) | user meta `khzs_privacy_*` | beheer |
| Zwemmers: naam, geboortedatum (vaak minderjarig), geslacht, licentie, Swimrankings-ID, toestemming ouder | `khzs_zwemmers` | gekoppelde accounts, staf |
| Gekoppelde accounts en koppelcodes | `khzs_zwemmer_accounts` | gekoppelde accounts, staf |
| Ploegen, trainers van een ploeg, ploegaanvragen | `khzs_ploegen`, `_ploeg_trainers`, `_ploegleden` | zie *Rollen en ploegen* |
| Beste tijden, deelname, inschrijvingen, meldingen van wijzigingen | `khzs_tijden`, `_deelnames`, `_inschrijvingen`, `_meldingen` | gekoppelde accounts, staf; inschrijvingen ook naar organisator en federatie (Lenex) |
| Pushmeldingen: endpoint, sleutels, browser, voorkeuren | `khzs_push`, user meta `khzs_push_*` | beheer; pushdiensten krijgen versleutelde berichten |
| Trainers: schema, afmeldingen, aanwezigheid, uren, tarieven, uitbetalingen | `khzs_tr_*` | staf; tarieven en verloning enkel penningmeester en beheer |
| Aanwezigheid van zwemmers op trainingen | `khzs_tr_zwemmers` | trainers van de ploeg, bestuur; de zwemmer en de ouders |
| Berichten, aankondigingen, antwoorden op hulpvragen | `khzs_com_*` | wie het kanaal ziet; namen bij hulpvragen enkel bestuur en maker |
| Backups | zip in de privémap, 30 dagen | beheer |
| Logboeken (IP-adressen) | hosting van de website | beheer, hosting |

### Eigen domein
- Een **Cloudflare Worker** (`wordpress/leden-domein/worker.js`) stuurt `leden.khzs.be/…` door naar `khzs.be/leden/…` met de header `X-KHZS-Domein`. Optie `khzs_app_domein`; de plugin bewaart het domein enkel als `<domein>/domein-test/` correct antwoordt.
- Assets via het domein (de service worker cachet niet cross-origin). Op het oude adres schrijft de service worker zich uit; leden installeren de app opnieuw. Cookies standaard enkel op het domein (`COOKIE_DOMAIN` is optioneel). De Worker stopt met 508 bij een lus.
- Voorrang in `app_url()`: demo → eigen domein → gewoon adres.

### Demo
- **Aparte WordPress** met eigen database (`wordpress/demo/`: docker-compose, `installeer.sh`, `update.sh`), los van www.khzs.be. Een Worker op `khzs.be/leden-demo*` stuurt naar de tunnel `leden-demo.khzs.be`; enkel de cookies van de demo gaan door.
- Demo-modus enkel met `define('KHZS_DEMO', true)` in `wp-config.php` (geen optie in wp-admin). Eigen tabellen `wp_khzsdemo_…`, eigen accounts (id's vanaf 900000001) en een eigen sessiecookie. Geen push, mail, registratie of backup terugzetten.
- **Altijd actueel**: `update.sh` (cron, elke 10 minuten) volgt `main`, bouwt de demo opnieuw op en gaat terug bij een fout. De plugin bouwt de demo ook opnieuw op als `demo_code_versie()` verandert, en maakt nieuwe moduletabellen aan (`demo_module_versies()`).
- **Demodata** (`includes/demo-data.php`): ploegen en trainingsuren van de competitie en de zwemschool van www.khzs.be, verzonnen personen, wedstrijden via de gewone Lenex-import, datums relatief tegenover vandaag. Uitbreiden via de actie `khzs_demo_vullen`.
- Installeerbaar als *KHZS Leden Demo* met iconen met een lint "DEMO".

## Mogelijke volgende stappen

- Een vervangingsvraag enkel naar de trainers van dezelfde soort sturen (nu naar alle trainers).
- RSVP voor zwemmers (afmelden voor een training of activiteit), een opmerking per zwemmer bij de aanwezigheid, en een melding aan de trainer als de zwemmers na een dag nog niet aangeduid zijn.
- Verlof per zwemmer en een kalenderweergave van de vakanties.
- Waarschuwing als een trainer een jaarbedrag nadert (plafond vrijwilligersvergoeding), instelbaar in wp-admin.
- Inschrijvingen per ploeg beperken (een wedstrijd enkel voor bepaalde ploegen).
- Communicatie: reacties en antwoorden op een bericht, *gezien door*, zoeken, threads door leden, officials of chauffeurs in een wedstrijdkanaal.
- *Gelezen* per ouder in plaats van per melding.
- De instructiefilmpjes opnieuw opnemen met het stappenplan, de ploegen en de modules van de plugin.
