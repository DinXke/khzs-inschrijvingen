# KHZS Leden

Ledenapp (PWA) van de Hasseltse Zwemvereniging Spartacus, als WordPress-plugin ([`wordpress/khzs-leden/`](wordpress/README.md)). Ze draait op www.khzs.be onder `/leden/`; een [demo](https://khzs.be/leden-demo/) toont alles met verzonnen gegevens.

Wie verder werkt aan de plugin, leest eerst [`wordpress/OVERDRACHT.md`](wordpress/OVERDRACHT.md).

> Tot december 2026 stond hier ook een aparte Django-app voor de inschrijvingen (`inschrijvingen.khzs.be`). Die is volledig opgegaan in de plugin en uit de repo gehaald; ze staat nog in de git-geschiedenis (laatste versie: tag `django-laatste`).

## Functies

**Inschrijvingen**
- **Wedstrijden** (sportsecretaris): Lenex-uitnodiging (.lxf/.lef) uploaden → programma, deadline en limieten worden ingelezen; deadline secretariaat instellen; inschrijvingen exporteren als Lenex + Excel; bijlagen en info per wedstrijd.
- **Inschrijven** (zwemmers en ouders): interesse / ik doe mee / ik doe niet mee, inschrijven op nummers waarvoor de zwemmer in aanmerking komt; beste tijden via import van uitslagen-Lenexen.
- **Nakijken** (trainers competitie): goed- en afkeuren, aanpassen, finaliseren, deelname weigeren, overzicht afdrukken.
- **Meerdere rollen per account**: zwemmer, ouder, trainer competitie, trainer zwemschool, bestuurder, sportsecretaris, beheerder. Leden vragen een rol aan; bestuur, sportsecretariaat en beheer keuren goed, keuren af of geven een andere rol.
- **Ploegen** (competitie of zwemschool): de zwemmer of ouder kiest, een trainer van de ploeg of het bestuur keurt goed. Trainers en bestuur zien alle ploegen, leden enkel de hunne. Een trainer van de zwemschool ziet geen wedstrijden.
- **Registratie in stappen** (`/welkom/`): eerst het account, daarna *Zwem je zelf?*, *Heb je kinderen die zwemmen?* (met ploeg of koppelcode) en *Help je mee bij de club?*.
- **Zwemmer delen** met meerdere accounts (bv. gescheiden ouders) via een koppelcode.
- **Pushmeldingen** (Web Push, per soort instelbaar): nieuwe wedstrijd, inschrijvingen open, deadline, wijziging door de club, aanvragen voor een rol of ploeg.
- **AVG**: privacyverklaring met versie en akkoord, toestemming van een ouder voor minderjarigen, *Mijn gegevens* (download en account verwijderen), dagelijkse opkuis; enkel noodzakelijke cookies.
- **Webshopknop** naar de clubwinkel (Robsport), backup en terugzetten.

Deadline zwemmers = deadline organisator − dagen secretariaat − dagen trainer.

**Trainers, communicatie en website**
- **Trainers**: rooster met ploegen, seizoenen en verlof per ploeg; eigen schema, afmelden en vervangen; *Was je aanwezig?* na elke training; kalender per dag, week en maand; uren en verloning (penningmeester); aanwezigheid van zwemmers aanduiden, met statistiek en Excel.
- **Communicatie** (*Berichten*): secties → kanalen (per ploeg, per wedstrijd) → threads, vastpinnen, @vermelden, aankondigingen (*Informatief*, *Dringend*, *Aankondiging*, *Vraag naar hulp* met Ja/Misschien/Nee en aantal personen), voor een of meer kanalen tegelijk.
- **Websitekalender**: wedstrijden synchroon met The Events Calendar.
- **Eigen domein** (bv. `leden.khzs.be`) via een Cloudflare Worker, en **automatische updates** via GitHub-releases.

## Documentatie

PDF's met screenshots per rol (bron: `docs/bronnen/*.md`):

- [Volledige documentatie](docs/pdf/KHZS-Leden-documentatie.pdf)
- Handleidingen: [zwemmers & ouders](docs/pdf/handleiding-zwemmer.pdf) · [trainers](docs/pdf/handleiding-trainer.pdf) · [bestuur](docs/pdf/handleiding-bestuur.pdf) · [sportsecretaris](docs/pdf/handleiding-sportsecretaris.pdf) · [beheerder](docs/pdf/handleiding-beheerder.pdf)
- Onepagers: [zwemmers & ouders](docs/pdf/onepager-zwemmer.pdf) · [trainers](docs/pdf/onepager-trainer.pdf) · [sportsecretaris](docs/pdf/onepager-sportsecretaris.pdf)
- [Technische documentatie](docs/pdf/technisch.pdf) · [WordPress-plugin](wordpress/README.md) · [Overdracht](wordpress/OVERDRACHT.md)

Instructiefilmpjes met voice-over: [zwemmers & ouders](docs/video/zwemmer.mp4) · [trainers](docs/video/trainer.mp4) · [sportsecretaris](docs/video/sportsecretaris.mp4). Ze tonen nog de eerste versie van de app (registratie van vóór het stappenplan, geen rollen, ploegen of modules) en moeten opnieuw opgenomen worden op de demo.

Opnieuw bouwen: maak de schermen met `docs/demo_screenshots.py` (op een lokale demo, zie `wordpress/demo/`) en daarna de PDF's met `docs/build.py`. Vereisten: `pip install -r docs/requirements.txt` en `python -m playwright install chromium`. Op Windows met `PYTHONUTF8=1`.

| | |
|---|---|
| ![](docs/screenshots/zwemmer-wedstrijd.png) | ![](docs/screenshots/wp-berichten.png) |

## Ontwikkelen en testen

- Lokale testsite met WordPress: `wordpress/tests/testsite.sh` (zie [`wordpress/README.md`](wordpress/README.md#testen)).
- Tests: `KHZS_URL=http://localhost:8080 python3 wordpress/tests/test_e2e.py` (152 end-to-endtests).
- Zip om te uploaden: `wordpress/bouw.sh`.

## Release

1. Verhoog de versie in `wordpress/khzs-leden/khzs-leden.php` (kopregel `Version:` én `const VERSIE`) en merge naar `main`.
2. `git tag plugin-vX.Y.Z && git push origin plugin-vX.Y.Z`.
3. `.github/workflows/plugin-release.yml` maakt de release met `khzs-leden.zip`. Sites met automatische updates installeren ze zelf (binnen 6 uur).

De demo op `khzs.be/leden-demo/` volgt `main` automatisch (`wordpress/demo/`).
